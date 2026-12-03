---
title: [PATCH v3 10/18] lib/lz4: switch the HC compressor to the vendored sources
list: linux-block
message_id: 20261202-lz4-vendor-upstream-v3-10-a53bffa82fbb@samsung.com
link: https://lore.kernel.org/linux-block/20261202-lz4-vendor-upstream-v3-10-a53bffa82fbb@samsung.com/
---

# [PATCH v3 10/18] lib/lz4: switch the HC compressor to the vendored sources

来源：[https://lore.kernel.org/linux-block/20261202-lz4-vendor-upstream-v3-10-a53bffa82fbb@samsung.com/](https://lore.kernel.org/linux-block/20261202-lz4-vendor-upstream-v3-10-a53bffa82fbb@samsung.com/)

```
Replace the forked LZ4HC with thin entry points over the vendored
lz4hc.c.

Upstream routes levels 10 and up to its optimal parser, whose ~64K
workspace it allocates per call, or takes from after a state initialised
at LZ4_STREAMHC_EXTSIZE bytes (new in v1.11). Take the second: the entry
points initialise the state at the size its level needs, which callers
allocate by lz4hc_mem_compress(), now LZ4HC_MEM_COMPRESS_OPT (64K more)
for those levels and LZ4HC_MEM_COMPRESS otherwise. zram and f2fs already
allocate by it; crypto/lz4hc compresses at level 9. Level 12 now
compresses 0.1-0.8% smaller than level 9, level 10 not always smaller,
and levels above 12 compress as 12, as upstream does; document that in
f2fs.rst. In the fork, level only scaled the search depth, and 10-16
compressed within 0.2% of 9.

Levels 1 and 2 now use upstream's lz4mid: on kernel source and
binaries they are 37-85% faster for 2-7% larger output. Levels 3 to 9
compress the same, but on 4K blocks are up to 17% slower, including at
level 9, zram's lz4hc default: 2% on kernel source, 17% on a binary and
on datagen. At 64K they are up to 11% faster on kernel source.

LZ4_compress_HC() and LZ4_resetStreamHC() check the state's alignment
like the compressor's entry points.

LZ4_streamHC_t becomes incomplete and the macros that laid out the forked
structure go. LZ4HC_MEM_COMPRESS grows from 262192 to upstream's 262200,
static_asserted against LZ4_STREAMHC_MINSIZE. lz4hc.c pulls in lz4.c's
decoder tables, unused here when the fast decode loop is off, so silence
-Wunused-const-variable for this object.

This retires commit b08918fb3f27 ("lz4: do not export static symbol"):
the glue exports only the five LZ4HC entry points.

Signed-off-by: Michal Wilczynski <m.wilczynski@samsung.com>
---
 Documentation/filesystems/f2fs.rst |   2 +
 include/linux/lz4.h                |  57 +--
 lib/lz4/Makefile                   |   4 +
 lib/lz4/lz4hc_compress.c           | 799 ++++---------------------------------
 4 files changed, 101 insertions(+), 761 deletions(-)

diff --git a/Documentation/filesystems/f2fs.rst b/Documentation/filesystems/f2fs.rst
index 4d827c8a98d8371eb80604c9268bc7c029c9770c..59b760affc82db095738221ab769fb2488dd215c 100644
--- a/Documentation/filesystems/f2fs.rst
+++ b/Documentation/filesystems/f2fs.rst
@@ -318,6 +318,8 @@ compress_algorithm=%s:%d Control compress algorithm and its compress level, now,
 				 zstd           1 - 22
 				 =========      ===========
 
+			 lz4 levels above 12 compress as level 12.
+
 compress_log_size=%u	 Support configuring compress cluster size. The size will
 			 be block size * (1 << %u). The default and minimum sizes
 			 are four blocks, i.e. 16KB with 4KB blocks. A cluster has
diff --git a/include/linux/lz4.h b/include/linux/lz4.h
index 9ac9a33198c58aa5956342bfa3ee749d33079b35..8de477840342ed15572c8374eaf4520eccc27412 100644
--- a/include/linux/lz4.h
+++ b/include/linux/lz4.h
@@ -59,19 +59,14 @@
 #define LZ4HC_DEFAULT_CLEVEL			9
 #define LZ4HC_MAX_CLEVEL			16
 
-#define LZ4HC_DICTIONARY_LOGSIZE 16
-#define LZ4HC_MAXD (1<<LZ4HC_DICTIONARY_LOGSIZE)
-#define LZ4HC_MAXD_MASK (LZ4HC_MAXD - 1)
-#define LZ4HC_HASH_LOG (LZ4HC_DICTIONARY_LOGSIZE - 1)
-#define LZ4HC_HASHTABLESIZE (1 << LZ4HC_HASH_LOG)
-#define LZ4HC_HASH_MASK (LZ4HC_HASHTABLESIZE - 1)
+/* Levels from here up use the optimal parser, whose ~64K workspace
+ * follows the state: see lz4hc_mem_compress().
+ */
+#define LZ4HC_OPT_MIN_CLEVEL			10
 
 /*-************************************************************************
  *	STREAMING CONSTANTS AND STRUCTURES
  **************************************************************************/
-#define LZ4_STREAMHCSIZE        262192
-#define LZ4_STREAMHCSIZE_SIZET (262192 / sizeof(size_t))
-
 #define LZ4_STREAMDECODESIZE_U64	4
 #define LZ4_STREAMDECODESIZE		 (LZ4_STREAMDECODESIZE_U64 * \
 	sizeof(unsigned long long))
@@ -83,29 +78,10 @@
 typedef union LZ4_stream_u LZ4_stream_t;
 
 /*
- * LZ4_streamHC_t - information structure to track an LZ4HC stream.
+ * LZ4_streamHC_t - an LZ4HC stream.  Incomplete: lib/lz4 owns the layout.
+ * Allocate lz4hc_mem_compress(level) bytes and cast, do not sizeof().
  */
-typedef struct {
-	unsigned int	 hashTable[LZ4HC_HASHTABLESIZE];
-	unsigned short	 chainTable[LZ4HC_MAXD];
-	/* next block to continue on current prefix */
-	const unsigned char *end;
-	/* All index relative to this position */
-	const unsigned char *base;
-	/* alternate base for extDict */
-	const unsigned char *dictBase;
-	/* below that point, need extDict */
-	unsigned int	 dictLimit;
-	/* below that point, no more dict */
-	unsigned int	 lowLimit;
-	/* index from which to continue dict update */
-	unsigned int	 nextToUpdate;
-	unsigned int	 compressionLevel;
-} LZ4HC_CCtx_internal;
-typedef union {
-	size_t table[LZ4_STREAMHCSIZE_SIZET];
-	LZ4HC_CCtx_internal internal_donotuse;
-} LZ4_streamHC_t;
+typedef union LZ4_streamHC_u LZ4_streamHC_t;
 
 /*
  * LZ4_streamDecode_t - information structure to track an
@@ -133,18 +109,23 @@ typedef union {
  * points warn about a misaligned buffer and fail the call.
  */
 #define LZ4_MEM_COMPRESS	16416
-#define LZ4HC_MEM_COMPRESS	LZ4_STREAMHCSIZE
+#define LZ4HC_MEM_COMPRESS	262200
+#define LZ4HC_MEM_COMPRESS_OPT	327784	/* with the optimal parser's workspace */
 
 /**
  * lz4hc_mem_compress() - size of an LZ4HC state for a compression level
  * @compressionLevel: the level the state is used at
  *
  * Return: the size to allocate for the @wrkmem of LZ4_compress_HC() and
- *	for a stream passed to LZ4_resetStreamHC() at @compressionLevel.
- *	It is LZ4HC_MEM_COMPRESS at every level for now.
+ *	for a stream passed to LZ4_resetStreamHC() at @compressionLevel:
+ *	LZ4HC_MEM_COMPRESS_OPT from LZ4HC_OPT_MIN_CLEVEL up, otherwise
+ *	LZ4HC_MEM_COMPRESS.
  */
 static inline size_t lz4hc_mem_compress(int compressionLevel)
 {
+	if (compressionLevel >= LZ4HC_OPT_MIN_CLEVEL)
+		return LZ4HC_MEM_COMPRESS_OPT;
+
 	return LZ4HC_MEM_COMPRESS;
 }
 
@@ -303,8 +284,8 @@ int LZ4_decompress_safe_partial(const char *source, char *dest,
  * @dstCapacity: full or partial size of buffer 'dst',
  *	which must be already allocated
  * @compressionLevel: Recommended values are between 4 and 9, although any
- *	value between 1 and LZ4HC_MAX_CLEVEL will work.
- *	Values >LZ4HC_MAX_CLEVEL behave the same as 16.
+ *	value between 1 and LZ4HC_MAX_CLEVEL will work.  Levels above 12
+ *	compress as 12.
  * @wrkmem: address of the working memory.
  *	This requires 'wrkmem' of size lz4hc_mem_compress(compressionLevel),
  *	aligned to 8 bytes.
@@ -323,8 +304,8 @@ int LZ4_compress_HC(const char *src, char *dst, int srcSize, int dstCapacity,
  * @streamHCPtr: pointer to the 'LZ4_streamHC_t' structure, of
  *	lz4hc_mem_compress(compressionLevel) bytes
  * @compressionLevel: Recommended values are between 4 and 9, although any
- *	value between 1 and LZ4HC_MAX_CLEVEL will work.
- *	Values >LZ4HC_MAX_CLEVEL behave the same as 16.
+ *	value between 1 and LZ4HC_MAX_CLEVEL will work.  Levels above 12
+ *	compress as 12.
  *
  * An LZ4_streamHC_t structure can be allocated once
  * and re-used multiple times.
diff --git a/lib/lz4/Makefile b/lib/lz4/Makefile
index 8b4eb07694e67dd99ec7cc85212fb68138d3981e..5cbbe10beedce1199dee68992d542a1e52f89f8e 100644
--- a/lib/lz4/Makefile
+++ b/lib/lz4/Makefile
@@ -10,3 +10,7 @@ ccflags-y += -I $(src)/freestanding
 obj-$(CONFIG_LZ4_COMPRESS)	+= lz4_compress.o
 obj-$(CONFIG_LZ4HC_COMPRESS)	+= lz4hc_compress.o
 obj-$(CONFIG_LZ4_DECOMPRESS)	+= lz4_decompress.o
+
+# lz4hc.c pulls in lz4.c's common definitions, which include two decoder
+# tables nothing here uses when LZ4_FAST_DEC_LOOP is off.
+CFLAGS_lz4hc_compress.o += $(call cc-disable-warning, unused-const-variable)
diff --git a/lib/lz4/lz4hc_compress.c b/lib/lz4/lz4hc_compress.c
index 91936dc3d14bca31752a361693380aad8eb3b98a..d16b937b2129f0b4d8e1917f6f7ded4af663b44f 100644
--- a/lib/lz4/lz4hc_compress.c
+++ b/lib/lz4/lz4hc_compress.c
@@ -1,766 +1,119 @@
+// SPDX-License-Ide
```
