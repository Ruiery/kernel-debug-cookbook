---
title: [PATCH v14 2/2] block: implement NVMEM provider
list: linux-block
message_id: 20261201-block-as-nvmem-v14-2-3a07f4ff246c@oss.qualcomm.com
link: https://lore.kernel.org/linux-block/20261201-block-as-nvmem-v14-2-3a07f4ff246c@oss.qualcomm.com/
---

# [PATCH v14 2/2] block: implement NVMEM provider

来源：[https://lore.kernel.org/linux-block/20261201-block-as-nvmem-v14-2-3a07f4ff246c@oss.qualcomm.com/](https://lore.kernel.org/linux-block/20261201-block-as-nvmem-v14-2-3a07f4ff246c@oss.qualcomm.com/)

```
On embedded devices using an eMMC it is common that one or more partitions
on the eMMC are used to store MAC addresses and Wi-Fi calibration EEPROM
data. Allow referencing the partition in device tree for the kernel and
Wi-Fi drivers accessing it via the NVMEM layer.

NVMEM is registered for a block device whose OF node describes an NVMEM
layout, either via an "nvmem-layout" child or by being a "fixed-layout"
node itself (e.g. an eMMC boot partition associated through its mmc-card
node). In the latter case the NVMEM core populates the layout device on the
block device's own OF node, so that node ends up marked OF_POPULATED_BUS
and shared with the layout device for as long as the block device exists.

The NVMEM device is a read-only side channel onto a block device that stays
fully usable, and it never takes ownership of it. Reads are served from the
page cache of the block device, the same way the partition table itself is
read (see read_part_sector()), so they are coherent with the other users of
that same block device, but the data is only as stable as whatever owns the
block device keeps it.

Going through the page cache instead of opening the block device is what
makes the lifetime of the NVMEM device work out. blk_nvmem_del() runs under
disk->open_mutex (drop_partition()) and has to wait, through
nvmem_unregister(), for the in-flight readers to drain before the NVMEM
device is gone, as it is a child of the block device that is about to be
deleted. A reader that opened the block device would take disk->open_mutex
itself and deadlock against that wait. A read stuck on dead hardware
instead delays the partition removal until the driver times out.

Registering a partition happens under the same mutex, and synchronously
probes the layout driver, which for all in-tree layouts is device tree
parsing plus reads through the same page cache path.

Exclusive openers are turned away with -EBUSY instead, a block device
described as an NVMEM provider in the device tree is not a filesystem, md
or dm member. Openers that do not ask for exclusive access (udev, blkid,
dd, and provisioning tools that do not use O_EXCL) keep working and see the
same data through the shared page cache.

Consumers looking up a cell before the provider shows up get -EPROBE_DEFER
from the NVMEM core and retry later.

Reviewed-by: Bartosz Golaszewski <bartosz.golaszewski@oss.qualcomm.com>
Reviewed-by: Christoph Hellwig <hch@lst.de>
Signed-off-by: Loic Poulain <loic.poulain@oss.qualcomm.com>
---
 MAINTAINERS               |   1 +
 block/Kconfig             |  11 +++++
 block/Makefile            |   1 +
 block/bdev.c              |   7 +++
 block/blk-nvmem.c         | 121 ++++++++++++++++++++++++++++++++++++++++++++++
 block/blk.h               |  18 +++++++
 block/genhd.c             |   4 ++
 block/partitions/core.c   |   5 ++
 include/linux/blk_types.h |   4 ++
 9 files changed, 172 insertions(+)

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
index e0a3dbb06837f0e82016cd531264e7d55cfddc23..730a42c6161afadb0cdcae6f9681f5f84afcfee5 100644
--- a/block/bdev.c
+++ b/block/bdev.c
@@ -976,6 +976,13 @@ int bdev_open(struct block_device *bdev, blk_mode_t mode, void *holder,
 	int ret;
 
 	if (holder) {
+		/*
+		 * A block device providing NVMEM cells is not a filesystem,
+		 * md or dm member and must not be claimed exclusively.
+		 */
+		if (bdev_is_nvmem(bdev))
+			return -EBUSY;
+
 		mode |= BLK_OPEN_EXCL;
 		ret = bd_prepare_to_claim(bdev, holder, hops);
 		if (ret)
diff --git a/block/blk-nvmem.c b/block/blk-nvmem.c
new file mode 100644
index 0000000000000000000000000000000000000000..8d29fd338f0b070f30e70aabb80df8be4d4845a3
--- /dev/null
+++ b/block/blk-nvmem.c
@@ -0,0 +1,121 @@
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
+ * The NVMEM device is a read-only side channel onto a block device that stays
+ * fully usable, and never takes ownership of it. Reads go through the page
+ * cache of the block device, so they are coherent with the other users of that
+ * same block device, but the data is only as stable as whatever owns the block
+ * device keeps it.
+ */
+
+#include <linux/device.h>
+#include <linux/highmem.h>
+#include <linux/nvmem-provider.h>
+#include <linux/of.h>
+#include <linux/pagemap.h>
+
+#include "blk.h"
+
+static int blk_nvmem_reg_read(void *priv, unsigned int from,
+			      void *val, size_t bytes)
+{
+	struct block_device *bdev = priv;
+	struct address_space *mapping = bdev->bd_mapping;
+	loff_t pos = from;
+
+	/* the device may have shrunk since the NVMEM device was registered */
+	if (pos + bytes > bdev_nr_bytes(bdev))
+		return -EIO;
+
+	while (bytes) {
+		struct folio *folio;
+		size_t offset, len;
+
+		folio = read_mapping_folio(mapping, pos >> PAGE_SHIFT, NULL);
+		if (IS_ERR(folio))
+			return PTR_ERR(folio);
+
+		offset = offset_in_folio(folio, pos);
+		len = min(bytes, folio_size(folio) - offset);
+		memcpy_from_folio(val, folio, offset, len);
+		folio_put(folio);
+
+		val += len;
+		pos += len;
+		bytes -= len;
+	}
+
+	return 0;
+}
+
+void blk_nvmem_add(struct block_device *bdev)
+{
+	struct device *dev = &bdev->bd_device;
+	struct device_node *np = dev_of_node(dev);
+	loff_t size = bdev_nr_bytes(bdev);
+	struct nvmem_config config = {
+		.id		= NVMEM_DEVID_NONE,
+		.owner		= THIS_MODULE,
+		.word_size	= 1,
+		.stride		= 1,
+		.read_only	= true,
+		.root_only	= true,
+		.ignore_wp	= true,
+		.dev		= dev,
+		.name		= dev_name(dev),
+		.of_node	= np,
+		.priv		= bdev,
+		.reg_read	= blk_nvmem_reg_read,
+	};
+	struct nvmem_device *nvmem;
+	struct device_node *child;
+
+	/* skip devices which do not have a device tree node */
+	if (!np)
+		return;
+
+	/*
+	 * Only register devices which the device tree describes a layout for,
+	 * either in an "nvmem-layout" child node or on the node itself, as
+	 * of_nvmem_layout_get_container() looks it up.
+	 */
+	child = of_get_child_by_name(np, "nv
```
