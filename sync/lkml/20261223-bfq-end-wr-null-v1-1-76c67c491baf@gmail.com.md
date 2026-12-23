---
title: [PATCH] block, bfq: fix null pointer dereference in bfq_end_wr_async()
list: linux-block
message_id: 20261223-bfq-end-wr-null-v1-1-76c67c491baf@gmail.com
link: https://lore.kernel.org/linux-block/20261223-bfq-end-wr-null-v1-1-76c67c491baf@gmail.com/
---

# [PATCH] block, bfq: fix null pointer dereference in bfq_end_wr_async()

来源：[https://lore.kernel.org/linux-block/20261223-bfq-end-wr-null-v1-1-76c67c491baf@gmail.com/](https://lore.kernel.org/linux-block/20261223-bfq-end-wr-null-v1-1-76c67c491baf@gmail.com/)

```
From: zzallirog <zzallirog@gmail.com>

Writing 0 to the low_latency attribute of bfq oopses if the queue was
switched to bfq while a removed cgroup had bios in flight, and these
bios are still not done:

  BUG: kernel NULL pointer dereference, address: 0000000000000160
  #PF: supervisor read access in kernel mode
  Oops: Oops: 0000 [#1] SMP
  CPU: 1 UID: 0 PID: 206 Comm: sh Not tainted 7.3.9 #1 PREEMPT(full)
  RIP: 0010:bfq_end_wr_async_queues+0x18/0x70
  Call Trace:
   <TASK>
   bfq_end_wr_async+0x6c/0xb0
   bfq_low_latency_store+0xfa/0x120
   elv_attr_store+0x5a/0x80
   kernfs_fop_write_iter+0x108/0x160
   vfs_write+0x126/0x190
   ksys_write+0x65/0xa0
   do_syscall_64+0xbc/0x300
   entry_SYSCALL_64_after_hwframe+0x4b/0x53
   </TASK>

Since commit 5e9220389920 ("blk-cgroup: skip dying blkg in
blkcg_activate_policy()"), blkcg_activate_policy() skips a blkg that
blkg_destroy() has already unhashed, so such a blkg gets no bfq policy
data. It stays on q->blkg_list until blkg_free_workfn() runs, that is,
until the last bio that refers to it is done. When blk-throttle holds
these bios back for a limit of the parent cgroup, that takes seconds.
bfq_end_wr_async() walks q->blkg_list and passes blkg_to_bfqg(blkg),
which is NULL for this blkg, to bfq_end_wr_async_queues().

A queue that was just switched to bfq has low_latency set, so the first
0 written to the attribute takes this path.

The task dies with q->blkcg_mutex, q->queue_lock and bfqd->lock held and
interrupts disabled. Every CPU that submits IO to the disk after that
spins on bfqd->lock in bfq_bio_merge() with interrupts disabled. If it
is the system disk, the machine hangs.

Skip the blkgs that have no bfq policy data. They have no async queues
whose weight raising could be ended.

Found with the help of an AI coding assistant (Claude).

Fixes: 5e9220389920 ("blk-cgroup: skip dying blkg in blkcg_activate_policy()")
Cc: stable@vger.kernel.org
Signed-off-by: zzallirog <zzallirog@gmail.com>
---
How this was made: a machine of mine hung, with nothing in the log, at
the end of a script that removes a throttled cgroup, selects bfq and
writes 0 to low_latency. An AI coding assistant (Claude) found the path
above by reading the code, wrote the reproducer, this patch and its
changelog, and ran the tests below. The hang is tied to this bug only by
the reproducer. If you prefer another fix, please take this as a report.

Reproducer (cgroup v2, as root):

 1. Create a cgroup P with "+io" in cgroup.subtree_control, and a
    cgroup C in it.
 2. Write "none" to queue/scheduler of the disk.
 3. Write "MAJ:MIN rbps=4096" to P/io.max.
 4. Drop the page cache and let a task in C read a large file from the
    disk with buffered reads. Its readahead waits in blk-throttle.
 5. After 0.7 s kill the task with SIGKILL and remove C. cgroup.stat of
    the root cgroup shows nr_dying_subsys_io 1.
 6. Write "bfq" to queue/scheduler.
 7. Write "0" to queue/iosched/low_latency. This write oopses.

Results in a QEMU guest with 2 CPUs and an emulated NVMe disk. The two
v7.3.9 kernels have PROVE_LOCKING, PROVE_RCU and DEBUG_OBJECTS:

 - v7.3.9: oops at the first attempt in 3 boots out of 3.
 - v7.3.9 with this patch: 3 attempts out of 3 passed. A loop of none,
   io.cost.qos on, a write limit of 30 MiB/s on P, a cp in a new C, cp
   killed, C removed, limit lifted, io.cost.qos off, bfq, low_latency 0,
   with other cgroups doing IO and being created and removed at the
   same time, ran 144 cycles in 6.5 minutes without a warning.
 - v7.3.9 as built by CachyOS (7.3.9-1; its bfq-cgroup.c and
   blk-cgroup.c are those of v7.3.9): oops at the first attempt in 4
   boots out of 4. The loop oopsed in cycles 2 and 4, and in cycle 69
   when nothing else did IO. With any one of the following changes to
   the steps, 3 attempts out of 3 passed: step 7 left out; C not
   removed in step 5; the limit lifted after step 6 and step 7 done
   once nr_dying_subsys_io was 0; bfq selected while C was alive;
   low_latency already 0 before step 5.

Built and run: v7.3.9 only. By reading, master, 7.4.y, 7.3.y, 7.2.y,
6.18.y, 6.12.y and 6.6.y have 5e9220389920 and the same walk without a
check. The patch applies as is down to 7.2.y. In 6.18.y, 6.12.y and
6.6.y one context line differs: git am rejects the patch, patch(1)
applies it with fuzz 1. 6.1.y has 5e9220389920 too, but blkg_destroy()
takes the blkg off q->blkg_list there, so it is not affected.

Not covered: blk_should_throtl() uses the throtl_grp of the bio's blkg
without a check as well. To get there, a bio must take its blkg, the
cgroup must be removed and blk-throttle activated on the disk, and only
then the bio submitted. I found no practical way to do that and did not
try it.

The same commit is on a branch, on top of master of 2026-12-22:
https://github.com/zzallirog/linux/tree/bfq-end-wr-async-null
---
 block/bfq-cgroup.c | 4 ++++
 1 file changed, 4 insertions(+)

diff --git a/block/bfq-cgroup.c b/block/bfq-cgroup.c
index 6039c63..a9c8eef 100644
--- a/block/bfq-cgroup.c
+++ b/block/bfq-cgroup.c
@@ -953,6 +953,10 @@ void bfq_end_wr_async(struct bfq_data *bfqd)
 	list_for_each_entry(blkg, &q->blkg_list, q_node) {
 		struct bfq_group *bfqg = blkg_to_bfqg(blkg);
 
+		/* a blkg that was dying when bfq was activated has no bfq data */
+		if (!bfqg)
+			continue;
+
 		bfq_end_wr_async_queues(bfqd, bfqg);
 	}
 	bfq_end_wr_async_queues(bfqd, bfqd->root_group);

---
base-commit: 204d9a62039b78714199e4e77b03d07618af1f3e
change-id: 20261223-bfq-end-wr-null-592dada983bf

Best regards,
--  
zzallirog <zzallirog@gmail.com>
```
