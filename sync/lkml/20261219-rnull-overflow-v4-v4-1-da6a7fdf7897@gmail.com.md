---
title: [PATCH v4 1/2] block: move BLK_DEV_MAX_SECTORS to blkdev.h
list: linux-block
message_id: 20261219-rnull-overflow-v4-v4-1-da6a7fdf7897@gmail.com
link: https://lore.kernel.org/linux-block/20261219-rnull-overflow-v4-v4-1-da6a7fdf7897@gmail.com/
---

# [PATCH v4 1/2] block: move BLK_DEV_MAX_SECTORS to blkdev.h

来源：[https://lore.kernel.org/linux-block/20261219-rnull-overflow-v4-v4-1-da6a7fdf7897@gmail.com/](https://lore.kernel.org/linux-block/20261219-rnull-overflow-v4-v4-1-da6a7fdf7897@gmail.com/)

```
BLK_DEV_MAX_SECTORS is defined in the private block/blk.h header. The Rust
block abstraction needs this device-capacity limit through its generated
bindings so rnull can reject sizes that set_capacity() would clamp.

Move the existing definition to include/linux/blkdev.h, making the macro
available to users of the public block-device header. Its value and all
existing C uses remain unchanged.

Link: https://lore.kernel.org/all/179758821666.3884985.13618926476705991402.b4-review@b4/
Signed-off-by: Shengqiang Zeng <poilandgginchi@gmail.com>
---
 block/blk.h            | 1 -
 include/linux/blkdev.h | 2 ++
 2 files changed, 2 insertions(+), 1 deletion(-)

diff --git a/block/blk.h b/block/blk.h
index 105fff157bfb..13fa24aa05ea 100644
--- a/block/blk.h
+++ b/block/blk.h
@@ -23,7 +23,6 @@ struct elv_change_ctx;
  */
 #define BLK_DEF_MAX_SECTORS_CAP	(SZ_4M >> SECTOR_SHIFT)
 
-#define	BLK_DEV_MAX_SECTORS	(LLONG_MAX >> 9)
 #define	BLK_MIN_SEGMENT_SIZE	4096
 
 /* Max future timer expiry for timeouts */
diff --git a/include/linux/blkdev.h b/include/linux/blkdev.h
index 215753171cef..3acdcb895394 100644
--- a/include/linux/blkdev.h
+++ b/include/linux/blkdev.h
@@ -58,6 +58,8 @@ extern const struct class block_class;
 #define DISK_MAX_PARTS			256
 #define DISK_NAME_LEN			32
 
+#define	BLK_DEV_MAX_SECTORS	(LLONG_MAX >> 9)
+
 #define PARTITION_META_INFO_VOLNAMELTH	64
 /*
  * Enough for the string representation of any kind of UUID plus NULL.

-- 
2.43.0
```
