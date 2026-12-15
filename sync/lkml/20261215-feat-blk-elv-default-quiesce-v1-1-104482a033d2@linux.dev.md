---
title: [PATCH] block: skip quiescing the queue for the default elevator
list: linux-block
message_id: 20261215-feat-blk-elv-default-quiesce-v1-1-104482a033d2@linux.dev
link: https://lore.kernel.org/linux-block/20261215-feat-blk-elv-default-quiesce-v1-1-104482a033d2@linux.dev/
---

# [PATCH] block: skip quiescing the queue for the default elevator

来源：[https://lore.kernel.org/linux-block/20261215-feat-blk-elv-default-quiesce-v1-1-104482a033d2@linux.dev/](https://lore.kernel.org/linux-block/20261215-feat-blk-elv-default-quiesce-v1-1-104482a033d2@linux.dev/)

```
elevator_set_default() attaches mq-deadline from blk_register_queue(),
before add_disk_final() makes the block device openable, so only
passthrough requests can reach the queue. Commit 245a489e81e1 ("block:
avoid to quiesce queue in elevator_init_mq") relied on this to set up
the default elevator with the queue frozen and the dispatch work
cancelled, without quiescing it.

The default elevator now goes through elevator_switch(), which quiesces
the queue again, so adding a disk with a scheduler waits for an RCU
grace period, or an SRCU one for BLK_MQ_F_BLOCKING tag sets. The comment
in elevator_change() still says the quiesce is not needed. Disks added
one after another, such as multipath maps created at boot, pay for it
once each.

Skip the quiesce when elevator_set_default() changes the elevator.

Creating 16 request-based dm-multipath devices one after another, and
adding a scsi_debug host with 32 LUNs, on a 32 vCPU VM, median of the
per-boot medians of 10 runs over 3 boots of each kernel, range of the
per-boot medians in parentheses:

  operation          before (ms)           after (ms)          change
  16 dm-multipath    255.9 (251.3-256.4)   106.0 (103.8-108.1)   -59%
  32 scsi_debug LUNs 124.5 (122.8-125.8)   118.1 (115.1-121.3)    -5%

Fixes: 1e44bedbc921 ("block: unifying elevator change")
Signed-off-by: Qiliang Yuan <qiliang.yuan@linux.dev>
---
 block/elevator.c | 7 +++++--
 block/elevator.h | 2 ++
 2 files changed, 7 insertions(+), 2 deletions(-)

diff --git a/block/elevator.c b/block/elevator.c
index 66edf1a5768a8..8a022f6133d33 100644
--- a/block/elevator.c
+++ b/block/elevator.c
@@ -573,7 +573,8 @@ static int elevator_switch(struct request_queue *q, struct elv_change_ctx *ctx)
 			return -EINVAL;
 	}
 
-	blk_mq_quiesce_queue(q);
+	if (!ctx->no_quiesce)
+		blk_mq_quiesce_queue(q);
 
 	if (q->elevator) {
 		ctx->old = q->elevator;
@@ -594,7 +595,8 @@ static int elevator_switch(struct request_queue *q, struct elv_change_ctx *ctx)
 	blk_add_trace_msg(q, "elv switch: %s", ctx->name);
 
 out_unfreeze:
-	blk_mq_unquiesce_queue(q);
+	if (!ctx->no_quiesce)
+		blk_mq_unquiesce_queue(q);
 
 	if (ret) {
 		pr_warn("elv: switch to \"%s\" failed, falling back to \"none\"\n",
@@ -731,6 +733,7 @@ void elevator_set_default(struct request_queue *q)
 	struct elv_change_ctx ctx = {
 		.name = "mq-deadline",
 		.no_uevent = true,
+		.no_quiesce = true,
 	};
 	int err;
 
diff --git a/block/elevator.h b/block/elevator.h
index 3eb32516be0b1..b55b7e7ec977d 100644
--- a/block/elevator.h
+++ b/block/elevator.h
@@ -43,6 +43,8 @@ struct elevator_resources {
 struct elv_change_ctx {
 	const char *name;
 	bool no_uevent;
+	/* set before the disk is added, when freezing the queue is enough */
+	bool no_quiesce;
 
 	/* for unregistering old elevator */
 	struct elevator_queue *old;

---
base-commit: 741be8d29b7ed4f9410ff8e70589e93b816f150a
change-id: 20261214-feat-blk-elv-default-quiesce-66e33a39d9ab

Best regards,
-- 
Qiliang Yuan <qiliang.yuan@linux.dev>
```
