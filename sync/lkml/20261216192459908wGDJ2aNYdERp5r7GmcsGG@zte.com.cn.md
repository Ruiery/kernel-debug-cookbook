---
title: [PATCH v2] block: partitions: avoid overflow in the end-of-disk check
list: linux-block
message_id: 20261216192459908wGDJ2aNYdERp5r7GmcsGG@zte.com.cn
link: https://lore.kernel.org/linux-block/20261216192459908wGDJ2aNYdERp5r7GmcsGG@zte.com.cn/
---

# [PATCH v2] block: partitions: avoid overflow in the end-of-disk check

来源：[https://lore.kernel.org/linux-block/20261216192459908wGDJ2aNYdERp5r7GmcsGG@zte.com.cn/](https://lore.kernel.org/linux-block/20261216192459908wGDJ2aNYdERp5r7GmcsGG@zte.com.cn/)

```
From: Shao Mingyin <shao.mingyin@zte.com.cn>

blk_add_partition() limits a partition to the end of the disk, but the
check computes the sum of the partition start and size in sector_t. A
parser that reports a sector count close to the end of the address
space can make that sum wrap, which skips the limit.

For example, the EESOX parser derives each partition size from the
difference to the next table entry, so descending starts underflow to a
huge count. The partition is then created with that count, and
bdev_set_nr_sectors() stores the shifted value in a signed i_size that
turns negative. Reads on the partition return EOF, writes fail with
-ENOSPC and lseek fails with -EINVAL.

Compare the size with the capacity remaining after the partition start
instead. The preceding check rejects a start beyond the end of the disk,
so the subtraction cannot underflow, and the existing warning and
truncation still apply. A parser check would cover EESOX only; the
end-of-disk limit should not depend on every parser validating its
input.

Read the capacity once and use it for the start check, the size check
and the truncation, so that a concurrent capacity change cannot make the
subtraction underflow.

Fixes: ac0d86f58095 ("block: sanitize invalid partition table entries")
Signed-off-by: Shao Mingyin <shao.mingyin@zte.com.cn>
---
Changes in v2:
- Read the disk capacity once instead of calling get_capacity() for the
  start check, the size check and the truncation.

v1: https://lore.kernel.org/all/20261215184644721-Buy_p__uAu63yawS9PKP@zte.com.cn/

Tested on 7.4.0-rc5-next-20261130 (253f86660c1f) with an x86_64 QEMU
guest and CONFIG_ACORN_PARTITION_EESOX=y.  The 8 MiB virtio-blk image
has an XOR-encoded EESOX table at sector 7; its first entry starts at
sector 4096 and the second at 1024, so the size of the first partition
underflows.  The unpatched and patched kernels are separate builds of
the same commit and configuration, use the same initramfs, and differ
only by this diff.  A static probe opens /dev/vda1, reads 512 bytes at
offset 0, seeks to offset 512, and writes 512 bytes.

                            unpatched              patched
  vda1 size (sectors)       18446744073709548544   12288
  read 512 B (bytes)        0                      512
  lseek to 512 (offset)     -1 (EINVAL)            512
  write 512 B (bytes)       -1 (ENOSPC)            512
  vda2 size (sectors)       15360                  15360

The patched kernel logs "vda: p1 size 18446744073709548544 extends
beyond EOD, truncated"; neither kernel oopses or hangs.
---
 block/partitions/core.c | 7 ++++---
 1 file changed, 4 insertions(+), 3 deletions(-)

diff --git a/block/partitions/core.c b/block/partitions/core.c
index b5c59b79ca7c..8dd97cb3d64c 100644
--- a/block/partitions/core.c
+++ b/block/partitions/core.c
@@ -533,12 +533,13 @@ static bool blk_add_partition(struct gendisk *disk,
 {
 	sector_t size = state->parts[p].size;
 	sector_t from = state->parts[p].from;
+	sector_t capacity = get_capacity(disk);
 	struct block_device *part;
 
 	if (!size)
 		return true;
 
-	if (from >= get_capacity(disk)) {
+	if (from >= capacity) {
 		printk(KERN_WARNING
 		       "%s: p%d start %llu is beyond EOD, ",
 		       disk->disk_name, p, (unsigned long long) from);
@@ -547,7 +548,7 @@ static bool blk_add_partition(struct gendisk *disk,
 		return true;
 	}
 
-	if (from + size > get_capacity(disk)) {
+	if (size > capacity - from) {
 		printk(KERN_WARNING
 		       "%s: p%d size %llu extends beyond EOD, ",
 		       disk->disk_name, p, (unsigned long long) size);
@@ -560,7 +561,7 @@ static bool blk_add_partition(struct gendisk *disk,
 		 * example camera firmware, but we limit them to the end of the
 		 * disk to avoid creating invalid block devices.
 		 */
-		size = get_capacity(disk) - from;
+		size = capacity - from;
 	}
 
 	part = add_partition(disk, p, from, size, state->parts[p].flags,
base-commit: 253f86660c1f882fbf554db5eaa34bc5d66dc7e8
-- 
2.27.0
```
