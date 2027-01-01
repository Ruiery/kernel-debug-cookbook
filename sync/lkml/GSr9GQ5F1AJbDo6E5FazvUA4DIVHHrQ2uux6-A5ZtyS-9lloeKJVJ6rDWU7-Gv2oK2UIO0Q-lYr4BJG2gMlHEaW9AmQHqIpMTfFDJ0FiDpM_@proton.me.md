---
title: [PATCH] block: fix overflow in write zeroes unmap limit conversion
list: linux-block
message_id: GSr9GQ5F1AJbDo6E5FazvUA4DIVHHrQ2uux6-A5ZtyS-9lloeKJVJ6rDWU7-Gv2oK2UIO0Q-lYr4BJG2gMlHEaW9AmQHqIpMTfFDJ0FiDpM=@proton.me
link: https://lore.kernel.org/linux-block/GSr9GQ5F1AJbDo6E5FazvUA4DIVHHrQ2uux6-A5ZtyS-9lloeKJVJ6rDWU7-Gv2oK2UIO0Q-lYr4BJG2gMlHEaW9AmQHqIpMTfFDJ0FiDpM=@proton.me/
---

# [PATCH] block: fix overflow in write zeroes unmap limit conversion

来源：[https://lore.kernel.org/linux-block/GSr9GQ5F1AJbDo6E5FazvUA4DIVHHrQ2uux6-A5ZtyS-9lloeKJVJ6rDWU7-Gv2oK2UIO0Q-lYr4BJG2gMlHEaW9AmQHqIpMTfFDJ0FiDpM=@proton.me/](https://lore.kernel.org/linux-block/GSr9GQ5F1AJbDo6E5FazvUA4DIVHHrQ2uux6-A5ZtyS-9lloeKJVJ6rDWU7-Gv2oK2UIO0Q-lYr4BJG2gMlHEaW9AmQHqIpMTfFDJ0FiDpM=@proton.me/)

```
From 1849663cb32d2c44f922cfab839d80692e010ab2 Mon Sep 17 00:00:00 2001
From: Felipe Yorrison <Harrisoonn@proton.me>
Date: Thu, 31 Dec 2026 21:56:49 -0300
Subject: [PATCH] block: fix overflow in write zeroes unmap limit conversion

The hardware write zeroes unmap limit is stored in sectors,
but the sysfs interface exposes the value in bytes.

The shift is evaluated as an unsigned int expression, so the
result can overflow before it is assigned to unsigned long.

Use unsigned long long for the byte values and kstrtoull()
to parse the sysfs input, allowing the full hardware limit
to be represented and compared correctly.

Signed-off-by: Felipe Yorrison <Harrisoonn@proton.me>
---
 block/blk-sysfs.c | 12 +++++++-----
 1 file changed, 7 insertions(+), 5 deletions(-)

diff --git a/block/blk-sysfs.c b/block/blk-sysfs.c
index 4f7103285621..3b18a3b48afd 100644
--- a/block/blk-sysfs.c
+++ b/block/blk-sysfs.c
@@ -296,14 +296,16 @@ static int queue_max_discard_sectors_store(struct gen=
disk *disk,
 static int queue_max_wzeroes_unmap_sectors_store(struct gendisk *disk,
 =09=09const char *page, size_t count, struct queue_limits *lim)
 {
-=09unsigned long max_zeroes_bytes, max_hw_zeroes_bytes;
-=09ssize_t ret;
+=09unsigned long long max_zeroes_bytes, max_hw_zeroes_bytes;
+=09int ret;
=20
-=09ret =3D queue_var_store(&max_zeroes_bytes, page, count);
-=09if (ret < 0)
+=09ret =3D kstrtoull(page, 10, &max_zeroes_bytes);
+=09if (ret)
 =09=09return ret;
=20
-=09max_hw_zeroes_bytes =3D lim->max_hw_wzeroes_unmap_sectors << SECTOR_SHI=
FT;
+=09max_hw_zeroes_bytes =3D
+=09=09(unsigned long long)lim->max_hw_wzeroes_unmap_sectors
+=09=09<< SECTOR_SHIFT;
 =09if (max_zeroes_bytes !=3D 0 && max_zeroes_bytes !=3D max_hw_zeroes_byte=
s)
 =09=09return -EINVAL;
=20
--=20
2.53.0
```
