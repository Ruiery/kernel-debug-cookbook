---
title: [PATCH] null_blk: allocate backing memory with kmalloc()
list: linux-block
message_id: 20261210-null_blk-kmalloc-v1-1-36f7927f6522@kernel.org
link: https://lore.kernel.org/linux-block/20261210-null_blk-kmalloc-v1-1-36f7927f6522@kernel.org/
---

# [PATCH] null_blk: allocate backing memory with kmalloc()

来源：[https://lore.kernel.org/linux-block/20261210-null_blk-kmalloc-v1-1-36f7927f6522@kernel.org/](https://lore.kernel.org/linux-block/20261210-null_blk-kmalloc-v1-1-36f7927f6522@kernel.org/)

```
A memory backed null_blk device stores its data in pages that it
allocates directly from the page allocator with alloc_pages(). It also
stores the index of each page in the private field of struct page.

Drivers should not work on raw pages [1]. struct page is going to lose
its reference count and other fields, and code that needs metadata for
a page frame will have to use a proper memory descriptor.

null_blk does not need a page. It needs a PAGE_SIZE buffer to copy data
to and from. Allocate the buffer with kmalloc() and store the index in
struct nullb_page.

The buffer is always mapped, so access it directly with memcpy() instead
of using kmap_local_page(), memcpy_to_page() and memcpy_from_page().
memcpy_to_page() also flushed the data cache for the page. That is not
needed, as the buffer is never mapped to user space.

The memory still comes from low memory, as alloc_pages() was called
without __GFP_HIGHMEM. It is still not zeroed either. The bitmap in
struct nullb_page tracks which sectors hold data, and sectors without
data are read as zeroes.

Link: https://lore.kernel.org/r/410e230b-a0b7-4439-9a47-95e556e9d2d7@kernel.org [1]
Signed-off-by: Andreas Hindborg <a.hindborg@kernel.org>
---
 drivers/block/null_blk/main.c | 43 +++++++++++++++++++------------------------
 1 file changed, 19 insertions(+), 24 deletions(-)

diff --git a/drivers/block/null_blk/main.c b/drivers/block/null_blk/main.c
index ec0d7ba4d938..e63d755376fb 100644
--- a/drivers/block/null_blk/main.c
+++ b/drivers/block/null_blk/main.c
@@ -49,7 +49,8 @@ enum nullb_device_flags {
 /*
  * nullb_page is a page in memory for nullb devices.
  *
- * @page:	The page holding the data.
+ * @data:	The PAGE_SIZE buffer holding the data.
+ * @index:	The index of the page in the radix tree holding it.
  * @bitmap:	The bitmap represents which sector in the page has data.
  *		Each bit represents one block size. For example, sector 8
  *		will use the 7th bit
@@ -59,7 +60,8 @@ enum nullb_device_flags {
  * null_make_cache_space
  */
 struct nullb_page {
-	struct page *page;
+	void *data;
+	pgoff_t index;
 	DECLARE_BITMAP(bitmap, MAP_SZ);
 };
 #define NULLB_PAGE_LOCK (MAP_SZ - 1)
@@ -879,8 +881,8 @@ static struct nullb_page *null_alloc_page(void)
 	if (!t_page)
 		return NULL;
 
-	t_page->page = alloc_pages(GFP_NOIO, 0);
-	if (!t_page->page) {
+	t_page->data = kmalloc(PAGE_SIZE, GFP_NOIO);
+	if (!t_page->data) {
 		kfree(t_page);
 		return NULL;
 	}
@@ -894,7 +896,7 @@ static void null_free_page(struct nullb_page *t_page)
 	__set_bit(NULLB_PAGE_FREE, t_page->bitmap);
 	if (test_bit(NULLB_PAGE_LOCK, t_page->bitmap))
 		return;
-	__free_page(t_page->page);
+	kfree(t_page->data);
 	kfree(t_page);
 }
 
@@ -941,7 +943,7 @@ static struct nullb_page *null_radix_tree_insert(struct nullb *nullb, u64 idx,
 	if (radix_tree_insert(root, idx, t_page)) {
 		null_free_page(t_page);
 		t_page = radix_tree_lookup(root, idx);
-		WARN_ON(!t_page || t_page->page->private != idx);
+		WARN_ON(!t_page || t_page->index != idx);
 	} else if (is_cache)
 		nullb->dev->curr_cache += PAGE_SIZE;
 
@@ -964,7 +966,7 @@ static void null_free_device_storage(struct nullb_device *dev, bool is_cache)
 				(void **)t_pages, pos, FREE_BATCH);
 
 		for (i = 0; i < nr_pages; i++) {
-			pos = t_pages[i]->page->private;
+			pos = t_pages[i]->index;
 			ret = radix_tree_delete_item(root, pos, t_pages[i]);
 			WARN_ON(ret != t_pages[i]);
 			null_free_page(ret);
@@ -990,7 +992,7 @@ static struct nullb_page *__null_lookup_page(struct nullb *nullb,
 
 	root = is_cache ? &nullb->dev->cache : &nullb->dev->data;
 	t_page = radix_tree_lookup(root, idx);
-	WARN_ON(t_page && t_page->page->private != idx);
+	WARN_ON(t_page && t_page->index != idx);
 
 	if (t_page && (for_write || test_bit(sector_bit, t_page->bitmap)))
 		return t_page;
@@ -1033,7 +1035,7 @@ static struct nullb_page *null_insert_page(struct nullb *nullb,
 
 	spin_lock_irq(&nullb->lock);
 	idx = sector >> PAGE_SECTORS_SHIFT;
-	t_page->page->private = idx;
+	t_page->index = idx;
 	t_page = null_radix_tree_insert(nullb, idx, t_page, !ignore_cache);
 	radix_tree_preload_end();
 
@@ -1051,9 +1053,8 @@ static int null_flush_cache_page(struct nullb *nullb, struct nullb_page *c_page)
 	unsigned int offset;
 	u64 idx;
 	struct nullb_page *t_page, *ret;
-	void *dst, *src;
 
-	idx = c_page->page->private;
+	idx = c_page->index;
 
 	t_page = null_insert_page(nullb, idx << PAGE_SECTORS_SHIFT, true);
 
@@ -1071,22 +1072,16 @@ static int null_flush_cache_page(struct nullb *nullb, struct nullb_page *c_page)
 	if (!t_page)
 		return -ENOMEM;
 
-	src = kmap_local_page(c_page->page);
-	dst = kmap_local_page(t_page->page);
-
 	for (i = 0; i < PAGE_SECTORS;
 			i += (nullb->dev->blocksize >> SECTOR_SHIFT)) {
 		if (test_bit(i, c_page->bitmap)) {
 			offset = (i << SECTOR_SHIFT);
-			memcpy(dst + offset, src + offset,
-				nullb->dev->blocksize);
+			memcpy(t_page->data + offset, c_page->data + offset,
+			       nullb->dev->blocksize);
 			__set_bit(i, t_page->bitmap);
 		}
 	}
 
-	kunmap_local(dst);
-	kunmap_local(src);
-
 	ret = radix_tree_delete_item(&nullb->dev->cache, idx, c_page);
 	null_free_page(ret);
 	nullb->dev->curr_cache -= PAGE_SIZE;
@@ -1112,7 +1107,7 @@ static int null_make_cache_space(struct nullb *nullb, unsigned long n)
 	 * avoid race, we don't allow page free
 	 */
 	for (i = 0; i < nr_pages; i++) {
-		nullb->cache_flush_pos = c_pages[i]->page->private;
+		nullb->cache_flush_pos = c_pages[i]->index;
 		/*
 		 * We found the page which is being flushed to disk by other
 		 * threads
@@ -1167,8 +1162,8 @@ static blk_status_t copy_to_nullb(struct nullb *nullb, void *source,
 		if (!t_page)
 			return BLK_STS_NOSPC;
 
-		memcpy_to_page(t_page->page, offset_in_page(pos),
-			       source + count, temp);
+		memcpy(t_page->data + offset_in_page(pos), source + count,
+		       temp);
 
 		__set_bit(sector & SECTOR_MASK, t_page->bitmap);
 
@@ -1196,8 +1191,8 @@ static void copy_from_nullb(struct nullb *nullb, void *dest, loff_t pos,
 		t_page = null_lookup_page(nullb, sector, false,
 			!null_cache_active(nullb));
 		if (t_page)
-			memcpy_from_page(dest + count, t_page->page,
-					 offset_in_page(pos), temp);
+			memcpy(dest + count,
+			       t_page->data + offset_in_page(pos), temp);
 		else
 			memset(dest + count, 0, temp);
 

---
base-commit: 292ac9b693fa0ccb541abb54c60a8507507ce364
change-id: 20261209-null_blk-kmalloc-4ad235a174a2

Best regards,
--  
Andreas Hindborg <a.hindborg@kernel.org>
```
