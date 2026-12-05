---
title: [PATCH RFC] block: rnull: use range locks for uncached storage
list: linux-block
message_id: 20261204-rfc-rnull-range-lock-posted-v2-v1-1-05d1181eea5c@gmail.com
link: https://lore.kernel.org/linux-block/20261204-rfc-rnull-range-lock-posted-v2-v1-1-05d1181eea5c@gmail.com/
---

# [PATCH RFC] block: rnull: use range locks for uncached storage

来源：[https://lore.kernel.org/linux-block/20261204-rfc-rnull-range-lock-posted-v2-v1-1-05d1181eea5c@gmail.com/](https://lore.kernel.org/linux-block/20261204-rfc-rnull-range-lock-posted-v2-v1-1-05d1181eea5c@gmail.com/)

```
From: Peder Bergan <peder.bergan@gmail.com>

Concurrent requests to different parts of a memory-backed rnull disk
compete for one storage lock. Even with one blk-mq submission queue,
requests from different CPUs can contend on that lock.

Split uncached backing across four XArrays in 1 MiB stripes. Hold one
tree lock at a time and switch locks before accessing the next stripe.
Route uncached discard through the same mapping. Prepare the mapping
before publishing the first queue that can touch backing storage,
including zoned queues, and retain it across power cycles. Cached
storage uses one tree.

Enable range locking by default. Set shard_storage=0 at module load or
rnull_mod.shard_storage=0 at boot to use one tree.

In a four-vCPU x86-64 KVM guest with one submission queue, two writers
allocated sparse 4 KiB pages distributed across the four trees while
two readers accessed resident pages. Across eight paired blocks,
write IOPS increased by 71%, writer CPU time per I/O fell by 42%, and
read p99 fell by 23% at the median. All eight blocks improved on each
of those measures. Median write p99 fell by 36%. When all I/O was
placed on one tree, median write IOPS stayed within 1% of the control.

Signed-off-by: Peder Bergan <peder.bergan@gmail.com>
---
I'd welcome feedback on enabling range locking by default for
uncached storage, with shard_storage=0 as the opt-out.

The two patches in the posted rnull correctness RFC v2 are provisional
prerequisites. I used that series as the base for the patch and the
benchmark controls. I'm happy to adjust the range-lock patch and rebase
once the direction for the hole-read and discard fixes is clear.

https://lore.kernel.org/rust-for-linux/20261130-fix-rnull-memory-backed-correctness-v2-0-250755ece813@gmail.com/

In the four-queue mixed warm 4 KiB test, write throughput rose 99% and
read p99 fell 27%.

With 512-byte logical blocks, three concurrent 127 KiB overwriters
and a 4 KiB reader, median write bandwidth rose from 4,887 to 14,170
MiB/s at saturation. Read p99 went from 0.80 to 0.78 us. At 4,464 MiB/s,
read p99 went from 0.61 to 0.50 us across the four paired blocks that
held the rate in all arms. The same candidate with range locking off
was 6% slower than posted v2 in the saturated 127 KiB test.

If allocation of the extra trees fails, queue creation returns the
allocation error. Feedback on whether to keep that behavior or freeze
a single-tree mapping for the lifetime of the backing store is welcome.

OpenAI Codex assisted with coding and testing.
---
 drivers/block/rnull/disk_storage.rs | 94 ++++++++++++++++++++++++++++++++++---
 drivers/block/rnull/rnull.rs        | 35 +++++++++-----
 2 files changed, 109 insertions(+), 20 deletions(-)

diff --git a/drivers/block/rnull/disk_storage.rs b/drivers/block/rnull/disk_storage.rs
index 5cdef47ee1c787..246a0b387f547c 100644
--- a/drivers/block/rnull/disk_storage.rs
+++ b/drivers/block/rnull/disk_storage.rs
@@ -13,6 +13,7 @@
             ordering,
             Atomic, //
         },
+        SetOnce,
         SpinLock,
         SpinLockGuard, //
     },
@@ -27,11 +28,24 @@
 
 mod page;
 
+const STRIPE_SECTORS: u64 = 1 << (20 - block::SECTOR_SHIFT);
+const EXTRA_TREES: usize = 3;
+type TreeLock = SpinLock<Pin<KBox<TreeContainer>>>;
+type TreeGuard<'a> = SpinLockGuard<'a, Pin<KBox<TreeContainer>>>;
+
+#[pin_data]
+#[repr(align(64))]
+struct Shard {
+    #[pin]
+    tree: TreeLock,
+}
+
 #[pin_data]
 pub(crate) struct DiskStorage {
     // TODO: Get rid of this pointer indirection.
     #[pin]
-    trees: SpinLock<Pin<KBox<TreeContainer>>>,
+    trees: TreeLock,
+    shards: SetOnce<Pin<KBox<[Shard; EXTRA_TREES]>>>,
     cache_size: u64,
     cache_size_used: Atomic<u64>,
     next_flush_sector: Atomic<u64>,
@@ -44,6 +58,7 @@ pub(crate) fn new(cache_size: u64, block_size: u32) -> impl PinInit<Self, Error>
             // TODO: Get rid of the box
             // https://git.kernel.org/pub/scm/linux/kernel/git/boqun/linux.git/commit/?h=locking&id=a5d84cafb3e253a11d2e078902c5b090be2f4227
             trees <- new_spinlock!(KBox::pin_init(TreeContainer::new(), GFP_KERNEL)?),
+            shards: SetOnce::new(),
             cache_size,
             cache_size_used: Atomic::new(0),
             next_flush_sector: Atomic::new(0),
@@ -51,6 +66,24 @@ pub(crate) fn new(cache_size: u64, block_size: u32) -> impl PinInit<Self, Error>
         })
     }
 
+    /// Prepare the mapping before exposing a queue that may access backing storage.
+    pub(crate) fn prepare_shards(&self) -> Result {
+        if self.cache_enabled() || self.shards.as_ref().is_some() {
+            return Ok(());
+        }
+
+        let shards = KBox::pin_init(
+            pin_init::pin_init_array_from_fn(|_| {
+                try_pin_init!(Shard {
+                    tree <- new_spinlock!(KBox::pin_init(TreeContainer::new(), GFP_KERNEL)?),
+                })
+            }),
+            GFP_KERNEL,
+        )?;
+        self.shards.populate(shards);
+        Ok(())
+    }
+
     pub(crate) fn access<'a, 'b, 'c>(
         &'a self,
         tree_guard: &'a mut SpinLockGuard<'b, Pin<KBox<TreeContainer>>>,
@@ -59,14 +92,35 @@ pub(crate) fn access<'a, 'b, 'c>(
         DiskStorageAccess::new(self, tree_guard, sheaf)
     }
 
-    pub(crate) fn lock(&self) -> SpinLockGuard<'_, Pin<KBox<TreeContainer>>> {
+    fn lock(&self, sector: u64) -> TreeGuard<'_> {
+        if let Some(shards) = self.shards.as_ref() {
+            let stripe = ((sector / STRIPE_SECTORS) % (EXTRA_TREES + 1) as u64) as usize;
+            if stripe != 0 {
+                return shards[stripe - 1].tree.lock();
+            }
+        }
         self.trees.lock()
     }
 
-    pub(crate) fn discard(&self, mut sector: u64, sectors: u32) {
-        let tree_guard = self.lock();
+    fn stripe_last_sector(&self, sector: u64) -> u64 {
+        if self.shards.as_ref().is_some() {
+            sector | (STRIPE_SECTORS - 1)
+        } else {
+            u64::MAX
+        }
+    }
 
+    pub(crate) fn lock_transfer(&self, sector: u64) -> TransferGuard<'_> {
+        TransferGuard {
+            storage: self,
+            guard: Some(self.lock(sector)),
+            last_sector: self.stripe_last_sector(sector),
+        }
+    }
+
+    pub(crate) fn discard(&self, mut sector: u64, sectors: u32) {
         if self.cache_enabled() {
+            let tree_guard = self.lock(sector);
             let mut cache_guard = tree_guard.cache_tree.lock();
             let mut disk_guard = tree_guard.disk_tree.lock();
 
@@ -79,9 +133,14 @@ pub(crate) fn discard(&self, mut sector: u64, sectors: u32) {
                 remaining_bytes -= processed;
             }
         } else {
-            let mut disk_guard = tree_guard.disk_tree.lock();
             let end = sector + u64::from(sectors);
-            Self::discard_uncached(&mut disk_guard, sector, end);
+            while sector < end {
+                let tree_guard = self.lock(sector);
+                let mut disk_guard = tree_guard.disk_tree.lock();
+                let stripe_end = self.stripe_last_sector(sector).saturating_add(1).min(end);
+                Self::discard_uncached(&mut disk_guard, sector, stripe_end);
+                sector = stripe_end;
+            }
         }
     }
 
@@ -125,7 +184,7 @@ pub(crate) fn free_sector<'a>(
     }
 
     pub(crate) fn flush(&self) {
-        let mut tree_guard = self.lock();
+        let mut tree_guard = self.lock(0);
         let mut access = self.access(&mut tree_guard, None);
         access.flush()
     }
@@ -135,6 +194,27 @@ pub(crate) fn cache_enabled(&self) -> bool {
     }
 }
 
+pub(crate) struct TransferGuard<'a> {
+    storage: &'a DiskStorage,
+    guard: Option<TreeGuard<'a>>,
+    last_sector: u64,
+}
+
+impl<'a> TransferGuard<'a> {
+    pub(crate) fn at(&mut self, sector: u64) -> &mut TreeGuard<'a> {
+        if sector > self.last_sector {
+            drop(self.guard.take());
+            self.guard = Some(self.storage.lock(sector)
```
