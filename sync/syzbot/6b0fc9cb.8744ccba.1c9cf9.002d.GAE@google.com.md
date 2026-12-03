---
title: [syzbot] [nbd?] possible deadlock in mfill_atomic_copy (2)
list: linux-block
source: syzbot
message_id: 6b0fc9cb.8744ccba.1c9cf9.002d.GAE@google.com
link: https://lore.kernel.org/linux-block/6b0fc9cb.8744ccba.1c9cf9.002d.GAE@google.com/
---

# [syzbot] [nbd?] possible deadlock in mfill_atomic_copy (2)

来源：[https://lore.kernel.org/linux-block/6b0fc9cb.8744ccba.1c9cf9.002d.GAE@google.com/](https://lore.kernel.org/linux-block/6b0fc9cb.8744ccba.1c9cf9.002d.GAE@google.com/)

```
Hello,

syzbot found the following issue on:

HEAD commit:    19cc08c1a6a6 Merge tag 'clk-fixes-for-linus-v7.4' of git:/.=
.
git tree:       upstream
console output: https://syzkaller.appspot.com/x/log.txt?x=3D10fef8cd580000
kernel config:  https://syzkaller.appspot.com/x/.config?x=3Dd07b2352498f590=
6
dashboard link: https://syzkaller.appspot.com/bug?extid=3D47b9baba841bdc075=
ade
compiler:       Debian clang version 22.1.8 (1~deb13u5), Debian LLD 22.1.8

Unfortunately, I don't have any reproducer for this issue yet.

Downloadable assets:
disk image: https://storage.googleapis.com/syzbot-assets/65750e0780e0/disk-=
19cc08c1.raw.xz
vmlinux: https://storage.googleapis.com/syzbot-assets/7910ac637ef0/vmlinux-=
19cc08c1.xz
kernel image: https://storage.googleapis.com/syzbot-assets/d6b8d3ab3024/bzI=
mage-19cc08c1.xz

AI-generated root cause summary:
In drivers/block/nbd.c, nbd_add_socket() and nbd_genl_reconnect_sock_cb() l=
ook
up a userspace socket file descriptor via sockfd_lookup() and call
nbd_reclassify_socket() to assign the socket an NBD-specific lockdep class
(sk_lock-AF_INET-NBD). However, nbd_reclassify_socket() silently returns wi=
thout
reclassifying if sock_allow_reclassification(sk) is false (e.g., when a
concurrent userspace call or softirq holds sk->sk_lock), leaving the NBD so=
cket
in the generic sk_lock-AF_INET class. Because nbd_mark_nsock_dead() acquire=
s
sk->sk_lock via kernel_sock_shutdown() while holding nsock->tx_lock=E2=80=
=94which sits
under block-layer and fs_reclaim dependencies (fs_reclaim -> q_usage_counte=
r ->
q->elevator_lock -> set->srcu -> cmd->lock -> nsock->tx_lock)=E2=80=94retai=
ning the
shared sk_lock-AF_INET class links fs_reclaim to mm->mmap_lock (via
tcp_sendmsg_locked() -> __might_fault()) and creates a circular dependency =
with
hugetlb locking (mm->mmap_lock -> hugetlb_fault_mutex_table -> resv_map->rw=
_sema
-> fs_reclaim).

full analysis:  https://syzkaller.appspot.com/x/ai_root_cause?x=3D47b9baba8=
41bdc075ade

IMPORTANT: if you fix the issue, please add the following tag to the commit=
:
Reported-by: syzbot+47b9baba841bdc075ade@syzkaller.appspotmail.com

=3D=3D=3D=3D=3D=3D=3D=3D=3D=3D=3D=3D=3D=3D=3D=3D=3D=3D=3D=3D=3D=3D=3D=3D=3D=
=3D=3D=3D=3D=3D=3D=3D=3D=3D=3D=3D=3D=3D=3D=3D=3D=3D=3D=3D=3D=3D=3D=3D=3D=3D=
=3D=3D=3D=3D
WARNING: possible circular locking dependency detected
syzkaller #0 Tainted: G             L    =20
------------------------------------------------------
syz.5.1556/10634 is trying to acquire lock:
ffff888067b014e0 (&resv_map->rw_sema){++++}-{4:4}, at: mfill_atomic_hugetlb=
 mm/userfaultfd.c:841 [inline]
ffff888067b014e0 (&resv_map->rw_sema){++++}-{4:4}, at: mfill_atomic mm/user=
faultfd.c:974 [inline]
ffff888067b014e0 (&resv_map->rw_sema){++++}-{4:4}, at: mfill_atomic_copy+0x=
ba3/0x14e0 mm/userfaultfd.c:1016

but task is already holding lock:
ffff888022e8e170 (&hugetlb_fault_mutex_table[i]){+.+.}-{4:4}, at: mfill_ato=
mic_hugetlb mm/userfaultfd.c:840 [inline]
ffff888022e8e170 (&hugetlb_fault_mutex_table[i]){+.+.}-{4:4}, at: mfill_ato=
mic mm/userfaultfd.c:974 [inline]
ffff888022e8e170 (&hugetlb_fault_mutex_table[i]){+.+.}-{4:4}, at: mfill_ato=
mic_copy+0xb96/0x14e0 mm/userfaultfd.c:1016

which lock already depends on the new lock.


the existing dependency chain (in reverse order) is:

-> #9 (&hugetlb_fault_mutex_table[i]){+.+.}-{4:4}:
       __mutex_lock_common kernel/locking/mutex.c:646 [inline]
       __mutex_lock+0x197/0x15a0 kernel/locking/mutex.c:821
       hugetlb_fault+0x3b5/0x1450 mm/hugetlb.c:6165
       handle_mm_fault+0x2026/0x2f80 mm/memory.c:7014
       faultin_page mm/gup.c:1140 [inline]
       __get_user_pages+0x102b/0x1e90 mm/gup.c:1442
       populate_vma_page_range+0x311/0x3f0 mm/gup.c:1878
       __mm_populate+0x25f/0x390 mm/gup.c:1981
       mm_populate include/linux/mm.h:4513 [inline]
       vm_mmap_pgoff+0x36e/0x520 mm/util.c:586
       ksys_mmap_pgoff+0x57d/0x760 mm/mmap.c:619
       do_syscall_x64 arch/x86/entry/syscall_64.c:61 [inline]
       do_syscall_64+0x171/0x540 arch/x86/entry/syscall_64.c:89
       entry_SYSCALL_64_after_hwframe+0x77/0x7f

-> #8 (&mm->mmap_lock){++++}-{4:4}:
       __might_fault+0xcb/0x130 mm/memory.c:7607
       _copy_from_iter+0x100/0x1680 lib/iov_iter.c:271
       copy_from_iter include/linux/uio.h:236 [inline]
       copy_from_iter_full include/linux/uio.h:253 [inline]
       skb_do_copy_data_nocache include/net/sock.h:2345 [inline]
       skb_copy_to_page_nocache include/net/sock.h:2371 [inline]
       tcp_sendmsg_locked+0x244e/0x57c0 net/ipv4/tcp.c:1324
       tcp_sendmsg+0x2f/0x50 net/ipv4/tcp.c:1467
       sock_sendmsg_nosec+0x10f/0x190 net/socket.c:801
       __sock_sendmsg net/socket.c:818 [inline]
       sock_write_iter+0x2de/0x3e0 net/socket.c:1269
       new_sync_write fs/read_write.c:575 [inline]
       vfs_write+0x612/0xba0 fs/read_write.c:667
       ksys_write+0x150/0x270 fs/read_write.c:719
       do_syscall_x64 arch/x86/entry/syscall_64.c:61 [inline]
       do_syscall_64+0x171/0x540 arch/x86/entry/syscall_64.c:89
       entry_SYSCALL_64_after_hwframe+0x77/0x7f

-> #7 (sk_lock-AF_INET){+.+.}-{0:0}:
       lock_sock_nested+0x41/0x100 net/core/sock.c:3909
       lock_sock include/net/sock.h:1717 [inline]
       inet_shutdown+0x6a/0x390 net/ipv4/af_inet.c:913
       nbd_mark_nsock_dead+0x2cb/0x550 drivers/block/nbd.c:319
       recv_work+0x1d14/0x1e30 drivers/block/nbd.c:1030
       process_one_work kernel/workqueue.c:3497 [inline]
       process_scheduled_works+0xc5d/0x1650 kernel/workqueue.c:3580
       worker_thread+0xa47/0xfb0 kernel/workqueue.c:3661
       kthread+0x38b/0x480 kernel/kthread.c:436
       ret_from_fork+0x514/0xb70 arch/x86/kernel/process.c:158
       ret_from_fork_asm+0x1a/0x30 arch/x86/entry/entry_64.S:245

-> #6 (&nsock->tx_lock){+.+.}-{4:4}:
       __mutex_lock_common kernel/locking/mutex.c:646 [inline]
       __mutex_lock+0x197/0x15a0 kernel/locking/mutex.c:821
       nbd_handle_cmd drivers/block/nbd.c:1143 [inline]
       nbd_queue_rq+0x373/0xff0 drivers/block/nbd.c:1207
       blk_mq_dispatch_rq_list+0x499/0x1990 block/blk-mq.c:2141
       __blk_mq_do_dispatch_sched block/blk-mq-sched.c:168 [inline]
       blk_mq_do_dispatch_sched block/blk-mq-sched.c:182 [inline]
       __blk_mq_sched_dispatch_requests+0xd36/0x1580 block/blk-mq-sched.c:3=
07
       blk_mq_sched_dispatch_requests+0xd7/0x190 block/blk-mq-sched.c:329
       blk_mq_run_work_fn+0x167/0x2f0 block/blk-mq.c:2556
       process_one_work kernel/workqueue.c:3497 [inline]
       process_scheduled_works+0xc5d/0x1650 kernel/workqueue.c:3580
       worker_thread+0xa47/0xfb0 kernel/workqueue.c:3661
       kthread+0x38b/0x480 kernel/kthread.c:436
       ret_from_fork+0x514/0xb70 arch/x86/kernel/process.c:158
       ret_from_fork_asm+0x1a/0x30 arch/x86/entry/entry_64.S:245

-> #5 (&cmd->lock){+.+.}-{4:4}:
       __mutex_lock_common kernel/locking/mutex.c:646 [inline]
       __mutex_lock+0x197/0x15a0 kernel/locking/mutex.c:821
       nbd_queue_rq+0xc1/0xff0 drivers/block/nbd.c:1199
       blk_mq_dispatch_rq_list+0x499/0x1990 block/blk-mq.c:2141
       __blk_mq_do_dispatch_sched block/blk-mq-sched.c:168 [inline]
       blk_mq_do_dispatch_sched block/blk-mq-sched.c:182 [inline]
       __blk_mq_sched_dispatch_requests+0xd36/0x1580 block/blk-mq-sched.c:3=
07
       blk_mq_sched_dispatch_requests+0xd7/0x190 block/blk-mq-sched.c:329
       blk_mq_run_work_fn+0x167/0x2f0 block/blk-mq.c:2556
       process_one_work kernel/workqueue.c:3497 [inline]
       process_scheduled_works+0xc5d/0x1650 kernel/workqueue.c:3580
       worker_thread+0xa47/0xfb0 kernel/workqueue.c:3661
       kthread+0x38b/0x480 kernel/kthread.c:436
       ret_from_fork+0x514/0xb70 arch/x86/kernel/process.c:158
       ret_from_fork_asm+0x1a/0x30 arch/x86/entry/entry_64.S:245

-> #4 (set->srcu){.+.+}-{0:0}:
       srcu_lock_sync include/linux/srcu.h:261 [inline]
       __synchronize_srcu+0xca/0x2f0 kernel/rcu/srcutree.c:1662
       elevator_switch+0x1e8/0x7b0 block/elevator.c:576
       e
```
