---
title: [PATCH v2] blk-mq-sched: preserve nr_requests and async_depth across nr_hw_queues updates
list: linux-block
message_id: 20261223-preserve-nr-requests-v2-1-5f98daf7747f@gmail.com
link: https://lore.kernel.org/linux-block/20261223-preserve-nr-requests-v2-1-5f98daf7747f@gmail.com/
---

# [PATCH v2] blk-mq-sched: preserve nr_requests and async_depth across nr_hw_queues updates

来源：[https://lore.kernel.org/linux-block/20261223-preserve-nr-requests-v2-1-5f98daf7747f@gmail.com/](https://lore.kernel.org/linux-block/20261223-preserve-nr-requests-v2-1-5f98daf7747f@gmail.com/)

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

To also preserve a user-configured queue/async_depth, save
q->async_depth in elv_change_ctx before switching the elevator to none
in blk_mq_elv_switch_none(), and restore min(ctx->async_depth,
q->nr_requests) followed by ->depth_updated() after reattaching in
elv_update_nr_hw_queues(). Guard queue_async_depth_store() with
down_read_trylock(&set->update_nr_hwq_lock), matching
queue_requests_store() and elv_iosched_store(), so reading
q->async_depth in blk_mq_elv_switch_none() is serialized against
concurrent sysfs writes and writers get -EBUSY rather than a spurious
-EINVAL while the elevator is transiently detached.

Tested with null_blk (hw_queue_depth=64) in QEMU arm64 with
CONFIG_PROVE_LOCKING=y across submit_queues 1 -> 2 -> 1 for both
non-shared and shared_tag_bitmap=1 tagsets with mq-deadline (1024/64
and 32/16), kyber (512/100), and bfq (512/64); an explicit
mq-deadline -> kyber switch still resets to defaults (128/96), and
concurrent queue/async_depth writes against submit_queues updates
return -EBUSY cleanly with no lockdep warnings.

Signed-off-by: Muness Castle <muness@gmail.com>
---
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

To: Jens Axboe <axboe@kernel.dk>
Cc: linux-block@vger.kernel.org
---
 block/blk-mq-sched.c |  9 +++++----
 block/blk-mq-sched.h |  3 ++-
 block/blk-mq.c       |  1 +
 block/blk-sysfs.c    |  6 ++++++
 block/elevator.c     | 12 +++++++++++-
 block/elevator.h     |  2 ++
 6 files changed, 27 insertions(+), 6 deletions(-)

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
index b33d9ddae4b9..b1bb5382e61c 100644
--- a/block/blk-mq.c
+++ b/block/blk-mq.c
@@ -5227,6 +5227,7 @@ static int blk_mq_elv_switch_none(struct request_queue *q,
 		 * taken above later.
 		 */
 		ctx->type = q->elevator->type;
+		ctx->async_depth = q->async_depth;
 		elevator_set_none(q);
 	}
 	return 0;
diff --git a/block/blk-sysfs.c b/block/blk-sysfs.c
index 520972676ab4..af4684ef5191 100644
--- a/block/blk-sysfs.c
+++ b/block/blk-sysfs.c
@@ -145,6 +145,7 @@ static ssize_t
 queue_async_depth_store(struct gendisk *disk, const char *page, size_t count)
 {
 	struct request_queue *q = disk->queue;
+	struct blk_mq_tag_set *set;
 	unsigned int memflags;
 	unsigned long nr;
 	int ret;
@@ -159,6 +160,10 @@ queue_async_depth_store(struct gendisk *disk, const char *page, size_t count)
 	if (nr == 0)
 		return -EINVAL;
 
+	set = q->tag_set;
+	if (!down_read_trylock(&set->update_nr_hwq_lock))
+		return -EBUSY;
+
 	memflags = blk_mq_freeze_queue(q);
 	scoped_guard(mutex, &q->elevator_lock) {
 		if (q->elevator) {
@@ -170,6 +175,7 @@ queue_async_depth_store(struct gendisk *disk, const char *page, size_t count)
 		}
 	}
 	blk_mq_unfreeze_queue(q, memflags);
+	up_read(&set->update_nr_hwq_lock);
 
 	return ret;
 }
diff --git a/block/elevator.c b/block/elevator.c
index 502858417175..81e3c050c2b8 100644
--- a/block/elevator.c
+++ b/block/elevator.c
@@ -676,7 +676,8 @@ static int elevator_change(struct request_queue *q, struct elv_change_ctx *ctx)
 
 	if (strncmp(ctx->name, "none", 4)) {
 		ret = blk_mq_alloc_sched_res(q, ctx->type, &ctx->res,
-				set->nr_hw_queues);
+				set->nr_hw_queues,
+				blk_mq_default_nr_requests(set));
 		if (ret)
 			return ret;
 	}
@@ -725,6 +726,15 @@ void elv_update_nr_hw_queues(struct request_queue *q,
 		mutex_lock(&q->elevator_lock);
 		/* force to reattach elevator after nr_hw_queue is updated */
 		ret = elevator_switch(q, ctx);
+		if (!ret) {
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
diff --git a/block/elevator.h b/block/elevator.h
index b55b7e7ec977..1b26710d2954 100644
--- a/block/elevator.h
+++ b/block/elevator.h
@@ -54,6 +54,8 @@ struct elv_change_ctx {
 	struct elevator_type *type;
 	/* store elevator resources */
 	struct elevator_resources res;
+	/* async_depth to restore after an nr_hw_queues update */
+	unsigned int async_depth;
 };
 
 struct elevator_mq_ops {

---
base-commit: e46edab31f2e4aed7a7b44218c351b8e986f92f4
change-id: 20261222-preserve-nr-requests-b7c0521a43e7

Best regards,
--  
Muness Castle <muness@gmail.com>
```
