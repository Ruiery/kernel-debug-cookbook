---
title: [PATCH v2] rust: block: allow configuring DMA alignment in GenDiskBuilder
list: linux-block
message_id: 20261217-batch4-work-v2-1-be7e35af9fe2@gmail.com
link: https://lore.kernel.org/linux-block/20261217-batch4-work-v2-1-be7e35af9fe2@gmail.com/
---

# [PATCH v2] rust: block: allow configuring DMA alignment in GenDiskBuilder

来源：[https://lore.kernel.org/linux-block/20261217-batch4-work-v2-1-be7e35af9fe2@gmail.com/](https://lore.kernel.org/linux-block/20261217-batch4-work-v2-1-be7e35af9fe2@gmail.com/)

```
GenDiskBuilder leaves dma_alignment at zero, which the block layer
replaces with SECTOR_SIZE - 1. Rust null block devices consequently impose
sector alignment on direct-I/O buffers even though they do not perform
DMA. The C null_blk driver uses a mask of one, permitting two-byte-aligned
buffers.

Add a DMA alignment mask setter and use the same value for rnull. Preserve
the existing default for other users. Validate that the mask describes a
power-of-two alignment smaller than or equal to PAGE_SIZE before passing
it to the block layer, avoiding invalid queue limits and the block-layer
warning for excessive alignment.

Signed-off-by: Shengqiang Zeng <poilandgginchi@gmail.com>
---
Build-tested on x86_64 with LLVM=1 and CLIPPY=1 for rust/kernel.o
and drivers/block/rnull/rnull.o. The source-derived setter test passed
8,193 valid and invalid mask inputs. The exported patch email passes
git am --whitespace=error on a clean v7.4-rc5 base.

Changes in v2:
- Mark the DMA alignment setter inline for cross-crate driver callers.

v1: https://lore.kernel.org/all/20261217-batch4-work-v1-1-9a7bcd818619@gmail.com/
---
 drivers/block/rnull/rnull.rs     |  2 ++
 rust/kernel/block/mq/gen_disk.rs | 24 ++++++++++++++++++++++++
 2 files changed, 26 insertions(+)

diff --git a/drivers/block/rnull/rnull.rs b/drivers/block/rnull/rnull.rs
index 13048cea8bb0..fca642238468 100644
--- a/drivers/block/rnull/rnull.rs
+++ b/drivers/block/rnull/rnull.rs
@@ -68,6 +68,8 @@ fn new(
             .logical_block_size(block_size)?
             .physical_block_size(block_size)?
             .rotational(rotational)
+            // Match the C null_blk driver's two-byte alignment requirement.
+            .dma_alignment(1)?
             .build(fmt!("{}", name.to_str()?), tagset, queue_data)
     }
 }
diff --git a/rust/kernel/block/mq/gen_disk.rs b/rust/kernel/block/mq/gen_disk.rs
index 0fe640f3aec6..40f658f8bc67 100644
--- a/rust/kernel/block/mq/gen_disk.rs
+++ b/rust/kernel/block/mq/gen_disk.rs
@@ -37,6 +37,7 @@ pub struct GenDiskBuilder {
     logical_block_size: u32,
     physical_block_size: u32,
     capacity_sectors: u64,
+    dma_alignment: u32,
 }
 
 impl Default for GenDiskBuilder {
@@ -46,6 +47,7 @@ fn default() -> Self {
             logical_block_size: bindings::PAGE_SIZE as u32,
             physical_block_size: bindings::PAGE_SIZE as u32,
             capacity_sectors: 0,
+            dma_alignment: 0,
         }
     }
 }
@@ -106,6 +108,27 @@ pub fn capacity_sectors(mut self, capacity: u64) -> Self {
         self
     }
 
+    /// Set the DMA alignment mask for the device to be built.
+    ///
+    /// The mask contains the address bits that must be zero for a user buffer
+    /// to be accepted by the block layer. For example, `SECTOR_SIZE - 1`
+    /// requires sector-aligned buffers, while `1` only requires two-byte
+    /// alignment. A value of zero leaves the block layer default of
+    /// `SECTOR_SIZE - 1`.
+    ///
+    /// The mask must be one less than a power of two and smaller than `PAGE_SIZE`.
+    /// An invalid mask returns `EINVAL`.
+    #[inline]
+    pub fn dma_alignment(mut self, dma_alignment: u32) -> Result<Self> {
+        if dma_alignment >= bindings::PAGE_SIZE as u32
+            || !dma_alignment.wrapping_add(1).is_power_of_two()
+        {
+            return Err(EINVAL);
+        }
+        self.dma_alignment = dma_alignment;
+        Ok(self)
+    }
+
     /// Build a new `GenDisk` and add it to the VFS.
     pub fn build<T: Operations>(
         self,
@@ -123,6 +146,7 @@ pub fn build<T: Operations>(
 
         lim.logical_block_size = self.logical_block_size;
         lim.physical_block_size = self.physical_block_size;
+        lim.dma_alignment = self.dma_alignment;
         if self.rotational {
             lim.features = bindings::BLK_FEAT_ROTATIONAL;
         }

---
base-commit: fe6ff8d5d675c01793b9f051d16055dd4aa75244
change-id: 20261217-batch4-work-c6c764f75819

Best regards,
--  
Shengqiang Zeng <poilandgginchi@gmail.com>
```
