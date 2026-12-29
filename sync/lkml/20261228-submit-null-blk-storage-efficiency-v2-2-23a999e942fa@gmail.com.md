---
title: [PATCH v2 2/2] null_blk: batch uncached I/O to full backing pages
list: linux-block
message_id: 20261228-submit-null-blk-storage-efficiency-v2-2-23a999e942fa@gmail.com
link: https://lore.kernel.org/linux-block/20261228-submit-null-blk-storage-efficiency-v2-2-23a999e942fa@gmail.com/
---

# [PATCH v2 2/2] null_blk: batch uncached I/O to full backing pages

来源：[https://lore.kernel.org/linux-block/20261228-submit-null-blk-storage-efficiency-v2-2-23a999e942fa@gmail.com/](https://lore.kernel.org/linux-block/20261228-submit-null-blk-storage-efficiency-v2-2-23a999e942fa@gmail.com/)

```
From: Peder Bergan <peder.bergan@gmail.com>

With 512-byte logical blocks, copying a 4 KiB page takes eight
lookups of the same backing page and eight copies.

For an aligned full-page write, copy once and set all the sector
bits together. Copy a full page on read only if every sector is
valid. Keep the per-block copies for partial vectors, cached I/O
and FUA writes.

Signed-off-by: Peder Bergan <peder.bergan@gmail.com>
---
 drivers/block/null_blk/main.c | 35 ++++++++++++++++++++++++++---------
 1 file changed, 26 insertions(+), 9 deletions(-)

diff --git a/drivers/block/null_blk/main.c b/drivers/block/null_blk/main.c
index 7e36195a327bfa..84d0f5d69d8be2 100644
--- a/drivers/block/null_blk/main.c
+++ b/drivers/block/null_blk/main.c
@@ -1151,9 +1151,16 @@ static size_t null_block_span(struct nullb_device *dev, loff_t pos, size_t len,
 	return min_t(size_t, bs - (pos & (bs - 1)), len);
 }
 
+static bool null_can_batch(struct nullb_device *dev, loff_t pos, size_t len)
+{
+	return len == PAGE_SIZE && !offset_in_page(pos) &&
+		dev->blocksize == SECTOR_SIZE;
+}
+
 static blk_status_t copy_to_nullb(struct nullb *nullb, void *source,
 				  loff_t pos, size_t n, bool is_fua)
 {
+	bool cached = null_cache_active(nullb);
 	size_t temp, count = 0;
 	struct nullb_page *t_page;
 	sector_t sector;
@@ -1161,19 +1168,24 @@ static blk_status_t copy_to_nullb(struct nullb *nullb, void *source,
 	while (count < n) {
 		temp = null_block_span(nullb->dev, pos, n - count, &sector);
 
-		if (null_cache_active(nullb) && !is_fua)
+		if (cached && !is_fua)
 			null_make_cache_space(nullb, PAGE_SIZE);
 
-		t_page = null_insert_page(nullb, sector,
-			!null_cache_active(nullb) || is_fua);
+		t_page = null_insert_page(nullb, sector, !cached || is_fua);
 		if (!t_page)
 			return BLK_STS_NOSPC;
 
+		if (!cached && !is_fua &&
+		    null_can_batch(nullb->dev, pos, n - count)) {
+			temp = PAGE_SIZE;
+			bitmap_set(t_page->bitmap, 0, PAGE_SECTORS);
+		} else {
+			__set_bit(sector & SECTOR_MASK, t_page->bitmap);
+		}
+
 		memcpy_to_page(t_page->page, offset_in_page(pos),
 			       source + count, temp);
 
-		__set_bit(sector & SECTOR_MASK, t_page->bitmap);
-
 		if (is_fua)
 			null_free_sector(nullb, sector, true);
 
@@ -1186,6 +1198,7 @@ static blk_status_t copy_to_nullb(struct nullb *nullb, void *source,
 static void copy_from_nullb(struct nullb *nullb, void *dest, loff_t pos,
 			    size_t n)
 {
+	bool cached = null_cache_active(nullb);
 	size_t temp, count = 0;
 	struct nullb_page *t_page;
 	sector_t sector;
@@ -1193,13 +1206,17 @@ static void copy_from_nullb(struct nullb *nullb, void *dest, loff_t pos,
 	while (count < n) {
 		temp = null_block_span(nullb->dev, pos, n - count, &sector);
 
-		t_page = null_lookup_page(nullb, sector, false,
-			!null_cache_active(nullb));
-		if (t_page)
+		t_page = null_lookup_page(nullb, sector, false, !cached);
+		if (t_page) {
+			if (!cached &&
+			    null_can_batch(nullb->dev, pos, n - count) &&
+			    bitmap_full(t_page->bitmap, PAGE_SECTORS))
+				temp = PAGE_SIZE;
 			memcpy_from_page(dest + count, t_page->page,
 					 offset_in_page(pos), temp);
-		else
+		} else {
 			memset(dest + count, 0, temp);
+		}
 
 		count += temp;
 		pos += temp;

-- 
2.98.0
```
