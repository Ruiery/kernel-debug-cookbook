---
title: [PATCH 2/2] null_blk: batch uncached I/O within backing pages
list: linux-block
message_id: 20261209-submit-null-blk-storage-efficiency-v1-2-fca6d77d843f@gmail.com
link: https://lore.kernel.org/linux-block/20261209-submit-null-blk-storage-efficiency-v1-2-fca6d77d843f@gmail.com/
---

# [PATCH 2/2] null_blk: batch uncached I/O within backing pages

来源：[https://lore.kernel.org/linux-block/20261209-submit-null-blk-storage-efficiency-v1-2-fca6d77d843f@gmail.com/](https://lore.kernel.org/linux-block/20261209-submit-null-blk-storage-efficiency-v1-2-fca6d77d843f@gmail.com/)

```
From: Peder Bergan <peder.bergan@gmail.com>

With 512-byte logical blocks, a single 4 KiB backing page can require
eight lookups and copies. For an uncached write, copy each backing
page span once and record the same logical block start bits. Use one
lookup and copy contiguous data or zero runs on uncached sub-page
reads. Restart the walk at each original segment and page boundary
so partially valid pages retain the same read behavior.

Signed-off-by: Peder Bergan <peder.bergan@gmail.com>
---
 drivers/block/null_blk/main.c | 76 ++++++++++++++++++++++++++++++++++++++-----
 1 file changed, 68 insertions(+), 8 deletions(-)

diff --git a/drivers/block/null_blk/main.c b/drivers/block/null_blk/main.c
index ad4475933a0166..178d741b59f7ad 100644
--- a/drivers/block/null_blk/main.c
+++ b/drivers/block/null_blk/main.c
@@ -1150,29 +1150,35 @@ static int null_make_cache_space(struct nullb *nullb, unsigned long n)
 static blk_status_t copy_to_nullb(struct nullb *nullb, void *source,
 				  loff_t pos, size_t n, bool is_fua)
 {
-	size_t temp, count = 0;
+	unsigned int blocksize = nullb->dev->blocksize;
+	bool cached = null_cache_active(nullb);
+	size_t temp, block, count = 0;
 	struct nullb_page *t_page;
 	sector_t sector;
 
 	while (count < n) {
-		temp = min3(nullb->dev->blocksize, n - count,
-			    PAGE_SIZE - offset_in_page(pos));
+		temp = min(n - count, PAGE_SIZE - offset_in_page(pos));
+		if (cached)
+			temp = min_t(size_t, blocksize, temp);
+		else if (unlikely(!blocksize))
+			return BLK_STS_IOERR;
 		sector = pos >> SECTOR_SHIFT;
 
-		if (null_cache_active(nullb) && !is_fua)
+		if (cached && !is_fua)
 			null_make_cache_space(nullb, PAGE_SIZE);
 
-		t_page = null_insert_page(nullb, sector,
-			!null_cache_active(nullb) || is_fua);
+		t_page = null_insert_page(nullb, sector, !cached || is_fua);
 		if (!t_page)
 			return BLK_STS_NOSPC;
 
 		memcpy_to_page(t_page->page, offset_in_page(pos),
 			       source + count, temp);
 
-		__set_bit(sector & SECTOR_MASK, t_page->bitmap);
+		for (block = 0; block < temp; block += blocksize)
+			__set_bit(((pos + block) >> SECTOR_SHIFT) & SECTOR_MASK,
+				  t_page->bitmap);
 
-		if (is_fua)
+		if (cached && is_fua)
 			null_free_sector(nullb, sector, true);
 
 		count += temp;
@@ -1181,6 +1187,54 @@ static blk_status_t copy_to_nullb(struct nullb *nullb, void *source,
 	return BLK_STS_OK;
 }
 
+static void null_copy_read_run(struct nullb_page *page, void *dest,
+			       size_t offset, size_t len, bool present)
+{
+	if (present)
+		memcpy_from_page(dest, page->page, offset, len);
+	else
+		memset(dest, 0, len);
+}
+
+static void copy_from_uncached_nullb(struct nullb *nullb, void *dest,
+				     loff_t pos, size_t n)
+{
+	unsigned int blocksize = nullb->dev->blocksize;
+
+	while (n) {
+		size_t offset = offset_in_page(pos);
+		size_t len = min(n, PAGE_SIZE - offset);
+		size_t start = 0, next;
+		struct nullb_page *page;
+		bool present;
+
+		page = __null_lookup_page(nullb, pos >> SECTOR_SHIFT, true, false);
+		if (!page) {
+			memset(dest, 0, len);
+			goto advance;
+		}
+
+		present = test_bit(offset >> SECTOR_SHIFT, page->bitmap);
+		for (next = blocksize; next < len; next += blocksize) {
+			bool valid = test_bit((offset + next) >> SECTOR_SHIFT,
+					      page->bitmap);
+
+			if (valid == present)
+				continue;
+			null_copy_read_run(page, dest + start, offset + start,
+					   next - start, present);
+			start = next;
+			present = valid;
+		}
+		null_copy_read_run(page, dest + start, offset + start,
+				   len - start, present);
+advance:
+		dest += len;
+		pos += len;
+		n -= len;
+	}
+}
+
 static void copy_from_nullb(struct nullb *nullb, void *dest, loff_t pos,
 			    size_t n)
 {
@@ -1188,6 +1242,12 @@ static void copy_from_nullb(struct nullb *nullb, void *dest, loff_t pos,
 	struct nullb_page *t_page;
 	sector_t sector;
 
+	if (nullb->dev->blocksize && nullb->dev->blocksize < PAGE_SIZE &&
+	    !null_cache_active(nullb)) {
+		copy_from_uncached_nullb(nullb, dest, pos, n);
+		return;
+	}
+
 	while (count < n) {
 		temp = min3(nullb->dev->blocksize, n - count,
 			    PAGE_SIZE - offset_in_page(pos));

-- 
2.56.1
```
