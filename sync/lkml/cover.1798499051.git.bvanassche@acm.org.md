---
title: [PATCH v2 0/9] nbd: Defer request transmission to a workqueue
list: linux-block
message_id: cover.1798499051.git.bvanassche@acm.org
link: https://lore.kernel.org/linux-block/cover.1798499051.git.bvanassche@acm.org/
---

# [PATCH v2 0/9] nbd: Defer request transmission to a workqueue

来源：[https://lore.kernel.org/linux-block/cover.1798499051.git.bvanassche@acm.org/](https://lore.kernel.org/linux-block/cover.1798499051.git.bvanassche@acm.org/)

```
Hi Jens,

The NBD driver transmits requests over sockets owned by user space
directly from nbd_queue_rq(). Hence, sk_lock is acquired while blk-mq
holds q->q_usage_counter and set->srcu. Since other kernel code acquires
sk_lock before fs_reclaim, mm->mmap_lock and other subsystem locks,
syzbot reports multiple circular locking dependencies. Socket lockdep
reclassification, the existing workaround, introduces new races and
module reference count leaks, and does not suppress all of these reports.

This patch series fixes these lockdep complaints by deferring request
transmission to a workqueue, similar to the loop driver, and by removing
the socket lockdep reclassification code. Since requests are no longer
transmitted from a context in which signals can be pending, the
partial-send handling code is removed.

This patch series is organized as follows:
 - Patches 1 and 2 fix existing bugs: a missing wakeup and a lock
   inversion involving cpu_hotplug_lock.
 - Patch 3 enables Clang context analysis for the NBD driver.
 - Patches 4 and 5 prepare for deferring request transmission.
 - Patch 6 defers request transmission to a workqueue.
 - Patches 7 and 8 remove code that is no longer necessary.
 - Patch 9 passes MSG_MORE while more requests are queued.

Performance
=3D=3D=3D=3D=3D=3D=3D=3D=3D=3D=3D

All tests were run in a KVM guest with 16 vCPUs and with an in-memory
NBD server running inside the guest. "Before" is the kernel without this
series. Differences of a few percent are within the noise.

Unix sockets, median of 8 runs (4k results are in IOPS):

                               before       after    change
  4k write, QD=3D1               16.0K        15.8K      -1%
  4k read, QD=3D1                15.7K        15.5K      -1%
  4k write, QD=3D32, 1 conn      233.9K       231.7K     -1%
  4k read, QD=3D32, 1 conn       143.5K       154.1K     +7%
  4k write, QD=3D32, 4 conn      181.4K       182.4K     +1%
  4k read, QD=3D32, 4 conn       197.8K       192.8K     -3%
  4M write                     2.75 GB/s    2.98 GB/s  +8%
  4M read                      4.90 GB/s    5.35 GB/s  +9%

TCP over loopback, median of 6 (before) and 5 (after) runs (4k results ar=
e
in IOPS):

                               before       after    change
  4k write, QD=3D1               16.1K        15.9K      -2%
  4k read, QD=3D1                16.3K        16.0K      -2%
  4k write, QD=3D32, 1 conn      32.6K        40.9K     +25%
  4k read, QD=3D32, 1 conn       26.2K        30.7K     +17%
  4k write, QD=3D32, 4 conn      90.7K        130.8K    +44%
  4k read, QD=3D32, 4 conn       95.8K        123.8K    +29%
  4k write, QD=3D32, kTLS        26.5K        30.7K     +16%
  4k read, QD=3D32, kTLS         29.1K        31.8K      +9%
  4M write                     2.35 GB/s    3.34 GB/s +42%
  4M read                      4.26 GB/s    4.75 GB/s +12%

Average latency of 4k reads and write throughput during writeback:

                               before       after
  TCP, 1 Gbit/s, latency       30.3 ms      29.3 ms
  TCP, 10 Gbit/s, latency      0.41 ms      3.91 ms
  TCP, 10 Gbit/s, throughput   690 MB/s     910 MB/s
  Unix, latency                0.21 ms      1.47 ms
  Unix, throughput             1447 MB/s    2234 MB/s

Hence, there is one remaining regression: reads that are submitted during
writeback over a fast link take longer. Reads no longer wait for queued
writes, but a read still has to wait for the write that is being
transmitted. That write can be up to 4 MiB since commit 9b8b84879d4a
("block: Increase BLK_DEF_MAX_SECTORS_CAP"). Setting max_sectors_kb to
1024 reduces the latency at 10 Gbit/s to about 1.2 ms but also reduces
the throughput of large direct writes by about 40%. Hence, this series
does not change the default.

Testing
=3D=3D=3D=3D=3D=3D=3D

The following has been tested with lockdep and KASAN enabled, over TCP
and over Unix sockets, without triggering any lockdep or KASAN reports:
 - Data verification with one and with multiple connections. For TCP, als=
o
   with kTLS.
 - Reconnecting and disconnecting under load.
 - NBD_DISCONNECT, NBD_CLEAR_SOCK and signals sent to NBD_DO_IT.
 - A server that stops responding, with a timeout configured.
 - Requests that fail validation while the socket is corked.

The mount_clear_sock workload of blktests nbd/003 takes as long as before
this series. The other blktests have not been run and behavior under
memory pressure has not been tested.

If no timeout has been configured and the server stops reading while
keeping the connection open, NBD_CLEAR_SOCK and netlink disconnect block
on nsock->tx_lock until the server resumes. This happens with and without
this series and is not addressed here. Killing the process that submits
I/O in this state over a Unix socket, after NBD_CLEAR_SOCK was issued,
triggered the following crash without this series but not with it. Patch =
6
makes the code involved unreachable and patch 8 removes it:

  BUG: kernel NULL pointer dereference, address: 00000000000000f8
  Workqueue: events nbd_pending_cmd_work
  RIP: 0010:nbd_pending_cmd_work+0x21/0x120

An AI coding assistant has been used to prepare these patches and also
this cover letter.

Changes since v1
=3D=3D=3D=3D=3D=3D=3D=3D=3D=3D=3D=3D=3D=3D=3D=3D

Changes requested by Josef:
 - Removed the nbd_reclassify_socket() call that was added by commit
   553d28925fde ("nbd: Reclassify sockets in the reconnect path"). This
   fixes the build.
 - Changed the send workqueue from WQ_UNBOUND into WQ_PERCPU. This
   addresses the QD=3D1 regression that was also a concern for Jens: abou=
t
   18% in my measurements of v1 and 1-2% in the above measurements.
 - Added a second list for writes such that reads do not wait behind
   queued writes. With v1, Josef measured an increase of the read latency
   during writeback from 35 ms to 930 ms at 1 Gbit/s. With v2 there is no
   increase at that speed. To prevent write starvation, at most 16 other
   requests are sent while a write is waiting.
 - Added patch 9, which passes MSG_MORE while more requests are queued.
   The socket is uncorked by calling splice_eof() such that this also
   works for kTLS and such that TCP_CORK is preserved if it has been set
   by user space.

Other functional changes:
 - Patch 2: added the missing READ_ONCE() calls in find_fallback().
 - Patch 6: nbd_tx_work() requeues itself after 5 ms or if need_resched()
   returns true instead of running for as long as requests are queued.
   nbd_clear_que() calls drain_workqueue() instead of flush_workqueue().
 - Patch 6: dropped BLK_MQ_F_BLOCKING because nbd_queue_rq() no longer
   sleeps. nbd_clear_que() uses an expedited RCU grace period such that
   NBD_CLEAR_SOCK remains fast.

Other changes:
 - Added patch 3, which enables context analysis, and annotated the new
   request lists with __guarded_by().
 - Moved the sk_set_memalloc() patch from position 5 to position 2.
 - Combined v1 patches 7 and 8 into patch 8.
 - Patch 1: added a Fixes: tag.
 - Patch 5: corrected the description of the race between
   nbd_add_socket() and I/O.
 - Patches 6 and 7: added references to three more syzbot reports
   (reported by Wahid).
 - Patch 8: described a NULL pointer dereference in the partial-send
   handling.
 - Rebased on top of the latest block/for-next branch.

Please consider this patch series for the next merge window.

Thanks,

Bart.

Link: https://lore.kernel.org/linux-block/cover.1794865298.git.bvanassche=
@acm.org/ [v1]

Bart Van Assche (9):
  nbd: Wake up config->conn_wait when setting NBD_RT_DISCONNECTED
  nbd: Call sk_set_memalloc() outside nsock->tx_lock
  nbd: Enable context analysis
  nbd: Requeue requests directly in nbd_send_cmd()
  nbd: Stop taking a config_refs reference per request
  nbd: Defer request transmission to a workqueue
  nbd: Remove socket lockdep reclassification
  nbd: Remove the partial-send handling
  nbd: Pass MSG_MORE while more requests are queued

 drivers/block/Makefile |   2 +
 drivers/block/nbd.
```
