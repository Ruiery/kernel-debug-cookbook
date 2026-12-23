---
title: [PATCH v3] blk-mq-sched: preserve nr_requests and async_depth across nr_hw_queues updates
list: linux-block
message_id: 20261223-preserve-nr-requests-v3-1-86881bbcd926@gmail.com
link: https://lore.kernel.org/linux-block/20261223-preserve-nr-requests-v3-1-86881bbcd926@gmail.com/
---

# [PATCH v3] blk-mq-sched: preserve nr_requests and async_depth across nr_hw_queues updates

来源：[https://lore.kernel.org/linux-block/20261223-preserve-nr-requests-v3-1-86881bbcd926@gmail.com/](https://lore.kernel.org/linux-block/20261223-preserve-nr-requests-v3-1-86881bbcd926@gmail.com/)

```
From: Muness Castle <muness@gmail.com>

When __blk_mq_update_nr_hw_queues() reallocates scheduler resources for
queues that already have an I/O scheduler attached,
blk_mq_alloc_sched_res_batch() calls blk_mq_alloc_sched_res(), which
always sizes scheduler tags using blk_mq_default_nr_requests(set). On
reattach, blk_mq_init_sched() overwrites q->nr_requests with
et->nr_requests, and each scheduler's ->init_sched() resets
q->async_depth back to the default derived from q->nr_requests. This
silently reverts userspace queue/nr_requests and queue/async_depth
tuning after events such as controller resets, queue-count changes, or
resume.

Pass nr_requests into blk_mq_alloc_sched_res(). Keep
blk_mq_default_nr_requests(set) for explicit scheduler switches in
elevator_change(), and pass q->nr_requests from
blk_mq_alloc_sched_res_batch() so the existing queue depth is preserved
across nr_hw_queues updates.

To also preserve a user-configured queue/async_depth without adding
tagset-wide locking to queue_async_depth_store(), capture q->async_depth
under q->elevator_lock inside elevator_switch() just before
elevator_exit() tears down the scheduler tags, and return it from
elevator_set_none() into elv_change_ctx in blk_mq_elv_switch_none().
After reattaching the elevator in elv_update_nr_hw_queues(), restore
min(ctx->async_depth, q->nr_requests) followed by ->depth_updated().
This serializes the snapshot against concurrent queue_async_depth_store()
writes via q->elevator_lock while avoiding spurious -EBUSY collisions on
shared tag sets.

Tested with null_blk (hw_queue_depth=64) in QEMU arm64 with
CONFIG_PROVE_LOCKING=y across submit_queues 1 -> 2 -> 1 for both
non-shared and shared_tags=1 tagsets with mq-deadline (1024/64), kyber
(512/100), and bfq (512/64); an explicit mq-deadline -> kyber switch
still resets to defaults (128/96), and concurrent nr_requests and
async_depth updates across two shared-tagset devices complete with zero
-EBUSY errors and no lockdep warnings.

Signed-off-by: Muness Castle <muness@gmail.com>
---
Thanks Jens and Nilay for the v2 reviews. Reproduced the spurious -EBUSY
and addressed in v3:
- Drop the down_read_trylock(&set->update_nr_hwq_lock) addition in
  queue_async_depth_store() to avoid spurious -EBUSY collisions across
  devices sharing a tag set (per Jens Axboe's review). Reproduced in
  QEMU with two shared_tags=1 null_blk devices updating nr_requests on
  one while writing async_depth 1,000 times on the other: v2 hit
  18,911/999 spurious -EBUSY errors vs. 0/0 on v3 (505/1,000 ok).
- Capture q->async_depth under q->elevator_lock inside elevator_switch()
  just before elevator_exit() tears down the scheduler tags, and return
  it from elevator_set_none() into elv_change_ctx (addressing Nilay
  Shroff's concern about reading q->async_depth outside elevator_lock).
- Re-tested in QEMU arm64 with CONFIG_PROVE_LOCKING=y across
  submit_queues 1 -> 2 -> 1 (non-shared and shared_tags=1) and
  concurrent shared-tagset sysfs updates with no lockdep warnings.
- Link to v2: https://patch.msgid.link/20261223-preserve-nr-requests-v2-1-5f98daf7747f@gmail.com

Changes in v2:
- Preserve user-configured queue/async_depth across nr_hw_queues updates
  by saving q->async_depth in elv_change_ctx before elevator_set_none()
  and restoring it via ->depth_updated() after reattach (per Jens Axboe's
  review).
- Serialize queue_async_depth_store() with down_read_trylock() on
  set->update_nr_hwq_lock so saving q->async_depth in
  blk_mq_elv_switch_none() cannot race with concurrent sysfs writes.
- Re-tested in QEMU arm64 with CONFIG_PROVE_LOCKING=y across custom
  nr_requests/async_depth combinations and concurrent sysfs race stress.
- Link to v1: https://patch.msgid.link/20261222-preserve-nr-requests-v1-1-12e7943c7635@gmail.com
---
 block/blk-mq-sched.c |  9 +++++----
 block/blk-mq-sched.h |  3 ++-
 block/blk-mq.c       |  2 +-
 block/blk.h          |  2 +-
 block/elevator.c     | 18 ++++++++++++++++--
 block/elevator.h     |  2 ++
 6 files changed, 27 insertions(+), 9 deletions(-)

diff --git a/block/blk-mq-sched.c b/block/blk-mq-sched.c
index d7b45778732b..2ef2f2fca7ea 100644
--- a/block/blk-mq-sched.c
+++ b/block/blk-mq-sched.c
@@ -552,12 +552,12 @@ struct elevator_tags *blk_mq_alloc_sched_tags(struct blk_mq_tag_set *set,
 int blk_mq_alloc_sched_res(struct request_queue *q,
 		struct elevator_type *type,
 		struct elevator_resources *res,
-		unsigned int nr_hw_queues)
+		unsigned int nr_hw_queues,
+		unsigned int nr_requests)
 {
 	struct blk_mq_tag_set *set = q->tag_set;
 
-	res->et = blk_mq_alloc_sched_tags(set, nr_hw_queues,
-			blk_mq_default_nr_requests(set));
+	res->et = blk_mq_alloc_sched_tags(set, nr_hw_queues, nr_requests);
 	if (!res->et)
 		return -ENOMEM;
 
@@ -595,7 +595,8 @@ int blk_mq_alloc_sched_res_batch(struct xarray *elv_tbl,
 			}
 
 			ret = blk_mq_alloc_sched_res(q, q->elevator->type,
-					&ctx->res, nr_hw_queues);
+					&ctx->res, nr_hw_queues,
+					q->nr_requests);
 			if (ret)
 				goto out_unwind;
 		}
diff --git a/block/blk-mq-sched.h b/block/blk-mq-sched.h
index 5678e15bd33c..c085b49cb590 100644
--- a/block/blk-mq-sched.h
+++ b/block/blk-mq-sched.h
@@ -28,7 +28,8 @@ struct elevator_tags *blk_mq_alloc_sched_tags(struct blk_mq_tag_set *set,
 int blk_mq_alloc_sched_res(struct request_queue *q,
 		struct elevator_type *type,
 		struct elevator_resources *res,
-		unsigned int nr_hw_queues);
+		unsigned int nr_hw_queues,
+		unsigned int nr_requests);
 int blk_mq_alloc_sched_res_batch(struct xarray *elv_tbl,
 		struct blk_mq_tag_set *set, unsigned int nr_hw_queues);
 int blk_mq_alloc_sched_ctx_batch(struct xarray *elv_tbl,
diff --git a/block/blk-mq.c b/block/blk-mq.c
index b33d9ddae4b9..b9223bea8fbb 100644
--- a/block/blk-mq.c
+++ b/block/blk-mq.c
@@ -5227,7 +5227,7 @@ static int blk_mq_elv_switch_none(struct request_queue *q,
 		 * taken above later.
 		 */
 		ctx->type = q->elevator->type;
-		elevator_set_none(q);
+		ctx->async_depth = elevator_set_none(q);
 	}
 	return 0;
 }
diff --git a/block/blk.h b/block/blk.h
index 6e4fa080e345..e86b172b74f5 100644
--- a/block/blk.h
+++ b/block/blk.h
@@ -355,7 +355,7 @@ bool blk_insert_flush(struct request *rq);
 void elv_update_nr_hw_queues(struct request_queue *q,
 		struct elv_change_ctx *ctx);
 void elevator_set_default(struct request_queue *q);
-void elevator_set_none(struct request_queue *q);
+unsigned int elevator_set_none(struct request_queue *q);
 
 ssize_t part_size_show(struct device *dev, struct device_attribute *attr,
 		char *buf);
diff --git a/block/elevator.c b/block/elevator.c
index 502858417175..9f3e5d277657 100644
--- a/block/elevator.c
+++ b/block/elevator.c
@@ -578,6 +578,8 @@ static int elevator_switch(struct request_queue *q, struct elv_change_ctx *ctx)
 
 	if (q->elevator) {
 		ctx->old = q->elevator;
+		if (!new_e)
+			ctx->async_depth = q->async_depth;
 		elevator_exit(q);
 	}
 
@@ -676,7 +678,8 @@ static int elevator_change(struct request_queue *q, struct elv_change_ctx *ctx)
 
 	if (strncmp(ctx->name, "none", 4)) {
 		ret = blk_mq_alloc_sched_res(q, ctx->type, &ctx->res,
-				set->nr_hw_queues);
+				set->nr_hw_queues,
+				blk_mq_default_nr_requests(set));
 		if (ret)
 			return ret;
 	}
@@ -725,6 +728,15 @@ void elv_update_nr_hw_queues(struct request_queue *q,
 		mutex_lock(&q->elevator_lock);
 		/* force to reattach elevator after nr_hw_queue is updated */
 		ret = elevator_switch(q, ctx);
+		if (!ret && ctx->async_depth) {
+			/*
+			 * ->init_sched() set the default async_depth for
+			 * q->nr_requests, put back what the queue had.
+			 */
+			q->async_depth = min(ctx->async_depth, q->nr_requests);
+			if (ctx->type->ops.depth_updated)
+				ctx->type->ops.depth_updated(q);
+		}
 		mutex_unlock(&q->elevator_lock);
 	}
 	blk_mq_unfreeze_queue_nomemrestore(q);
@@ -776,7 +788,7 @@ void elevator_set_default(struct request_queue *q)
 	elevator_put(ctx.type);
 }
 
-void elevator_set_none(struct request_queue *q)
+unsigned int elevator_set_none(struct request_que
```
