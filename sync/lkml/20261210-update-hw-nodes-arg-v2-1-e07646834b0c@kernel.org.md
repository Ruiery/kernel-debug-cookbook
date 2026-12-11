---
title: [PATCH v2] block: change arg type of blk_mq_update_nr_hw_queues() to unsigned
list: linux-block
message_id: 20261210-update-hw-nodes-arg-v2-1-e07646834b0c@kernel.org
link: https://lore.kernel.org/linux-block/20261210-update-hw-nodes-arg-v2-1-e07646834b0c@kernel.org/
---

# [PATCH v2] block: change arg type of blk_mq_update_nr_hw_queues() to unsigned

来源：[https://lore.kernel.org/linux-block/20261210-update-hw-nodes-arg-v2-1-e07646834b0c@kernel.org/](https://lore.kernel.org/linux-block/20261210-update-hw-nodes-arg-v2-1-e07646834b0c@kernel.org/)

```
The parameter nr_hw_queues of blk_mq_update_nr_hw_queues() is a signed
integer, while the field nr_hw_queues of struct blk_mq_tag_set that it
updates is unsigned. A negative number of hardware queues has no
meaning.

Change the type of the parameter to unsigned int to match the field.
Cascade the change to the static functions
__blk_mq_update_nr_hw_queues() and blk_mq_prealloc_tag_set_tags().

This is a cleanup. It does not change behavior for any practical use
case. The result is the same for all values up to INT_MAX, and a
hardware queue count above that is not realistic.

This change is motivated by upcoming changes additions to the Rust block
layer API. Rust has no implicit conversion between integer types, so a Rust
wrapper for this function that handles the queue count as u32, the type of
the field, needs a cast or a range check when the parameter is signed. With
an unsigned parameter, the value is passed as is.

Signed-off-by: Andreas Hindborg <a.hindborg@kernel.org>
---
Changes in v2:
- Retitle the patch, it is a cleanup and not a fix (Jens).
- Reword the commit message and drop the claim that the signed type is
  wrong (Bart, Jens).
- State that behavior does not change for practical use cases (Bart).
- Describe the Rust motivation in the commit message (Jens).
- Use unsigned int and %u in the fallback path of
  __blk_mq_update_nr_hw_queues() as well.
- Rebase on v7.4-rc2.
- Link to v1: https://msgid.link/20260608-update-hw-nodes-arg-v1-1-19aba440b32e@kernel.org
---
 block/blk-mq.c         | 17 +++++++++--------
 include/linux/blk-mq.h |  2 +-
 2 files changed, 10 insertions(+), 9 deletions(-)

diff --git a/block/blk-mq.c b/block/blk-mq.c
index 5ae22d556540..65835caa2922 100644
--- a/block/blk-mq.c
+++ b/block/blk-mq.c
@@ -4857,10 +4857,10 @@ static void blk_mq_update_queue_map(struct blk_mq_tag_set *set)
 
 static struct blk_mq_tags **blk_mq_prealloc_tag_set_tags(
 				struct blk_mq_tag_set *set,
-				int new_nr_hw_queues)
+				unsigned int new_nr_hw_queues)
 {
 	struct blk_mq_tags **new_tags;
-	int i;
+	unsigned int i;
 
 	if (set->nr_hw_queues >= new_nr_hw_queues)
 		return NULL;
@@ -5171,12 +5171,12 @@ static int blk_mq_elv_switch_none(struct request_queue *q,
 }
 
 static void __blk_mq_update_nr_hw_queues(struct blk_mq_tag_set *set,
-							int nr_hw_queues)
+					 unsigned int nr_hw_queues)
 {
 	struct request_queue *q;
-	int prev_nr_hw_queues = set->nr_hw_queues;
+	unsigned int prev_nr_hw_queues = set->nr_hw_queues;
 	unsigned int memflags;
-	int i;
+	unsigned int i;
 	struct xarray elv_tbl;
 	struct blk_mq_tags **new_tags;
 	bool queues_frozen = false;
@@ -5232,9 +5232,9 @@ static void __blk_mq_update_nr_hw_queues(struct blk_mq_tag_set *set,
 		__blk_mq_realloc_hw_ctxs(set, q);
 
 		if (q->nr_hw_queues != set->nr_hw_queues) {
-			int i = prev_nr_hw_queues;
+			unsigned int i = prev_nr_hw_queues;
 
-			pr_warn("Increasing nr_hw_queues to %d fails, fallback to %d\n",
+			pr_warn("Increasing nr_hw_queues to %u fails, fallback to %u\n",
 					nr_hw_queues, prev_nr_hw_queues);
 			for (; i < set->nr_hw_queues; i++)
 				__blk_mq_free_map_and_rqs(set, i);
@@ -5274,7 +5274,8 @@ static void __blk_mq_update_nr_hw_queues(struct blk_mq_tag_set *set,
 		__blk_mq_free_map_and_rqs(set, i);
 }
 
-void blk_mq_update_nr_hw_queues(struct blk_mq_tag_set *set, int nr_hw_queues)
+void blk_mq_update_nr_hw_queues(struct blk_mq_tag_set *set,
+				unsigned int nr_hw_queues)
 {
 	down_write(&set->update_nr_hwq_lock);
 	mutex_lock(&set->tag_list_lock);
diff --git a/include/linux/blk-mq.h b/include/linux/blk-mq.h
index 1a2f8d48adc4..57b113e9da43 100644
--- a/include/linux/blk-mq.h
+++ b/include/linux/blk-mq.h
@@ -977,7 +977,7 @@ unsigned int blk_mq_num_online_queues(unsigned int max_queues);
 void blk_mq_map_queues(struct blk_mq_queue_map *qmap);
 void blk_mq_map_hw_queues(struct blk_mq_queue_map *qmap,
 			  struct device *dev, unsigned int offset);
-void blk_mq_update_nr_hw_queues(struct blk_mq_tag_set *set, int nr_hw_queues);
+void blk_mq_update_nr_hw_queues(struct blk_mq_tag_set *set, unsigned int nr_hw_queues);
 
 void blk_mq_quiesce_queue_nowait(struct request_queue *q);
 

---
base-commit: 7475ea8b58616b33c04afb976cf0fbaad9dd63fb
change-id: 20260608-update-hw-nodes-arg-940ecec0380a

Best regards,
--  
Andreas Hindborg <a.hindborg@kernel.org>
```
