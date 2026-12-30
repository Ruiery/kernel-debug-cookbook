---
title: [PATCH] null_blk: Reject max_sectors smaller than a page or logical block
list: linux-block
message_id: 20261230-nullblk-limits-v1-1-b3a1166ed910@ncti-gba.cn
link: https://lore.kernel.org/linux-block/20261230-nullblk-limits-v1-1-b3a1166ed910@ncti-gba.cn/
---

# [PATCH] null_blk: Reject max_sectors smaller than a page or logical block

来源：[https://lore.kernel.org/linux-block/20261230-nullblk-limits-v1-1-b3a1166ed910@ncti-gba.cn/](https://lore.kernel.org/linux-block/20261230-nullblk-limits-v1-1-b3a1166ed910@ncti-gba.cn/)

```
From: zengwenzheng <zengwenzheng@ncti-gba.cn>

Powering on a null_blk device with max_sectors set to 1 via configfs
triggers a warning in blk_validate_limits(). The old
blk_queue_max_hw_sectors() setter raised small limits to one page.
Since null_blk started passing queue limits to blk_mq_alloc_disk(),
the block layer sees the user-supplied value directly.

A limit large enough for a page can still be too small for a logical
block. For example, on a system with 4 KiB pages, an 8 KiB block size
and a limit of 8 sectors trigger a second warning in the same function.

Reject both cases in null_validate_conf() before allocating the disk.
Keep returning -EINVAL on activation and leave zero to select the
block layer default.

Developed with assistance from OpenAI Codex.

Fixes: e440626b1caf ("null_blk: pass queue_limits to blk_mq_alloc_disk")
Reported-by: Kong lingchen <8209240404@csu.edu.cn>
Closes: https://lore.kernel.org/r/3b84ea5e.112cc.1a2b631fd07.Coremail.8209240404@csu.edu.cn/
Signed-off-by: zengwenzheng <zengwenzheng@ncti-gba.cn>
---
I tested ten configurations before and after the change in x86_64
QEMU with 4 KiB pages and logical block sizes of 512 and 8192 bytes.
The four invalid configurations still returned -EINVAL on activation,
without the two warnings in blk_validate_limits(). The six valid
configurations retained their queue limits, including max_sectors=0.
---
 drivers/block/null_blk/main.c | 7 +++++++
 1 file changed, 7 insertions(+)

diff --git a/drivers/block/null_blk/main.c b/drivers/block/null_blk/main.c
index d3eef8d3bc46..5d9fd0ff6337 100644
--- a/drivers/block/null_blk/main.c
+++ b/drivers/block/null_blk/main.c
@@ -1888,6 +1888,13 @@ static int null_validate_conf(struct nullb_device *dev)
 		return -EINVAL;
 	}
 
+	if (dev->max_sectors &&
+	    (dev->max_sectors < PAGE_SECTORS ||
+	     dev->max_sectors < (dev->blocksize >> SECTOR_SHIFT))) {
+		pr_err("max_sectors is too small\n");
+		return -EINVAL;
+	}
+
 	if (dev->home_node != NUMA_NO_NODE &&
 	    (dev->home_node >= nr_node_ids || !node_online(dev->home_node))) {
 		pr_err("invalid home_node value\n");

---
base-commit: f69035c81d74357401522b7e4275fa6d7f482a85
change-id: 20261230-nullblk-limits-56dc3b84f34a

Best regards,
--  
zengwenzheng <zengwenzheng@ncti-gba.cn>
```
