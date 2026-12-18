---
title: [PATCH 0/8] block: Fix blkcg_init_disk() hang across rebind
list: linux-block
message_id: cover.1797540420.git.bvanassche@acm.org
link: https://lore.kernel.org/linux-block/cover.1797540420.git.bvanassche@acm.org/
---

# [PATCH 0/8] block: Fix blkcg_init_disk() hang across rebind

来源：[https://lore.kernel.org/linux-block/cover.1797540420.git.bvanassche@acm.org/](https://lore.kernel.org/linux-block/cover.1797540420.git.bvanassche@acm.org/)

```
Hi Jens and Tejun,

This patch series fixes the unbounded hang in blkcg_init_disk()
reported by John Garry when unbinding and rebinding a SCSI device (sd)
while an opener still holds a reference to the previous gendisk [1].

Root cause
=3D=3D=3D=3D=3D=3D=3D=3D=3D=3D

Drivers whose gendisks share an existing request_queue across unbind
and rebind (SCSI sd and sr, which do not set GD_OWNS_QUEUE) keep
q->disk's old gendisk alive until the last opener closes it.  Because
the per-disk blkcg fields (blkcg_pols, root_blkg, blkg_list,
blkcg_mutex), throtl_data (q->td), and blkcg->blkg_tree key (q->id)
lived on struct request_queue, commits 3dbaacf6ab68 and 534982cd0d96 had
blkcg_init_disk() sleep uninterruptibly waiting for q->root_blkg to
become NULL and q->blkg_list to drain before initializing a newly bound
gendisk, hanging indefinitely under the SCSI device lock while an opener
holds the old gendisk.

Detaching blkcg in del_gendisk() is insufficient because open handles or
holders across unbind can still allocate bios before submit_bio() /
GD_DEAD checks run (e.g., via sync_blockdev() or blkdev_issue_flush()),
expecting disk->root_blkg and disk->queue to stay valid, and because
asynchronous blkg_free_workfn() outlives del_gendisk().  Instead, as
anticipated in commit 1059699f87eb ("block: move blkcg
initialization/destroy into disk allocation/release handler"), moving
the per-disk blkcg and throtl_data state onto struct gendisk isolates
overlapping gendisk lifetimes until disk_release() and bdev_free_inode()
complete.

Patch overview
=3D=3D=3D=3D=3D=3D=3D=3D=3D=3D=3D=3D=3D=3D

Patches 1-5 protect shared-queue readers and teardown across
overlapping gendisk lifetimes during unbind and rebind:

 - Patch 1 protects core block/blk-mq/blktrace/blk-map q->disk readers
   with RCU and defers kfree(disk->random) to bdev_free_inode().
 - Patch 2 protects concurrent req->q->disk readers in SCSI completions,
   logging, and scmd_dbg() with RCU.
 - Patch 3 offlines GD_DEAD path disks on dm-multipath request cloning
   and path activation.
 - Patch 4 rejects blktrace ioctl and sysfs operations on dead disks and
   validates q->blk_trace on setup abort.
 - Patch 5 detaches !GD_OWNS_QUEUE q->disk in __del_gendisk(), rejects
   GD_DEAD bios across queue entry, protects queue_limits and freeze
   readers, and serializes q->disk clearing and blk_trace removal in
   disk_release() via blk_trace_remove_disk().

Patches 6-8 move per-disk blkcg and blk-throttle state to struct
gendisk:

 - Patch 6 adds blkg->disk, pinning disk->part0 with bdev_hold() /
   bdev_drop() until __blkg_free() finishes, and makes blkcg_init_disk()
   unwind synchronously on error.
 - Patch 7 moves struct throtl_data *td from request_queue to gendisk.
 - Patch 8 moves blkcg_pols, root_blkg, blkg_list, and blkcg_mutex from
   request_queue to gendisk, keys blkcg->blkg_tree by a per-disk
   blkcg_id freed after RCU in bdev_free_inode(), removes the
   blkcg_init_disk() wait, and updates tools/cgroup/iocost_monitor.py.

Prerequisites and testing
=3D=3D=3D=3D=3D=3D=3D=3D=3D=3D=3D=3D=3D=3D=3D=3D=3D=3D=3D=3D=3D=3D=3D=3D=3D

This series applies on top of axboe-block/for-next plus 11 prerequisite
hardening patches (fixing rq_qos_mutex/teardown races, NOIO blktrace
probe release, blk_queue_release() part0 lifetime, q->disk release
publication, and bsg/usb-storage disk refcounting).

Testing performed on x86_64:
 - Booted under QEMU with KASAN, PROVE_LOCKING, DEBUG_KMEMLEAK,
   DEBUG_OBJECTS, and DEBUG_KOBJECT_RELEASE and ran regression tests
   covering unbind/rebind with open handles, blk-throttle (including
   nested cgroup timers), blk-iolatency, BFQ, blk-iocost, blktrace,
   dm-multipath, bsg, SG_IO passthrough, and NVMe metadata passthrough.
 - Built cleanly for each patch with W=3D1 -Werror using GCC 15.2.0,
   Clang 21.1.8, and Clang 24 (WARN_CONTEXT_ANALYSIS=3Dy), and checked
   the full series across disabled and modular Kconfig builds as well
   as sparse, smatch, kernel-doc, and checkpatch.pl --strict.
 - Ran blktests.

An AI coding assistant has been used to prepare these patches and also
this cover letter. I have reviewed all output of that coding assistant.

Please consider this patch series for the next merge window.

Thanks,

Bart.

[1] https://lore.kernel.org/linux-block/fb203299-8103-4b81-8703-9ea8a1287=
a54@linux.dev/

Bart Van Assche (8):
  block: Protect core q->disk readers and defer freeing disk->random
  scsi: core: Protect concurrent q->disk readers with RCU
  dm mpath: Offline GD_DEAD path disks on clone and activation
  blktrace: Guard blk_trace operations on dead disks
  block: Guard q->disk teardown and GD_DEAD bio entry across rebind
  blk-cgroup: Store gendisk pointer in blkcg_gq
  blk-throttle: Move throtl_data from request_queue to gendisk
  blk-cgroup: Move per-disk blkcg state from request_queue to gendisk

 block/bdev.c                   |  16 ++-
 block/bfq-cgroup.c             |  14 ++-
 block/blk-cgroup-rwstat.c      |   3 -
 block/blk-cgroup.c             | 215 ++++++++++++++++++---------------
 block/blk-cgroup.h             |  42 ++++---
 block/blk-core.c               |  14 ++-
 block/blk-iocost.c             |  12 +-
 block/blk-iolatency.c          |   8 +-
 block/blk-map.c                |  11 +-
 block/blk-mq.c                 |  41 ++++++-
 block/blk-settings.c           |   8 +-
 block/blk-throttle.c           |  70 ++++++-----
 block/blk-throttle.h           |  14 +--
 block/blk.h                    |   6 +
 block/genhd.c                  |  15 +--
 drivers/md/dm-mpath.c          |  25 ++--
 drivers/scsi/scsi_lib.c        |   7 +-
 drivers/scsi/scsi_logging.c    |  45 +++++--
 include/linux/blkdev.h         |  31 +++--
 include/linux/blktrace_api.h   |   8 ++
 include/scsi/scsi_device.h     |  25 +++-
 include/trace/events/block.h   |  12 +-
 kernel/trace/blktrace.c        |  63 +++++++++-
 tools/cgroup/iocost_monitor.py |  24 ++--
 24 files changed, 471 insertions(+), 258 deletions(-)
```
