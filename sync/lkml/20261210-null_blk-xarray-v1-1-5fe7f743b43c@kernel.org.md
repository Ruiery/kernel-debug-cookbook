---
title: [PATCH] null_blk: use xarray instead of radix tree for the memory backing
list: linux-block
message_id: 20261210-null_blk-xarray-v1-1-5fe7f743b43c@kernel.org
link: https://lore.kernel.org/linux-block/20261210-null_blk-xarray-v1-1-5fe7f743b43c@kernel.org/
---

# [PATCH] null_blk: use xarray instead of radix tree for the memory backing

来源：[https://lore.kernel.org/linux-block/20261210-null_blk-xarray-v1-1-5fe7f743b43c@kernel.org/](https://lore.kernel.org/linux-block/20261210-null_blk-xarray-v1-1-5fe7f743b43c@kernel.org/)

```
A memory backed null_blk device keeps its pages in two radix trees, one
for the data and one for the write cache. The radix tree API is only
kept for code that has not been converted to the xarray yet. Convert
null_blk to the xarray.

nullb->lock serializes all access to the two arrays. But the xarray does
not allow using another lock in place of its own. The xa_lock must be held
while an array is modified [1]. So storing and erasing a page takes the
xa_lock, nested inside nullb->lock. Looking up a page with xa_load() only
takes the RCU read lock.

There is no xarray equivalent of radix_tree_preload(). Instead, use the
xarray reservation API. Reserve the index of a new page with xa_reserve(),
before taking nullb->lock, so that storing the page with nullb->lock held
does not have to allocate memory. The store only allocates if a page was
erased from the index in the meantime. If that allocation fails, drop
nullb->lock, reserve the index again and retry.

An array that only holds a reserved entry is not empty for xa_empty(), and
as a writer holds a reservation while it waits for nullb->lock, xa_empty()
will return false during this time. Therefore, use xa_find() to check that
no page is left in the cache after a flush.

Use xa_extract() in place of radix_tree_gang_lookup() to collect the
pages to flush, and xa_for_each() followed by xa_destroy() to free the
pages of a device.

[1] Documentation/core-api/xarray.rst, section "Locking"

Signed-off-by: Andreas Hindborg <a.hindborg@kernel.org>
---
 drivers/block/null_blk/main.c     | 120 ++++++++++++++++++++++----------------
 drivers/block/null_blk/null_blk.h |   5 +-
 2 files changed, 73 insertions(+), 52 deletions(-)

diff --git a/drivers/block/null_blk/main.c b/drivers/block/null_blk/main.c
index ec0d7ba4d938..8a6aebc82690 100644
--- a/drivers/block/null_blk/main.c
+++ b/drivers/block/null_blk/main.c
@@ -797,8 +797,8 @@ static struct nullb_device *null_alloc_dev(void)
 	dev->init_hctx_fault_config.attr = null_init_hctx_attr;
 #endif
 
-	INIT_RADIX_TREE(&dev->data, GFP_ATOMIC);
-	INIT_RADIX_TREE(&dev->cache, GFP_ATOMIC);
+	xa_init(&dev->data);
+	xa_init(&dev->cache);
 	if (badblocks_init(&dev->badblocks, 0)) {
 		kfree(dev);
 		return NULL;
@@ -911,18 +911,18 @@ static void null_free_sector(struct nullb *nullb, sector_t sector,
 	unsigned int sector_bit;
 	u64 idx;
 	struct nullb_page *t_page, *ret;
-	struct radix_tree_root *root;
+	struct xarray *pages;
 
-	root = is_cache ? &nullb->dev->cache : &nullb->dev->data;
+	pages = is_cache ? &nullb->dev->cache : &nullb->dev->data;
 	idx = sector >> PAGE_SECTORS_SHIFT;
 	sector_bit = (sector & SECTOR_MASK);
 
-	t_page = radix_tree_lookup(root, idx);
+	t_page = xa_load(pages, idx);
 	if (t_page) {
 		__clear_bit(sector_bit, t_page->bitmap);
 
 		if (null_page_empty(t_page)) {
-			ret = radix_tree_delete_item(root, idx, t_page);
+			ret = xa_erase(pages, idx);
 			WARN_ON(ret != t_page);
 			null_free_page(ret);
 			if (is_cache)
@@ -931,18 +931,36 @@ static void null_free_sector(struct nullb *nullb, sector_t sector,
 	}
 }
 
-static struct nullb_page *null_radix_tree_insert(struct nullb *nullb, u64 idx,
-	struct nullb_page *t_page, bool is_cache)
+/*
+ * Store a page at an index that the caller reserved with xa_reserve(). Returns
+ * the page that is stored at the index afterwards. That is another page if one
+ * was stored while the caller did not hold nullb->lock. Returns NULL if the
+ * page can not be stored without sleeping. The caller keeps the page then.
+ */
+static struct nullb_page *null_store_page(struct nullb *nullb, u64 idx,
+					  struct nullb_page *t_page,
+					  bool is_cache)
 {
-	struct radix_tree_root *root;
+	struct nullb_page *stored_page;
+	struct xarray *pages;
 
-	root = is_cache ? &nullb->dev->cache : &nullb->dev->data;
+	pages = is_cache ? &nullb->dev->cache : &nullb->dev->data;
 
-	if (radix_tree_insert(root, idx, t_page)) {
+	stored_page = xa_load(pages, idx);
+	if (stored_page) {
 		null_free_page(t_page);
-		t_page = radix_tree_lookup(root, idx);
-		WARN_ON(!t_page || t_page->page->private != idx);
-	} else if (is_cache)
+		WARN_ON(stored_page->page->private != idx);
+		return stored_page;
+	}
+
+	/*
+	 * This only allocates memory if a page was erased from the index after
+	 * the index was reserved. Do not sleep for it, the caller retries.
+	 */
+	if (xa_err(xa_store(pages, idx, t_page, GFP_NOWAIT)))
+		return NULL;
+
+	if (is_cache)
 		nullb->dev->curr_cache += PAGE_SIZE;
 
 	return t_page;
@@ -950,28 +968,15 @@ static struct nullb_page *null_radix_tree_insert(struct nullb *nullb, u64 idx,
 
 static void null_free_device_storage(struct nullb_device *dev, bool is_cache)
 {
-	unsigned long pos = 0;
-	int nr_pages;
-	struct nullb_page *ret, *t_pages[FREE_BATCH];
-	struct radix_tree_root *root;
-
-	root = is_cache ? &dev->cache : &dev->data;
-
-	do {
-		int i;
-
-		nr_pages = radix_tree_gang_lookup(root,
-				(void **)t_pages, pos, FREE_BATCH);
+	unsigned long idx;
+	struct nullb_page *t_page;
+	struct xarray *pages;
 
-		for (i = 0; i < nr_pages; i++) {
-			pos = t_pages[i]->page->private;
-			ret = radix_tree_delete_item(root, pos, t_pages[i]);
-			WARN_ON(ret != t_pages[i]);
-			null_free_page(ret);
-		}
+	pages = is_cache ? &dev->cache : &dev->data;
 
-		pos++;
-	} while (nr_pages == FREE_BATCH);
+	xa_for_each(pages, idx, t_page)
+		null_free_page(t_page);
+	xa_destroy(pages);
 
 	if (is_cache)
 		dev->curr_cache = 0;
@@ -983,13 +988,13 @@ static struct nullb_page *__null_lookup_page(struct nullb *nullb,
 	unsigned int sector_bit;
 	u64 idx;
 	struct nullb_page *t_page;
-	struct radix_tree_root *root;
+	struct xarray *pages;
 
 	idx = sector >> PAGE_SECTORS_SHIFT;
 	sector_bit = (sector & SECTOR_MASK);
 
-	root = is_cache ? &nullb->dev->cache : &nullb->dev->data;
-	t_page = radix_tree_lookup(root, idx);
+	pages = is_cache ? &nullb->dev->cache : &nullb->dev->data;
+	t_page = xa_load(pages, idx);
 	WARN_ON(t_page && t_page->page->private != idx);
 
 	if (t_page && (for_write || test_bit(sector_bit, t_page->bitmap)))
@@ -1015,8 +1020,9 @@ static struct nullb_page *null_insert_page(struct nullb *nullb,
 	__releases(&nullb->lock)
 	__acquires(&nullb->lock)
 {
-	u64 idx;
-	struct nullb_page *t_page;
+	u64 idx = sector >> PAGE_SECTORS_SHIFT;
+	struct nullb_page *t_page, *stored_page;
+	struct xarray *pages;
 
 	t_page = null_lookup_page(nullb, sector, true, ignore_cache);
 	if (t_page)
@@ -1028,16 +1034,25 @@ static struct nullb_page *null_insert_page(struct nullb *nullb,
 	if (!t_page)
 		goto out_lock;
 
-	if (radix_tree_preload(GFP_NOIO))
+	pages = ignore_cache ? &nullb->dev->data : &nullb->dev->cache;
+retry:
+	/*
+	 * Reserve the index while sleeping is allowed, so that storing the
+	 * page with nullb->lock held does not have to allocate memory.
+	 */
+	if (xa_reserve(pages, idx, GFP_NOIO))
 		goto out_freepage;
 
 	spin_lock_irq(&nullb->lock);
-	idx = sector >> PAGE_SECTORS_SHIFT;
 	t_page->page->private = idx;
-	t_page = null_radix_tree_insert(nullb, idx, t_page, !ignore_cache);
-	radix_tree_preload_end();
+	stored_page = null_store_page(nullb, idx, t_page, !ignore_cache);
+	if (!stored_page) {
+		/* The reservation is gone. Reserve the index again. */
+		spin_unlock_irq(&nullb->lock);
+		goto retry;
+	}
 
-	return t_page;
+	return stored_page;
 out_freepage:
 	null_free_page(t_page);
 out_lock:
@@ -1061,8 +1076,7 @@ static int null_flush_cache_page(struct nullb *nullb, struct nullb_page *c_page)
 	if (test_bit(NULLB_PAGE_FREE, c_page->bitmap)) {
 		null_free_page(c_page);
 		if (t_page && null_page_empty(t_page)) {
-			ret = radix_tree_delete_item(&nullb->dev->data,
-				idx, t_page);
+			ret = xa_erase(&nullb->dev->data, idx);
 			null_free_page(t_page);
 		}
 		return 0;
@@ -1087,7 +1101,7 @@ static int null_flush_cache_page(struct nullb *nullb, struct nullb_page *c_page)
 	kunmap_local(dst);
 	kunmap_local(src);
 
-	ret = radix_tree_delete_item(&nullb->dev->cache, idx, c_page);
+	ret = xa_erase(&nullb->dev->cache, idx);

```
