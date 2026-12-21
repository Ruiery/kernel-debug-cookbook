---
title: [PATCH v4 0/2] rnull: reject device size overflow
list: linux-block
message_id: 20261219-rnull-overflow-v4-v4-0-da6a7fdf7897@gmail.com
link: https://lore.kernel.org/linux-block/20261219-rnull-overflow-v4-v4-0-da6a7fdf7897@gmail.com/
---

# [PATCH v4 0/2] rnull: reject device size overflow

来源：[https://lore.kernel.org/linux-block/20261219-rnull-overflow-v4-v4-0-da6a7fdf7897@gmail.com/](https://lore.kernel.org/linux-block/20261219-rnull-overflow-v4-v4-0-da6a7fdf7897@gmail.com/)

```
Expose the existing block-device capacity limit and use it to reject
rnull configfs sizes that would wrap during MiB conversion or be clamped
by set_capacity().

Patch 1 moves BLK_DEV_MAX_SECTORS from the private block header to
include/linux/blkdev.h. This makes the existing macro public without
changing its value or C users. Patch 2 uses it in the Rust block
abstraction and validates rnull sizes.

The series applies to v7.4-rc5. Both intermediate commits were built on
x86_64 with LLVM=1 and CLIPPY=1 for rust/kernel.o,
drivers/block/rnull/rnull.o and block/genhd.o. Source-derived host tests
exercise the store and constructor conversion boundaries, including
rejected inputs leaving the saved configfs size unchanged. The final
exported patch emails pass git am --whitespace=error on a clean base.

Changes in v4:
- Split the public-header macro move into a separate prerequisite patch
  and explain the API visibility change (Andreas).
- Rename the Rust capacity constant to DEV_MAX_SECTORS and document its
  device-capacity units and set_capacity() clamping (Andreas).
- Describe the constructor check as defensive validation for future
  callers that bypass the configfs store (Andreas).
- Refer to SECTOR_SIZE in the sectors-per-MiB documentation (Andreas).
- Add a stable backport request to the rnull fix and identify its
  prerequisite below the cut.

v3: https://lore.kernel.org/all/20261204145156.2564382-1-poilandgginchi@gmail.com/

Changes in v3:
- Move MAX_CAPACITY_MIB to configfs.rs and make it private (Andreas).
- Include the maintainers listed in the v2 review in the recipients.

v2: https://lore.kernel.org/all/20261204094213.2149164-1-poilandgginchi@gmail.com/

Changes in v2:
- Move shared capacity and conversion constants to the block abstraction.
- Reuse the C capacity macro through a public header and bindings.

v1: https://lore.kernel.org/all/20261203115742.384873-1-poilandgginchi@gmail.com/

Link: https://lore.kernel.org/all/179758821666.3884985.13618926476705991402.b4-review@b4/

---
Shengqiang Zeng (2):
      block: move BLK_DEV_MAX_SECTORS to blkdev.h
      rnull: reject device size overflow

 block/blk.h                     |  1 -
 drivers/block/rnull/configfs.rs | 21 ++++++++++++++++++---
 drivers/block/rnull/rnull.rs    | 10 +++++++++-
 include/linux/blkdev.h          |  2 ++
 rust/bindings/bindings_helper.h |  1 +
 rust/kernel/block.rs            |  8 ++++++++
 6 files changed, 38 insertions(+), 5 deletions(-)
---
base-commit: fe6ff8d5d675c01793b9f051d16055dd4aa75244
change-id: 20261219-rnull-overflow-v4-554849d418bc

Best regards,
--  
Shengqiang Zeng <poilandgginchi@gmail.com>
```
