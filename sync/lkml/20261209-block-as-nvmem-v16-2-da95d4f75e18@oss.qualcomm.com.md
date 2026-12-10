---
title: [PATCH v16 2/2] block: implement NVMEM provider
list: linux-block
message_id: 20261209-block-as-nvmem-v16-2-da95d4f75e18@oss.qualcomm.com
link: https://lore.kernel.org/linux-block/20261209-block-as-nvmem-v16-2-da95d4f75e18@oss.qualcomm.com/
---

# [PATCH v16 2/2] block: implement NVMEM provider

来源：[https://lore.kernel.org/linux-block/20261209-block-as-nvmem-v16-2-da95d4f75e18@oss.qualcomm.com/](https://lore.kernel.org/linux-block/20261209-block-as-nvmem-v16-2-da95d4f75e18@oss.qualcomm.com/)

```
On embedded devices using an eMMC it is common that one or more partitions
on the eMMC are used to store MAC addresses and Wi-Fi calibration EEPROM
data. Allow referencing the partition in device tree for the kernel and
Wi-Fi drivers accessing it via the NVMEM layer.

NVMEM is registered for a block device whose OF node describes an NVMEM
layout, either via an "nvmem-layout" child or by being a "fixed-layout"
node itself (e.g. an eMMC boot partition associated through its mmc-card
node). It is a read-only side channel onto a block device that stays fully
usable in non-exclusive mode. Consumers looking up a cell before the
provider shows up get -EPROBE_DEFER from the NVMEM core.

Exclusive openers are turned away with -EBUSY, a device described as an
NVMEM provider is not a filesystem, md or dm member. The whole disk
overlaps every partition, so an NVMEM on a partition also refuses
exclusive access to the disk.

Reads go directly to the device with bdev_rw_virt(), rounded out to the
logical block size, as serving them from the page cache would require the
inode and mapping invalidate locks and a stable block size that only an
opener can guarantee. That also rules out kernel_read(), which needs a
struct file and so an open of the block device, taking disk->open_mutex,
and possibly deadlocking with NVMEM registration and removal.

Reviewed-by: Bartosz Golaszewski <bartosz.golaszewski@oss.qualcomm.com>
Reviewed-by: Christoph Hellwig <hch@lst.de>
Signed-off-by: Loic Poulain <loic.poulain@oss.qualcomm.com>
---
 MAINTAINERS               |   1 +
 block/Kconfig             |  11 +++
 block/Makefile            |   1 +
 block/bdev.c              |  12 ++++
 block/blk-nvmem.c         | 175 ++++++++++++++++++++++++++++++++++++++++++++++
 block/blk.h               |  14 ++++
 block/genhd.c             |  13 +++-
 block/partitions/core.c   |   5 ++
 include/linux/blk_types.h |   4 ++
 9 files changed, 233 insertions(+), 3 deletions(-)

diff --git a/MAINTAINERS b/MAINTAINERS
index c00d3612c9acf4665bf89376877f1ca883cb1b2a..0527aff11c92291aca50a4e716eca0438a583b28 100644
--- a/MAINTAINERS
+++ b/MAINTAINERS
@@ -20323,6 +20323,7 @@ S:	Maintained
 T:	git git://git.kernel.org/pub/scm/linux/kernel/git/srini/nvmem.git
 F:	Documentation/ABI/stable/sysfs-bus-nvmem
 F:	Documentation/devicetree/bindings/nvmem/
+F:	block/blk-nvmem.c
 F:	drivers/nvmem/
 F:	include/dt-bindings/nvmem/
 F:	include/linux/nvmem-consumer.h
diff --git a/block/Kconfig b/block/Kconfig
index 70e4a66d941ff66ecb0ec34f4f7eff7fd1e4be40..4899ad572c71ffdbb62460d57623216254893ddc 100644
--- a/block/Kconfig
+++ b/block/Kconfig
@@ -209,6 +209,17 @@ config BLK_INLINE_ENCRYPTION_FALLBACK
 	  by falling back to the kernel crypto API when inline
 	  encryption hardware is not present.
 
+config BLK_NVMEM
+	bool "Block device NVMEM provider"
+	depends on OF
+	depends on NVMEM
+	help
+	  Allow block devices (or partitions) to act as NVMEM providers,
+	  exposing factory-provisioned data such as MAC addresses or Wi-Fi
+	  calibration blobs to the drivers that consume them. This is
+	  typically used on embedded devices where such data is stored in a
+	  dedicated area of an eMMC, instead of a separate EEPROM or OTP.
+
 source "block/partitions/Kconfig"
 
 config BLK_PM
diff --git a/block/Makefile b/block/Makefile
index e7bd320e3d6971a8abf584f5de42776bb54e8216..826af86edce4e86eceb06c744e740abd0cab139f 100644
--- a/block/Makefile
+++ b/block/Makefile
@@ -39,3 +39,4 @@ obj-$(CONFIG_BLK_INLINE_ENCRYPTION)	+= blk-crypto.o blk-crypto-profile.o \
 					   blk-crypto-sysfs.o
 obj-$(CONFIG_BLK_INLINE_ENCRYPTION_FALLBACK)	+= blk-crypto-fallback.o
 obj-$(CONFIG_BLOCK_HOLDER_DEPRECATED)	+= holder.o
+obj-$(CONFIG_BLK_NVMEM)		+= blk-nvmem.o
diff --git a/block/bdev.c b/block/bdev.c
index e0a3dbb06837f0e82016cd531264e7d55cfddc23..357c5d721868ab4f3acddb9cfc150556c59fe3d3 100644
--- a/block/bdev.c
+++ b/block/bdev.c
@@ -994,6 +994,8 @@ int bdev_open(struct block_device *bdev, blk_mode_t mode, void *holder,
 	if (!try_module_get(disk->fops->owner))
 		goto abort_claiming;
 	ret = -EBUSY;
+	if (holder && bdev_overlaps_nvmem(bdev))
+		goto put_module;
 	if (!bdev_may_open(bdev, mode))
 		goto put_module;
 	if (bdev_is_partition(bdev))
@@ -1002,6 +1004,11 @@ int bdev_open(struct block_device *bdev, blk_mode_t mode, void *holder,
 		ret = blkdev_get_whole(bdev, mode);
 	if (ret)
 		goto put_module;
+	/* the partition table may have been rescanned by the get above */
+	if (holder && bdev_overlaps_nvmem(bdev)) {
+		ret = -EBUSY;
+		goto put_bdev;
+	}
 	bdev_claim_write_access(bdev, mode);
 	if (holder) {
 		bd_finish_claiming(bdev, holder, hops);
@@ -1036,6 +1043,11 @@ int bdev_open(struct block_device *bdev, blk_mode_t mode, void *holder,
 	bdev_file->private_data = holder;
 
 	return 0;
+put_bdev:
+	if (bdev_is_partition(bdev))
+		blkdev_put_part(bdev);
+	else
+		blkdev_put_whole(bdev);
 put_module:
 	module_put(disk->fops->owner);
 abort_claiming:
diff --git a/block/blk-nvmem.c b/block/blk-nvmem.c
new file mode 100644
index 0000000000000000000000000000000000000000..6ee58aa0d06953c9bb3a7a62d076043eb3891849
--- /dev/null
+++ b/block/blk-nvmem.c
@@ -0,0 +1,175 @@
+// SPDX-License-Identifier: GPL-2.0-or-later
+/*
+ * block device NVMEM provider
+ *
+ * Copyright (c) 2024 Daniel Golle <daniel@makrotopia.org>
+ * Copyright (c) Qualcomm Technologies, Inc. and/or its subsidiaries.
+ *
+ * Useful on devices using a whole disk or a partition (e.g. an eMMC boot
+ * partition) to store MAC addresses, Bluetooth addresses or Wi-Fi
+ * calibration EEPROM data.
+ *
+ * The NVMEM device is a read-only side channel onto a block device. It never
+ * opens or claims the device, so non-exclusive users keep working. Exclusive
+ * access is refused while the NVMEM device exists (-EBUSY).
+ */
+
+#include <linux/bio.h>
+#include <linux/blkdev.h>
+#include <linux/device.h>
+#include <linux/nvmem-provider.h>
+#include <linux/of.h>
+#include <linux/slab.h>
+
+#include "blk.h"
+
+static int blk_nvmem_reg_read(void *priv, unsigned int from,
+			      void *val, size_t bytes)
+{
+	struct block_device *bdev = priv;
+	unsigned int bsize = bdev_logical_block_size(bdev);
+	size_t bufsize = max_t(size_t, bsize, PAGE_SIZE);
+	loff_t size = bdev_nr_bytes(bdev);
+	loff_t pos = from;
+	void *buf;
+	int ret = 0;
+
+	if (bytes > size || pos > size - bytes)
+		return -EIO;
+
+	buf = kmalloc(bufsize, GFP_KERNEL);
+	if (!buf)
+		return -ENOMEM;
+
+	while (bytes) {
+		loff_t start = round_down(pos, bsize);
+		size_t offset = pos - start;
+		size_t len = min(bytes, bufsize - offset);
+
+		ret = bdev_rw_virt(bdev, start >> SECTOR_SHIFT, buf,
+				   round_up(offset + len, bsize), REQ_OP_READ);
+		if (ret)
+			break;
+
+		memcpy(val, buf + offset, len);
+
+		val += len;
+		pos += len;
+		bytes -= len;
+	}
+
+	kfree(buf);
+
+	return ret;
+}
+
+/*
+ * Test whether claiming @bdev exclusively would conflict with an NVMEM device,
+ * the whole disk overlaps every partition, partitions do not overlap each other.
+ */
+bool bdev_overlaps_nvmem(struct block_device *bdev)
+{
+	struct gendisk *disk = bdev->bd_disk;
+	struct block_device *part;
+	unsigned long idx;
+
+	lockdep_assert_held(&disk->open_mutex);
+
+	/* Is the part already exported as NVMEM or part of a NVMEM disk? */
+	if (bdev_is_partition(bdev)) {
+		part = xa_load(&disk->part_tbl, bdev_partno(bdev));
+
+		return (part && part->bd_nvmem) || bdev_whole(bdev)->bd_nvmem;
+	}
+
+	/* Is there an NVMEM anywhere on this disk? */
+	xa_for_each(&disk->part_tbl, idx, part)
+		if (part->bd_nvmem)
+			return true;
+
+	return false;
+}
+
+/* Register @bdev as an NVMEM device if the device tree describes it as one */
+void blk_nvmem_add(struct block_device *bdev)
+{
+	struct device *dev = &bdev->bd_device;
+	struct device_node *np = dev_of_node(dev);
+	unsigned int bsize = bdev_logical_block_size(bdev);
+	loff_t size = bdev_nr_bytes(bdev);
+	struct nvmem_config config = {
+		.id		= NVMEM_DEVID_NONE,
+		.owner		= THIS_MODULE,
+		.word_size	= 1,
+		
```
