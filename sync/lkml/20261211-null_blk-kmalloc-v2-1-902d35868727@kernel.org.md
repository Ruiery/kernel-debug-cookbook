---
title: [PATCH v2] null_blk: allocate backing memory with kmalloc()
list: linux-block
message_id: 20261211-null_blk-kmalloc-v2-1-902d35868727@kernel.org
link: https://lore.kernel.org/linux-block/20261211-null_blk-kmalloc-v2-1-902d35868727@kernel.org/
---

# [PATCH v2] null_blk: allocate backing memory with kmalloc()

来源：[https://lore.kernel.org/linux-block/20261211-null_blk-kmalloc-v2-1-902d35868727@kernel.org/](https://lore.kernel.org/linux-block/20261211-null_blk-kmalloc-v2-1-902d35868727@kernel.org/)

```
A memory backed null_blk device stores its data in pages that it
allocates directly from the page allocator with alloc_pages().

Drivers should not work on raw pages [1]. struct page is going to lose
its reference count and other fields, and code that needs metadata for
a page frame will have to use a proper memory descriptor.

null_blk does not need a page. It needs a PAGE_SIZE buffer to copy data
to and from. Allocate the buffer with kmalloc().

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
Changes in v2:
- Rebase on axboe/for-7.5/block.
- Drop the page index from `struct nullb_page`, since `page->private` is no longer used.
- Link to v1: https://msgid.link/20261210-null_blk-kmalloc-v1-1-36f7927f6522@kernel.org
---
 drivers/block/null_blk/main.c | 29 +++++++++++------------------
 1 file changed, 11 insertions(+), 18 deletions(-)

diff --git a/drivers/block/null_blk/main.c b/drivers/block/null_blk/main.c
index d3eef8d3bc46..d07560e418b6 100644
--- a/drivers/block/null_blk/main.c
+++ b/drivers/block/null_blk/main.c
@@ -49,7 +49,7 @@ enum nullb_device_flags {
 /*
  * nullb_page is a page in memory for nullb devices.
  *
- * @page:	The page holding the data.
+ * @data:	The PAGE_SIZE buffer holding the data.
  * @bitmap:	The bitmap represents which sector in the page has data.
  *		Each bit represents one block size. For example, sector 8
  *		will use the 7th bit
@@ -59,7 +59,7 @@ enum nullb_device_flags {
  * null_make_cache_space
  */
 struct nullb_page {
-	struct page *page;
+	void *data;
 	DECLARE_BITMAP(bitmap, MAP_SZ);
 };
 #define NULLB_PAGE_LOCK (MAP_SZ - 1)
@@ -879,8 +879,8 @@ static struct nullb_page *null_alloc_page(void)
 	if (!t_page)
 		return NULL;
 
-	t_page->page = alloc_pages(GFP_NOIO, 0);
-	if (!t_page->page) {
+	t_page->data = kmalloc(PAGE_SIZE, GFP_NOIO);
+	if (!t_page->data) {
 		kfree(t_page);
 		return NULL;
 	}
@@ -894,7 +894,7 @@ static void null_free_page(struct nullb_page *t_page)
 	__set_bit(NULLB_PAGE_FREE, t_page->bitmap);
 	if (test_bit(NULLB_PAGE_LOCK, t_page->bitmap))
 		return;
-	__free_page(t_page->page);
+	kfree(t_page->data);
 	kfree(t_page);
 }
 
@@ -1028,7 +1028,6 @@ static int null_flush_cache_page(struct nullb *nullb, struct nullb_page *c_page,
 	int i;
 	unsigned int offset;
 	struct nullb_page *t_page;
-	void *dst, *src;
 
 	t_page = null_insert_page(nullb, (sector_t)idx << PAGE_SECTORS_SHIFT,
 				  true);
@@ -1046,22 +1045,16 @@ static int null_flush_cache_page(struct nullb *nullb, struct nullb_page *c_page,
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
 	xa_erase(&nullb->dev->cache, idx);
 	null_free_page(c_page);
 	nullb->dev->curr_cache -= PAGE_SIZE;
@@ -1154,8 +1147,8 @@ static blk_status_t copy_to_nullb(struct nullb *nullb, void *source,
 		if (!t_page)
 			return BLK_STS_NOSPC;
 
-		memcpy_to_page(t_page->page, offset_in_page(pos),
-			       source + count, temp);
+		memcpy(t_page->data + offset_in_page(pos), source + count,
+		       temp);
 
 		__set_bit(sector & SECTOR_MASK, t_page->bitmap);
 
@@ -1183,8 +1176,8 @@ static void copy_from_nullb(struct nullb *nullb, void *dest, loff_t pos,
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
base-commit: fe225321b902907bc112577b33b0defd255844f2
change-id: 20261209-null_blk-kmalloc-4ad235a174a2

Best regards,
--  
Andreas Hindborg <a.hindborg@kernel.org>
```
