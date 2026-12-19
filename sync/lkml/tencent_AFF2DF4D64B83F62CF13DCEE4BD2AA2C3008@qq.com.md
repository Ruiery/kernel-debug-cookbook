---
title: [PATCH 2/2] nbd: defer socket shutdown to a workqueue
list: linux-block
message_id: tencent_AFF2DF4D64B83F62CF13DCEE4BD2AA2C3008@qq.com
link: https://lore.kernel.org/linux-block/tencent_AFF2DF4D64B83F62CF13DCEE4BD2AA2C3008@qq.com/
---

# [PATCH 2/2] nbd: defer socket shutdown to a workqueue

来源：[https://lore.kernel.org/linux-block/tencent_AFF2DF4D64B83F62CF13DCEE4BD2AA2C3008@qq.com/](https://lore.kernel.org/linux-block/tencent_AFF2DF4D64B83F62CF13DCEE4BD2AA2C3008@qq.com/)

```
nbd_mark_nsock_dead() calls kernel_sock_shutdown(), which takes the
socket lock via inet_shutdown(), while holding &nsock->tx_lock and,
transitively, the block layer chain (q_usage_counter, elevator_lock,
set->srcu, cmd->lock).  Combined with generic edges on the other side --
a setsockopt() on the same socket records sk_lock -> cpu_hotplug_lock
(TCP_TX_DELAY static branch enable), and cgroup_attach_task_all()
records cpu_hotplug_lock -> cgroup_threadgroup_rwsem while fs_reclaim
links threadgroup_rwsem to block IO -- lockdep reports a false "possible
deadlock in cgroup_attach_task_all" cycle.

Move the shutdown to system_percpu_wq, carrying its own file reference
so the socket stays alive even if user space closes the fd in the
meantime.  Fall back to a synchronous shutdown if the allocation fails.

Reported-by: syzbot+95c9d8eea222a3da64f8@syzkaller.appspotmail.com
Closes: https://syzkaller.appspot.com/bug?extid=95c9d8eea222a3da64f8
Signed-off-by: Shuai Liu <847807867@qq.com>
---
 drivers/block/nbd.c | 34 +++++++++++++++++++++++++++++++++-
 1 file changed, 33 insertions(+), 1 deletion(-)

diff --git a/drivers/block/nbd.c b/drivers/block/nbd.c
index 249045fd5cb3..ef1a0066a4c2 100644
--- a/drivers/block/nbd.c
+++ b/drivers/block/nbd.c
@@ -77,6 +77,11 @@ struct link_dead_args {
 	int index;
 };
 
+struct sock_shutdown_args {
+	struct work_struct work;
+	struct socket *sock;
+};
+
 #define NBD_RT_TIMEDOUT			0
 #define NBD_RT_DISCONNECT_REQUESTED	1
 #define NBD_RT_DISCONNECTED		2
@@ -303,6 +308,16 @@ static int nbd_disconnected(struct nbd_config *config)
 		test_bit(NBD_RT_DISCONNECT_REQUESTED, &config->runtime_flags);
 }
 
+static void nbd_sock_shutdown_work(struct work_struct *work)
+{
+	struct sock_shutdown_args *args = container_of(work,
+					struct sock_shutdown_args, work);
+
+	kernel_sock_shutdown(args->sock, SHUT_RDWR);
+	fput(args->sock->file);
+	kfree(args);
+}
+
 static void nbd_mark_nsock_dead(struct nbd_device *nbd, struct nbd_sock *nsock,
 				int notify)
 {
@@ -316,7 +331,24 @@ static void nbd_mark_nsock_dead(struct nbd_device *nbd, struct nbd_sock *nsock,
 		}
 	}
 	if (!nsock->dead) {
-		kernel_sock_shutdown(nsock->sock, SHUT_RDWR);
+		struct sock_shutdown_args *args;
+
+		/*
+		 * Take the socket lock via inet_shutdown() only from a
+		 * workqueue: this path runs under tx_lock and other block
+		 * layer locks, and recording sk_lock -> cpu_hotplug_lock
+		 * (e.g. from a later setsockopt() on the same socket) with
+		 * those locks in the chain closes lockdep cycles.
+		 */
+		args = kmalloc_obj(struct sock_shutdown_args, GFP_NOIO);
+		if (args) {
+			args->sock = nsock->sock;
+			get_file(args->sock->file);
+			INIT_WORK(&args->work, nbd_sock_shutdown_work);
+			queue_work(system_percpu_wq, &args->work);
+		} else {
+			kernel_sock_shutdown(nsock->sock, SHUT_RDWR);
+		}
 		if (atomic_dec_return(&nbd->config->live_connections) == 0) {
 			if (test_and_clear_bit(NBD_RT_DISCONNECT_REQUESTED,
 					       &nbd->config->runtime_flags)) {
-- 
2.43.0
```
