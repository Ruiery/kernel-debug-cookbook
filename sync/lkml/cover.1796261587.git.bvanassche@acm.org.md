---
title: [PATCH 00/52] block: Add lock context annotations
list: linux-block
message_id: cover.1796261587.git.bvanassche@acm.org
link: https://lore.kernel.org/linux-block/cover.1796261587.git.bvanassche@acm.org/
---

# [PATCH 00/52] block: Add lock context annotations

来源：[https://lore.kernel.org/linux-block/cover.1796261587.git.bvanassche@acm.org/](https://lore.kernel.org/linux-block/cover.1796261587.git.bvanassche@acm.org/)

```
Hi Jens,

Deriving from the block layer source code which synchronization object
protects which member variable and which functions is nontrivial. This pa=
tch
series documents this in such a way that the documentation can be verifie=
d
by the Clang compiler. This patch series adds __must_hold(), __guarded_by=
()
and related annotations to the block layer core, the blk-cgroup policies,
the I/O schedulers, sed-opal, the partition code and the loop driver.  Wi=
th
these annotations and with CONFIG_WARN_CONTEXT_ANALYSIS=3Dy, Clang verifi=
es at
compile time that the annotated functions are only called and that the
annotated variables and structure members are only accessed with the
appropriate lock held. See also
Documentation/dev-tools/context-analysis.rst.

This series is organized as follows:
- Patch 1 fixes a bug that was found while adding annotations:
  deadline_##name##_next_rq_show() walks an RB-tree and prints a request
  without holding dd->lock. This patch does not depend on any other
  patch in this series.
- Patch 8 replaces an unreachable branch in bfq_exit_icq() with
  WARN_ON_ONCE().
- Patches 2-4, 9, 10, 12, 19, 22, 26, 31, 45 and 47 prepare for adding
  annotations. Most of these patches pass a pointer explicitly to a
  function instead of deriving it from another argument because Clang
  cannot determine that e.g. q->debugfs_mutex and
  hctx->queue->debugfs_mutex are the same mutex. No functional change is
  intended by any of these patches.
- Patch 50 enables context analysis for block/partitions/.
- The other patches add lock context annotations. Reads that happen on
  purpose without holding the lock that protects the data, e.g. in
  debugfs code, have been marked with data_race() or context_unsafe().

This series has been prepared against your for-next branch (commit
51d9c0564bb3) and has been compile-tested as follows on x86_64:
- Each patch with Clang 24, CONFIG_WARN_CONTEXT_ANALYSIS=3Dy,
  CONFIG_WERROR=3Dy and W=3D1 (block/ and drivers/block/loop.o).
- The entire series with gcc 15 and W=3D1 to verify that the kernel still
  builds without warnings if context analysis is not available.
- It has been verified that the blktests tests still pass.

Please consider this patch series for the next merge window.

Thanks,

Bart.

Bart Van Assche (52):
  mq-deadline: Hold dd->lock in deadline_##name##_next_rq_show()
  mq-deadline: Access per_prio state in dd_exit_sched() with dd->lock
    held
  mq-deadline: Compute &dd->per_prio[prio] with dd->lock held
  mq-deadline: Mark the racy debugfs batching and starved reads
  mq-deadline: Add lock context annotations
  mq-deadline: Add __guarded_by() annotations
  badblocks: Add lock context annotations for bb->lock
  block, bfq: Replace an unreachable branch in bfq_exit_icq()
  block, bfq: Fold _bfq_exit_icq() into bfq_exit_icq()
  block, bfq: Pass bfqd to functions that are called with bfqd->lock
    held
  block, bfq: Add lock context annotations
  blk-cgroup: Pass q to blkg_create() and blkg_lookup_create()
  blk-cgroup: Add lock context annotations
  blk-cgroup: Annotate all_blkcgs with LIST_HEAD_GUARDED()
  blk-crypto: Add lock context annotations
  block: Add __must_hold() annotations for fq->mq_flush_lock
  block: Annotate struct blk_flush_queue members with __guarded_by()
  blk-iocost: Add lock context annotations
  blk-iocost: Pass the ioc pointer to hweight_after_donation()
  blk-iocost: Annotate struct ioc fields protected by ioc->lock
  blk-iolatency: Add a __must_hold() annotation for lat_info->lock
  blk-iolatency: Use WRITE_ONCE() in iolatency_clear_scaling()
  blk-iolatency: Annotate child_latency_info with __guarded_by()
  blk-mq: Add lock context annotations
  blk-mq: Annotate blk_mq_ctx::rq_lists with __guarded_by()
  blk-mq-debugfs: Pass q to blk_mq_debugfs_unregister_sched_hctx()
  blk-mq-debugfs: Add __must_hold() annotations for q->debugfs_mutex
  blk-mq-sched: Add lock context annotations
  blk-zoned: Add lock context annotations
  blk-zoned: Annotate struct blk_zone_wplug members with __guarded_by()
  block: Pass the gendisk pointer explicitly to several bdev.c functions
  block: Add __must_hold() annotations in block/bdev.c
  block: Annotate the block_device_operations open and release callbacks
  block: Add __must_hold() annotations for bdev_lock
  block: Add lock context annotations in block/elevator.c
  block: Annotate elv_list with LIST_HEAD_GUARDED()
  block: Annotate the queue_limits_*() definitions in blk-settings.c
  block: Add __must_hold() annotations for the IA ranges sysfs functions
  block: Add a __must_hold() annotation for blk_holder_mutex
  block: Add a __must_hold() annotation for bio_slab_lock
  block: Annotate bio_slabs and slab_ref with __guarded_by()
  sed-opal: Add __must_hold() annotations for dev->dev_lock
  block: Annotate the disk_events list with LIST_HEAD_GUARDED()
  block: Annotate struct disk_events members with __guarded_by()
  block: Simplify the major_names[] traversal in blk_probe_dev()
  block: Annotate major_names with __guarded_by()
  loop: Pass disk instead of lo to __loop_clr_fd()
  loop: Annotate lo_release() and __loop_clr_fd() with __must_hold()
  block: partitions: Add __must_hold() annotations
  block: partitions: Enable lock context analysis
  kyber: Add __must_hold() annotations for khd->lock
  kyber: Add __guarded_by() annotations to struct kyber_hctx_data

 block/badblocks.c           | 16 +++++++
 block/bdev.c                | 87 +++++++++++++++++++++++--------------
 block/bfq-cgroup.c          | 23 +++++++---
 block/bfq-iosched.c         | 73 +++++++++++++------------------
 block/bfq-iosched.h         | 17 +++++---
 block/bio.c                 |  9 ++--
 block/blk-cgroup.c          | 32 ++++++++------
 block/blk-crypto-fallback.c |  1 +
 block/blk-crypto-profile.c  |  2 +
 block/blk-flush.c           | 13 +++---
 block/blk-ia-ranges.c       |  2 +
 block/blk-iocost.c          | 68 +++++++++++++++++++----------
 block/blk-iolatency.c       | 20 ++++++---
 block/blk-mq-debugfs.c      | 25 ++++++++---
 block/blk-mq-debugfs.h      | 40 ++++++++++++-----
 block/blk-mq-sched.c        |  6 ++-
 block/blk-mq-sched.h        | 12 +++--
 block/blk-mq.c              | 22 ++++++++--
 block/blk-mq.h              |  5 ++-
 block/blk-settings.c        |  3 ++
 block/blk-zoned.c           | 62 ++++++++++++++++++--------
 block/blk.h                 | 24 ++++++----
 block/disk-events.c         | 36 ++++++++++-----
 block/elevator.c            |  5 ++-
 block/genhd.c               | 15 ++++---
 block/holder.c              |  1 +
 block/kyber-iosched.c       | 30 ++++++++-----
 block/mq-deadline.c         | 87 ++++++++++++++++++++++++-------------
 block/partitions/Makefile   |  2 +
 block/partitions/core.c     |  8 ++--
 block/sed-opal.c            | 17 +++++++-
 drivers/block/loop.c        | 17 +++++---
 include/linux/blkdev.h      |  9 ++--
 33 files changed, 523 insertions(+), 266 deletions(-)
```
