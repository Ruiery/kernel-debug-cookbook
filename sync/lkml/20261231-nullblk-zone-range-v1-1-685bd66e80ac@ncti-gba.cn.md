---
title: [PATCH] null_blk: Reject out-of-range sectors when setting zone conditions
list: linux-block
message_id: 20261231-nullblk-zone-range-v1-1-685bd66e80ac@ncti-gba.cn
link: https://lore.kernel.org/linux-block/20261231-nullblk-zone-range-v1-1-685bd66e80ac@ncti-gba.cn/
---

# [PATCH] null_blk: Reject out-of-range sectors when setting zone conditions

来源：[https://lore.kernel.org/linux-block/20261231-nullblk-zone-range-v1-1-685bd66e80ac@ncti-gba.cn/](https://lore.kernel.org/linux-block/20261231-nullblk-zone-range-v1-1-685bd66e80ac@ncti-gba.cn/)

```
From: Zeng Wenzheng <zengwenzheng@ncti-gba.cn>

Writing 6144 to zone_offline on a 3 MiB device with 2 MiB zones
takes the last zone offline even though the last sector is 6143.
The same problem affects zone_readonly.

zone_cond_store() checks only the zone number. When the last zone
is shorter than the zone size, sectors beyond the end of the device
can still map to that zone.

Check the sector against the device capacity as well, so that these
writes return -EINVAL without changing the zone condition.

Developed with assistance from OpenAI Codex.

Fixes: d3a5738849e0 ("null_blk: support read-only and offline zone conditions")
Signed-off-by: Zeng Wenzheng <zengwenzheng@ncti-gba.cn>
---
Tested in x86_64 and arm64 QEMU guests with 2 MiB zones. On a 3 MiB
device, writes of 6144 and 8191 to zone_readonly and zone_offline
now fail with EINVAL. BLKREPORTZONE confirmed that the zone condition
and write pointer stayed unchanged. Sector 6143 still worked, as did
sector 8191 on a 4 MiB device.
---
 drivers/block/null_blk/zoned.c | 2 +-
 1 file changed, 1 insertion(+), 1 deletion(-)

diff --git a/drivers/block/null_blk/zoned.c b/drivers/block/null_blk/zoned.c
index 28689f15a01a..39856951141a 100644
--- a/drivers/block/null_blk/zoned.c
+++ b/drivers/block/null_blk/zoned.c
@@ -837,7 +837,7 @@ ssize_t zone_cond_store(struct nullb_device *dev, const char *page,
 		return ret;
 
 	zone_no = null_zone_no(dev, sector);
-	if (zone_no >= dev->nr_zones) {
+	if (zone_no >= dev->nr_zones || sector >= mb_to_sects(dev->size)) {
 		pr_err("Sector out of range\n");
 		return -EINVAL;
 	}

---
base-commit: 062843af5ed098ee4487524c0646c9d0257354f6
change-id: 20261231-nullblk-zone-range-87566c1037f8

Best regards,
--  
Zeng Wenzheng <zengwenzheng@ncti-gba.cn>
```
