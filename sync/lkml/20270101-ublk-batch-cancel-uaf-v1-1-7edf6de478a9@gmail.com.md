---
title: [PATCH] ublk: don't walk the spliced batch fetch list without evts_lock
list: linux-block
message_id: 20270101-ublk-batch-cancel-uaf-v1-1-7edf6de478a9@gmail.com
link: https://lore.kernel.org/linux-block/20270101-ublk-batch-cancel-uaf-v1-1-7edf6de478a9@gmail.com/
---

# [PATCH] ublk: don't walk the spliced batch fetch list without evts_lock

来源：[https://lore.kernel.org/linux-block/20270101-ublk-batch-cancel-uaf-v1-1-7edf6de478a9@gmail.com/](https://lore.kernel.org/linux-block/20270101-ublk-batch-cancel-uaf-v1-1-7edf6de478a9@gmail.com/)

```
ublk_batch_cancel_queue() splices fcmd_head onto a list on its stack,
drops evts_lock and then reads the first entry without the lock. At the
same time io_uring can cancel the same command from
ublk_batch_cancel_fn(), for example when the server exits while
STOP_DEV or QUIESCE_DEV runs. ublk_batch_cancel_cmd() then still sees
fcmd->node on the stack list, unlinks it, completes the command and
frees the fcmd. The stop path then passes the freed fcmd to
ublk_batch_cancel_cmd() and reads fcmd->node after the free.

Take each entry off the stack list under evts_lock before completing it.
ublk_batch_cancel_fn() then sees an unlinked node and leaves the command
alone, and io_uring_cmd_done() waits for any cancel that is already
running under uring_lock before the fcmd is freed.

Fixes: a4d883755399 ("ublk: add UBLK_U_IO_FETCH_IO_CMDS for batch I/O processing")
Cc: stable@vger.kernel.org
Assisted-by: Claude:claude-opus-5-5
Signed-off-by: Orkun Emin Sarı <sariorkunemin@gmail.com>
---
Based on current mainline (f69035c81d). The window is small: the stop
path has to be preempted between reading the entry and taking
evts_lock. No reproducer was run. Build-tested with LLVM=1 W=1 and
BLK_DEV_UBLK=m.

Josef's "[PATCH 8/9] ublk: claim commands under ub->mutex in
ublk_stop_dev()" from September took each fetch command off the list
under evts_lock as part of a larger rework. That series was superseded
by Ming's "ublk: don't dispatch to canceled io commands", which left
ublk_batch_cancel_queue() as it was, so this is the minimal version of
that hunk.
---
 drivers/block/ublk_drv.c | 19 ++++++++++++++++---
 1 file changed, 16 insertions(+), 3 deletions(-)

diff --git a/drivers/block/ublk_drv.c b/drivers/block/ublk_drv.c
index 4f6a337b81..35f6e34079 100644
--- a/drivers/block/ublk_drv.c
+++ b/drivers/block/ublk_drv.c
@@ -2956,10 +2956,23 @@ static void ublk_batch_cancel_queue(struct ublk_queue *ubq)
 		list_move(&fcmd->node, &ubq->fcmd_head);
 	spin_unlock(&ubq->evts_lock);
 
-	while (!list_empty(&fcmd_list)) {
-		fcmd = list_first_entry(&fcmd_list,
+	/*
+	 * ublk_batch_cancel_fn() may take entries off fcmd_list and free
+	 * them, so only look at the list under evts_lock.
+	 */
+	for (;;) {
+		spin_lock(&ubq->evts_lock);
+		fcmd = list_first_entry_or_null(&fcmd_list,
 				struct ublk_batch_fetch_cmd, node);
-		ublk_batch_cancel_cmd(ubq, fcmd, IO_URING_F_UNLOCKED);
+		if (fcmd)
+			list_del_init(&fcmd->node);
+		spin_unlock(&ubq->evts_lock);
+		if (!fcmd)
+			break;
+
+		io_uring_cmd_done(fcmd->cmd, UBLK_IO_RES_ABORT,
+				  IO_URING_F_UNLOCKED);
+		ublk_batch_free_fcmd(fcmd);
 	}
 }
 

---
base-commit: f69035c81d74357401522b7e4275fa6d7f482a85
change-id: 20261230-ublk-batch-cancel-uaf-e1a711c93f63

Best regards,
--  
Orkun Emin Sarı <sariorkunemin@gmail.com>
```
