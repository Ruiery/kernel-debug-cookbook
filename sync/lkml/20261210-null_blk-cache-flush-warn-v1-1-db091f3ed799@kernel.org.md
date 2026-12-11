---
title: [PATCH] null_blk: do not warn when flushing the cache fails
list: linux-block
message_id: 20261210-null_blk-cache-flush-warn-v1-1-db091f3ed799@kernel.org
link: https://lore.kernel.org/linux-block/20261210-null_blk-cache-flush-warn-v1-1-db091f3ed799@kernel.org/
---

# [PATCH] null_blk: do not warn when flushing the cache fails

来源：[https://lore.kernel.org/linux-block/20261210-null_blk-cache-flush-warn-v1-1-db091f3ed799@kernel.org/](https://lore.kernel.org/linux-block/20261210-null_blk-cache-flush-warn-v1-1-db091f3ed799@kernel.org/)

```
null_handle_flush() flushes the write cache until it is empty, and then
warns if the cache still holds pages. It also stops flushing when
null_make_cache_space() fails because a page in the data store cannot
be allocated. The cache is not empty in that case, so the warning
triggers.

A failed memory allocation is not a kernel bug, and the flush request
already fails with an error. The warning only adds a splat to the log,
and it makes a system with panic_on_warn set panic.

Only warn about a cache that is not empty when flushing succeeded.

Fixes: deb78b419dfd ("nullb: emulate cache")
Signed-off-by: Andreas Hindborg <a.hindborg@kernel.org>
---
 drivers/block/null_blk/main.c | 3 ++-
 1 file changed, 2 insertions(+), 1 deletion(-)

diff --git a/drivers/block/null_blk/main.c b/drivers/block/null_blk/main.c
index ec0d7ba4d938..c6827a746826 100644
--- a/drivers/block/null_blk/main.c
+++ b/drivers/block/null_blk/main.c
@@ -1242,7 +1242,8 @@ static blk_status_t null_handle_flush(struct nullb *nullb)
 			break;
 	}
 
-	WARN_ON(!radix_tree_empty(&nullb->dev->cache));
+	/* The cache is empty only if flushing did not fail. */
+	WARN_ON(!err && !radix_tree_empty(&nullb->dev->cache));
 	spin_unlock_irq(&nullb->lock);
 	return errno_to_blk_status(err);
 }

---
base-commit: 292ac9b693fa0ccb541abb54c60a8507507ce364
change-id: 20261209-null_blk-cache-flush-warn-dbd9044bf4fd

Best regards,
--  
Andreas Hindborg <a.hindborg@kernel.org>
```
