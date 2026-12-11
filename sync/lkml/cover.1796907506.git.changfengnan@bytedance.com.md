---
title: [PATCH v2 0/4] blk-cgroup: reduce the per-bio cost of BLK_CGROUP=y
list: linux-block
message_id: cover.1796907506.git.changfengnan@bytedance.com
link: https://lore.kernel.org/linux-block/cover.1796907506.git.changfengnan@bytedance.com/
---

# [PATCH v2 0/4] blk-cgroup: reduce the per-bio cost of BLK_CGROUP=y

来源：[https://lore.kernel.org/linux-block/cover.1796907506.git.changfengnan@bytedance.com/](https://lore.kernel.org/linux-block/cover.1796907506.git.changfengnan@bytedance.com/)

```
Since commit 7693e1350b06 ("memcg: make MEMCG select BLK_CGROUP"),
BLK_CGROUP=y is on in every MEMCG=y build with BLOCK=y.  On single-CPU
io_uring 4K random reads, BLK_CGROUP=n gets up to ~12% more IOPS in a
non-root cgroup and up to ~7% more in the root cgroup (root-only;
2.4-5.9% with active cgroups) than BLK_CGROUP=y.  This series reduces
that overhead both when only the root blkcg exists and when non-root
blkcgs are active.

Changes since v1:
- Added patch 1: gate bio blkg association behind a file-local one-way
  static key blkcg_active_key enabled when the first non-root blkcg
  comes online, leaving bio->bi_blkg NULL until then and treating NULL
  as root_blkg at consumers whose NULL behavior differs from root (per
  Tejun Heo).  Note that on systemd hosts where the io controller is
  enabled in the root cgroup.subtree_control, or where legacy cgroup v1
  blkio is mounted, a non-root blkcg is created at boot so the key turns
  on during boot (which is why the root-only measurements below boot
  with cgroup_no_v1=blkio).
- Reworked patch 2 (was v1 patch 1): restructured blkg_tryget_closest()
  in place to take a non-NULL struct blkcg * and handle both root and
  non-root lookups under the caller's single rcu_read_lock() using
  percpu_ref_tryget_live_rcu(), moving q->queue_lock into
  blkg_lookup_create() and removing blkg_lookup_tryget() and the
  temporary css_tryget_online()/css_put() pair (per Tejun Heo).
- Extended patch 3 (was v1 patch 2): update blkcg->blkg_hint from the
  I/O path on lookup misses via blkg_update_hint() (rate-limited to once
  per 100 ms once populated, using spin_trylock_irqsave on
  q->queue_lock), so both newly created blkgs and cgroups switching
  across disks converge to hint hits without bouncing cachelines (per
  Tejun Heo).
- Kept patch 4 (was v1 patch 3) code unchanged; re-measured on top of
  patches 1-3.

Relation to Yu Kuai's pending v4 series [1] ("blk-cgroup: store blkcg in
bio before blkcg_mutex conversion"): patches 1 and 4 are orthogonal,
while patches 2-3 optimize the current blkg_hint / radix-tree lookup
path on v7.4-rc4 and conflict with v4's removal of blkg_hint and the
radix tree.  If [1] is merged first, patches 2-3 can be dropped or
adapted on top of it as appropriate.

Test setup: 2x Xeon 8457C, PREEMPT_RCU, gcc 8.3, t/io_uring 4K random
reads pinned to one CPU on NVMe SSDs: raw bdev polled QD512 and IRQ
QD128, and polled QD512 on ext4 (second NVMe SSD) and xfs (first NVMe
SSD, exercising multi-disk blkg_hint switching).  All BLK_CGROUP=y
kernels use an identical .config (diff 0 outside LOCALVERSION);
BLK_CGROUP=n kernels revert 7693e1350b06 and disable only BLK_CGROUP and
options depending on it.  Every comparison uses two boots per kernel
(forward and reverse order) with 3 runs per case per boot; boot-to-boot
spread is at most 2.3% (median 0.3%).

1) Root-only (no non-root blkcg created; booted with cgroup_no_v1=blkio
   so num_cgroups == 1 and blkcg_active_key stays disabled):

                 v7.4-rc4 patch 1 BLK_CGROUP=n patches 1-4 BLK_CGROUP=n+P4
  raw, polled     2.748M  2.875M     2.932M      2.949M        2.949M
  raw, IRQ        1.613M  1.676M     1.689M      1.709M        1.710M
  ext4, polled    2.083M  2.135M     2.147M      2.191M        2.159M
  xfs, polled     1.975M  2.024M     2.031M      2.078M        2.058M

   Patch 1 alone delivers +2.5% to +4.7% over v7.4-rc4 (186-226 fewer
   insn/IO); patches 1-4 deliver +5.2% to +7.3% (280-446 fewer insn/IO),
   matching BLK_CGROUP=n + patch 4 across all four workloads.

2) Active cgroups (non-root blkcgs present; blkcg_active_key enabled),
   whole series (patches 1-4) IOPS and instructions/IO against v7.4-rc4:

                  non-root cgroup              root cgroup
                  cgroup v1     cgroup v2      cgroup v1     cgroup v2
  raw, polled  +11.8% (-485) +11.0% (-369)  +6.2% (-318)  +6.1% (-322)
  raw, IRQ      +6.4% (-318)  +6.7% (-316)  +3.4% (-162)  +3.7% (-164)
  ext4, polled  +9.2% (-347)  +9.2% (-331)  +4.6% (-167)  +4.5% (-166)
  xfs, polled   +6.7% (-342)  +6.4% (-323)  +3.0% (-162)  +2.6% (-164)

   Remaining gap on active cgroup v2 against BLK_CGROUP=n + patch 4:
   -1.3% (raw polled), -3.0% (raw IRQ), +1.0% (ext4), -1.9% (xfs) in a
   non-root cgroup, and -2.1% to +1.8% in the root cgroup.

   What is left in a non-root cgroup on cgroup v2 is spread over several
   places.  In the raw bdev polled profile (patches 1-4 vs BLK_CGROUP=n
   + patch 4), __rcu_read_lock() + __rcu_read_unlock() take about 1.3%
   more cycles (2.16% vs 0.87%), bio_associate_blkg() + kthread_blkcg()
   about 1.05%, blk_cgroup_bio_start() + __css_rstat_updated() about
   0.9%, and blkg_put() in bio_endio() + bio_uninit() about 0.55% more
   (1.57% vs 1.02%).

3) Concurrency and lifetime stress: tested in 16-vCPU KVM VMs with KASAN,
   PROVE_LOCKING, PROVE_RCU, all blkcg policies enabled, and BFQ=m loaded
   on both cgroup v1 and v2 (~193.5M bios total): root-only phase
   (blkg_create == 0, blkg_lookup_create == 0, blkg_update_hint == 0),
   live static-key FALSE->TRUE transition under concurrent in-flight I/O,
   multi-disk blkg_hint switching with exact cgroup v2 io.stat
   verification, and 180s cgroup churn + subtree +io/-io toggling +
   null_blk hotplug + ext4/loop writeback + merge data integrity
   verification (0 splats, 0 ext4 errors, 0 miscompares, debug_locks=1,
   0 leaked cgroups/blkgs).

v1: https://lore.kernel.org/r/cover.1796614246.git.changfengnan@bytedance.com
Original report: https://lore.kernel.org/r/20261203130234.3718286-1-changfengnan@bytedance.com
[1] https://lore.kernel.org/r/20260920092351.2434283-1-yukuai@kernel.org


Fengnan Chang (4):
  blk-cgroup: skip bio association until a non-root blkcg is created
  blk-cgroup: unify bio blkg lookup into a single RCU path
  blk-cgroup: update the blkg lookup hint from the I/O path
  block: check request adjacency before blk_rq_merge_ok()

 block/bfq-cgroup.c          |   2 +-
 block/blk-cgroup-fc-appid.c |   6 +-
 block/blk-cgroup.c          | 185 +++++++++++++++++++++---------------
 block/blk-cgroup.h          |   7 ++
 block/blk-ioprio.c          |   4 +-
 block/blk-merge.c           |  11 ++-
 block/blk-throttle.c        |   2 +-
 block/blk-throttle.h        |   2 +-
 8 files changed, 134 insertions(+), 85 deletions(-)


base-commit: b6a9fa34ce4187cb69d3c588a4bbffc31ce5db8f
-- 
2.39.5
```
