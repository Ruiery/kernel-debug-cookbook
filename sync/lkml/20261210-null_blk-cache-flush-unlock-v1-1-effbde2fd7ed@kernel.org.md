---
title: [PATCH] null_blk: unlock cache pages when flushing a batch fails
list: linux-block
message_id: 20261210-null_blk-cache-flush-unlock-v1-1-effbde2fd7ed@kernel.org
link: https://lore.kernel.org/linux-block/20261210-null_blk-cache-flush-unlock-v1-1-effbde2fd7ed@kernel.org/
---

# [PATCH] null_blk: unlock cache pages when flushing a batch fails

来源：[https://lore.kernel.org/linux-block/20261210-null_blk-cache-flush-unlock-v1-1-effbde2fd7ed@kernel.org/](https://lore.kernel.org/linux-block/20261210-null_blk-cache-flush-unlock-v1-1-effbde2fd7ed@kernel.org/)

```
null_make_cache_space() locks a batch of cache pages with
NULLB_PAGE_LOCK and then flushes them one by one with
null_flush_cache_page(), which unlocks the page it is passed. If
null_flush_cache_page() fails because the page in the data store cannot
be allocated, null_make_cache_space() returns without unlocking the
remaining pages of the batch.

Nothing unlocks these pages later. null_make_cache_space() skips locked
pages, as it expects another thread to be flushing them, so the pages
stay in the cache. The next flush request then loops forever in
null_make_cache_space(), waiting for the cache to become empty. If the
device is removed instead, the pages are leaked, as null_free_page()
does not free a locked page.

Unlock the remaining pages of the batch when flushing a page fails. Free
the pages that were removed from the cache while they were locked, like
null_flush_cache_page() does.

Fixes: deb78b419dfd ("nullb: emulate cache")
Signed-off-by: Andreas Hindborg <a.hindborg@kernel.org>
---
 drivers/block/null_blk/main.c | 22 +++++++++++++++++++++-
 1 file changed, 21 insertions(+), 1 deletion(-)

diff --git a/drivers/block/null_blk/main.c b/drivers/block/null_blk/main.c
index ec0d7ba4d938..f1993c288c1c 100644
--- a/drivers/block/null_blk/main.c
+++ b/drivers/block/null_blk/main.c
@@ -1094,6 +1094,23 @@ static int null_flush_cache_page(struct nullb *nullb, struct nullb_page *c_page)
 	return 0;
 }
 
+/*
+ * Unlock cache pages that null_make_cache_space() locked but did not flush.
+ * Free the pages that were removed from the cache while they were locked.
+ */
+static void null_unlock_cache_pages(struct nullb_page **c_pages, int nr_pages)
+{
+	int i;
+
+	for (i = 0; i < nr_pages; i++) {
+		if (!c_pages[i])
+			continue;
+		__clear_bit(NULLB_PAGE_LOCK, c_pages[i]->bitmap);
+		if (test_bit(NULLB_PAGE_FREE, c_pages[i]->bitmap))
+			null_free_page(c_pages[i]);
+	}
+}
+
 static int null_make_cache_space(struct nullb *nullb, unsigned long n)
 {
 	int i, err, nr_pages;
@@ -1128,8 +1145,11 @@ static int null_make_cache_space(struct nullb *nullb, unsigned long n)
 		if (c_pages[i] == NULL)
 			continue;
 		err = null_flush_cache_page(nullb, c_pages[i]);
-		if (err)
+		if (err) {
+			null_unlock_cache_pages(&c_pages[i + 1],
+						nr_pages - i - 1);
 			return err;
+		}
 		one_round++;
 	}
 	flushed += one_round << PAGE_SHIFT;

---
base-commit: 292ac9b693fa0ccb541abb54c60a8507507ce364
change-id: 20261209-null_blk-cache-flush-unlock-d7e29237aa6b

Best regards,
--  
Andreas Hindborg <a.hindborg@kernel.org>
```
