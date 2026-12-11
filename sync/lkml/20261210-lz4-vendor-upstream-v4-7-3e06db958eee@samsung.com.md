---
title: [PATCH v4 07/18] lib/lz4: take upstream's larger in-place decompression margin
list: linux-block
message_id: 20261210-lz4-vendor-upstream-v4-7-3e06db958eee@samsung.com
link: https://lore.kernel.org/linux-block/20261210-lz4-vendor-upstream-v4-7-3e06db958eee@samsung.com/
---

# [PATCH v4 07/18] lib/lz4: take upstream's larger in-place decompression margin

来源：[https://lore.kernel.org/linux-block/20261210-lz4-vendor-upstream-v4-7-3e06db958eee@samsung.com/](https://lore.kernel.org/linux-block/20261210-lz4-vendor-upstream-v4-7-3e06db958eee@samsung.com/)

```
erofs decompresses a pcluster in place when the slack after the output
is at least LZ4_DECOMPRESS_INPLACE_MARGIN(compressed size). v1.11.1
defines it as (compressedSize >> 8) + 32, but its fast decode loop, on
by default for x86, arm64 and ppc64 (and riscv64 with fast misaligned
access), copies matches in 64-byte steps since v1.11.0 and can
overwrite input it has not read yet: of 172410 valid streams laid out
as erofs does at exactly that margin, 3660 fail to decode, none with
the fork. Images mkfs.erofs built did not hit this, but nothing in the
format rules it out.

Upstream has since raised the margin to (compressedSize >> 8) + 65, the
exact bound for its 64-byte copies, which takes a 4K pcluster's margin
from 48 to 81 bytes. Take that change: upstream commit 3d5c81017890
("lz4: in-place decompression : enlarge LZ4_DECOMPRESS_INPLACE_MARGIN()"),
lz4 PR #2104 by Yann Collet, on upstream's dev branch after v1.11.1,
applied to upstream/lz4.h unmodified; its NEWS entry and unit test are
left out. Nothing builds upstream/ yet. The next re-sync to a release
that has the change replaces this patch.

Link: https://github.com/lz4/lz4/pull/2104
Signed-off-by: Michal Wilczynski <m.wilczynski@samsung.com>
---
 lib/lz4/upstream/lz4.h | 4 +++-
 1 file changed, 3 insertions(+), 1 deletion(-)

diff --git a/lib/lz4/upstream/lz4.h b/lib/lz4/upstream/lz4.h
index e69ae5627dcee63f71c0a4e42c4c8c58f337426c..1aceecf63030d2102c669856a0e5d3aeb5e3b968 100644
--- a/lib/lz4/upstream/lz4.h
+++ b/lib/lz4/upstream/lz4.h
@@ -684,7 +684,9 @@ int LZ4_compress_destSize_extState(void* state, const char* src, char* dst, int*
  * so it's possible to reduce memory requirements by playing with them.
  */
 
-#define LZ4_DECOMPRESS_INPLACE_MARGIN(compressedSize)          (((compressedSize) >> 8) + 32)
+/* The distance between input and output shrinks by the expansion of incompressible data, up to (compressedSize >> 8) + 2 bytes,
+ * and must stay larger than the 63 bytes the decoder can write beyond a copy : margin = (compressedSize >> 8) + 2 + 63 (+32 up to v1.11.1) */
+#define LZ4_DECOMPRESS_INPLACE_MARGIN(compressedSize)          (((compressedSize) >> 8) + 65)
 #define LZ4_DECOMPRESS_INPLACE_BUFFER_SIZE(decompressedSize)   ((decompressedSize) + LZ4_DECOMPRESS_INPLACE_MARGIN(decompressedSize))  /**< note: presumes that compressedSize < decompressedSize. note2: margin is overestimated a bit, since it could use compressedSize instead */
 
 #ifndef LZ4_DISTANCE_MAX   /* history window size; can be user-defined at compile time */

-- 
2.34.1
```
