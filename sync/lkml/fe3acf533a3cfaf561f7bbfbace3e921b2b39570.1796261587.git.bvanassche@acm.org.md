---
title: [PATCH 28/52] blk-mq-sched: Add lock context annotations
list: linux-block
message_id: fe3acf533a3cfaf561f7bbfbace3e921b2b39570.1796261587.git.bvanassche@acm.org
link: https://lore.kernel.org/linux-block/fe3acf533a3cfaf561f7bbfbace3e921b2b39570.1796261587.git.bvanassche@acm.org/
---

# [PATCH 28/52] blk-mq-sched: Add lock context annotations

来源：[https://lore.kernel.org/linux-block/fe3acf533a3cfaf561f7bbfbace3e921b2b39570.1796261587.git.bvanassche@acm.org/](https://lore.kernel.org/linux-block/fe3acf533a3cfaf561f7bbfbace3e921b2b39570.1796261587.git.bvanassche@acm.org/)

```
Annotate the scheduler resource allocation functions that are called
with set->update_nr_hwq_lock held and the scheduler initialization and
teardown functions that are called with q->elevator_lock held with
__must_hold():
- blk_mq_alloc_sched_ctx_batch()
- blk_mq_alloc_sched_res_batch()
- blk_mq_init_sched()
- blk_mq_exit_sched()

Annotate both the declarations in blk-mq-sched.h and the definitions
such that Clang's context analysis verifies all callers, including the
callers in block/elevator.c and block/blk-mq.c. Do not annotate
blk_mq_free_sched_res_batch() since it has no callers.

Signed-off-by: Bart Van Assche <bvanassche@acm.org>
---
 block/blk-mq-sched.c |  4 ++++
 block/blk-mq-sched.h | 12 ++++++++----
 2 files changed, 12 insertions(+), 4 deletions(-)

diff --git a/block/blk-mq-sched.c b/block/blk-mq-sched.c
index 39676db0d54f..4c868f4a839a 100644
--- a/block/blk-mq-sched.c
+++ b/block/blk-mq-sched.c
@@ -486,6 +486,7 @@ void blk_mq_free_sched_ctx_batch(struct xarray *elv_t=
bl)
=20
 int blk_mq_alloc_sched_ctx_batch(struct xarray *elv_tbl,
 		struct blk_mq_tag_set *set)
+	__must_hold(&set->update_nr_hwq_lock)
 {
 	struct request_queue *q;
 	struct elv_change_ctx *ctx;
@@ -572,6 +573,7 @@ int blk_mq_alloc_sched_res(struct request_queue *q,
=20
 int blk_mq_alloc_sched_res_batch(struct xarray *elv_tbl,
 		struct blk_mq_tag_set *set, unsigned int nr_hw_queues)
+	__must_hold(&set->update_nr_hwq_lock)
 {
 	struct elv_change_ctx *ctx;
 	struct request_queue *q;
@@ -617,6 +619,7 @@ int blk_mq_alloc_sched_res_batch(struct xarray *elv_t=
bl,
 /* caller must have a reference to @e, will grab another one if successf=
ul */
 int blk_mq_init_sched(struct request_queue *q, struct elevator_type *e,
 		struct elevator_resources *res)
+	__must_hold(&q->elevator_lock)
 {
 	unsigned int flags =3D q->tag_set->flags;
 	struct elevator_tags *et =3D res->et;
@@ -689,6 +692,7 @@ void blk_mq_sched_free_rqs(struct request_queue *q)
 }
=20
 void blk_mq_exit_sched(struct request_queue *q, struct elevator_queue *e=
)
+	__must_hold(&q->elevator_lock)
 {
 	struct blk_mq_hw_ctx *hctx;
 	unsigned long i;
diff --git a/block/blk-mq-sched.h b/block/blk-mq-sched.h
index 5678e15bd33c..14fe11206e9e 100644
--- a/block/blk-mq-sched.h
+++ b/block/blk-mq-sched.h
@@ -19,8 +19,10 @@ void __blk_mq_sched_restart(struct blk_mq_hw_ctx *hctx=
);
 void blk_mq_sched_dispatch_requests(struct blk_mq_hw_ctx *hctx);
=20
 int blk_mq_init_sched(struct request_queue *q, struct elevator_type *e,
-		struct elevator_resources *res);
-void blk_mq_exit_sched(struct request_queue *q, struct elevator_queue *e=
);
+		struct elevator_resources *res)
+	__must_hold(&q->elevator_lock);
+void blk_mq_exit_sched(struct request_queue *q, struct elevator_queue *e=
)
+	__must_hold(&q->elevator_lock);
 void blk_mq_sched_free_rqs(struct request_queue *q);
=20
 struct elevator_tags *blk_mq_alloc_sched_tags(struct blk_mq_tag_set *set=
,
@@ -30,9 +32,11 @@ int blk_mq_alloc_sched_res(struct request_queue *q,
 		struct elevator_resources *res,
 		unsigned int nr_hw_queues);
 int blk_mq_alloc_sched_res_batch(struct xarray *elv_tbl,
-		struct blk_mq_tag_set *set, unsigned int nr_hw_queues);
+		struct blk_mq_tag_set *set, unsigned int nr_hw_queues)
+	__must_hold(&set->update_nr_hwq_lock);
 int blk_mq_alloc_sched_ctx_batch(struct xarray *elv_tbl,
-		struct blk_mq_tag_set *set);
+		struct blk_mq_tag_set *set)
+	__must_hold(&set->update_nr_hwq_lock);
 void blk_mq_free_sched_ctx_batch(struct xarray *elv_tbl);
 void blk_mq_free_sched_tags(struct elevator_tags *et,
 		struct blk_mq_tag_set *set);
```
