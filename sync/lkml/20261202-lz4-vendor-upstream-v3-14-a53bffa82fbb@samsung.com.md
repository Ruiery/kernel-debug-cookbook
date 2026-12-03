---
title: [PATCH v3 14/18] lib/lz4: add KUnit tests for compression and decompression
list: linux-block
message_id: 20261202-lz4-vendor-upstream-v3-14-a53bffa82fbb@samsung.com
link: https://lore.kernel.org/linux-block/20261202-lz4-vendor-upstream-v3-14-a53bffa82fbb@samsung.com/
---

# [PATCH v3 14/18] lib/lz4: add KUnit tests for compression and decompression

来源：[https://lore.kernel.org/linux-block/20261202-lz4-vendor-upstream-v3-14-a53bffa82fbb@samsung.com/](https://lore.kernel.org/linux-block/20261202-lz4-vendor-upstream-v3-14-a53bffa82fbb@samsung.com/)

```
From: "S. Biplab Raut" <Biplab.Raut@amd.com>

lib/lz4 has no in-tree tests, and this series replaces both the
compressor and the decompressor.  Add KUnit suites for the behaviour
callers rely on.

lz4_decompress:
 - round-trips through LZ4_decompress_safe() and
   LZ4_decompress_safe_partial() with exact, oversized and partial
   capacities;
 - truncated and corrupted blocks never write past the destination,
   through either entry point.  The input sits at the end of its
   allocation, so KASAN also reports over-reads;
 - an offset-0 match decodes the same whatever the buffer held before;
 - literal and match lengths longer than the output are rejected.  On
   32-bit, lengths whose extension bytes sum to SIZE_MAX are rejected
   rather than wrapped;
 - in-place decoding within LZ4_DECOMPRESS_INPLACE_MARGIN() leaves the
   output intact.  A fixed block corrupts with the old +32 margin under
   a decoder making 32-byte wild copies, and a port of upstream's
   worst-case test covers the 64-byte copies its decoder makes since
   v1.11.0.

lz4_compress:
 - LZ4_compress_default() fits LZ4_COMPRESSBOUND(), and with a smaller
   buffer fails rather than overflowing;
 - LZ4_compress_fast() across documented acceleration boundaries;
 - LZ4_compress_destSize() output decodes to exactly the consumed
   prefix;
 - the dictionary paths of zram's lz4 and lz4hc backends;
 - LZ4_compress_HC() across supported levels, including those that
   use the optimal parser, with full and limited output.

Work memory is allocated at exactly LZ4_MEM_COMPRESS,
lz4hc_mem_compress(level) and LZ4_MEM_DECOMPRESS bytes, so KASAN
reports an implementation that outgrows them.

Without this series, the 32-bit length case fails on i386 ("long match
accepted: ret=31"): the old decoder wraps the match length to 18 bytes
and accepts the block.

Signed-off-by: S. Biplab Raut <Biplab.Raut@amd.com>
[Michal: size the HC level test's work memory with lz4hc_mem_compress(),
 since levels 10-12 are no longer clamped to 9, and update the
 description to match]
Signed-off-by: Michal Wilczynski <m.wilczynski@samsung.com>
---
 lib/Kconfig               |  15 +
 lib/lz4/.kunitconfig      |   5 +
 lib/lz4/Makefile          |   1 +
 lib/lz4/tests/Makefile    |   2 +
 lib/lz4/tests/lz4_kunit.c | 912 ++++++++++++++++++++++++++++++++++++++++++++++
 5 files changed, 935 insertions(+)

diff --git a/lib/Kconfig b/lib/Kconfig
index afd96a3555f32955f4a53f1152d7a67c97248af2..06f73ab1681f7107dd6d59be77889e6797c1254a 100644
--- a/lib/Kconfig
+++ b/lib/Kconfig
@@ -199,6 +199,21 @@ config LZ4HC_COMPRESS
 config LZ4_DECOMPRESS
 	tristate
 
+config LZ4_KUNIT_TEST
+	tristate "KUnit tests for the LZ4 compression library" if !KUNIT_ALL_TESTS
+	depends on KUNIT && LZ4_COMPRESS && LZ4_DECOMPRESS
+	default KUNIT_ALL_TESTS
+	help
+	  KUnit tests for lib/lz4: block round-trips, malformed and over-long
+	  input, in-place decompression within LZ4_DECOMPRESS_INPLACE_MARGIN(),
+	  the dictionary paths zram uses and, when LZ4HC_COMPRESS is enabled,
+	  the HC compressor.
+
+	  For more information on KUnit and unit tests in general,
+	  please refer to the KUnit documentation in Documentation/dev-tools/kunit/.
+
+	  If unsure, say N.
+
 config ZSTD_COMMON
 	select XXHASH
 	tristate
diff --git a/lib/lz4/.kunitconfig b/lib/lz4/.kunitconfig
new file mode 100644
index 0000000000000000000000000000000000000000..34f775556620b170b2985221f874dea7cb449a0d
--- /dev/null
+++ b/lib/lz4/.kunitconfig
@@ -0,0 +1,5 @@
+CONFIG_KUNIT=y
+CONFIG_CRYPTO=y
+CONFIG_CRYPTO_LZ4=y
+CONFIG_CRYPTO_LZ4HC=y
+CONFIG_LZ4_KUNIT_TEST=y
diff --git a/lib/lz4/Makefile b/lib/lz4/Makefile
index 5cbbe10beedce1199dee68992d542a1e52f89f8e..89bdb729672e1c3b14a09a3d981defde12b40f37 100644
--- a/lib/lz4/Makefile
+++ b/lib/lz4/Makefile
@@ -10,6 +10,7 @@ ccflags-y += -I $(src)/freestanding
 obj-$(CONFIG_LZ4_COMPRESS)	+= lz4_compress.o
 obj-$(CONFIG_LZ4HC_COMPRESS)	+= lz4hc_compress.o
 obj-$(CONFIG_LZ4_DECOMPRESS)	+= lz4_decompress.o
+obj-$(CONFIG_LZ4_KUNIT_TEST)	+= tests/
 
 # lz4hc.c pulls in lz4.c's common definitions, which include two decoder
 # tables nothing here uses when LZ4_FAST_DEC_LOOP is off.
diff --git a/lib/lz4/tests/Makefile b/lib/lz4/tests/Makefile
new file mode 100644
index 0000000000000000000000000000000000000000..cd5186b523721c3ebb3f5caf8c3277de76b0db46
--- /dev/null
+++ b/lib/lz4/tests/Makefile
@@ -0,0 +1,2 @@
+# SPDX-License-Identifier: GPL-2.0-only
+obj-$(CONFIG_LZ4_KUNIT_TEST) += lz4_kunit.o
diff --git a/lib/lz4/tests/lz4_kunit.c b/lib/lz4/tests/lz4_kunit.c
new file mode 100644
index 0000000000000000000000000000000000000000..627c7b33497df26026de933b83da90bd84355b9b
--- /dev/null
+++ b/lib/lz4/tests/lz4_kunit.c
@@ -0,0 +1,912 @@
+// SPDX-License-Identifier: GPL-2.0-only
+/*
+ * KUnit tests for the LZ4 compression library.
+ *
+ * Copyright (C) 2026 Advanced Micro Devices, Inc.
+ */
+#include <kunit/test.h>
+#include <linux/array_size.h>
+#include <linux/limits.h>
+#include <linux/lz4.h>
+#include <linux/minmax.h>
+#include <linux/module.h>
+#include <linux/slab.h>
+#include <linux/string.h>
+
+#define LZ4_KUNIT_MAX_SIZE	8192
+#define LZ4_KUNIT_GUARD		64
+#define LZ4_KUNIT_POISON	0xab
+#define LZ4_KUNIT_PAGE		4096
+#define LZ4_KUNIT_DICT_SIZE	8192
+#define LZ4_KUNIT_INPLACE_MIN	300
+#define LZ4_KUNIT_INPLACE_MAX	4096
+#define LZ4_KUNIT_INPLACE_OFFSET	65
+
+/* Work per randomized case.  The seeds are fixed, so every run is the same. */
+#define LZ4_KUNIT_ROUNDTRIP_ITERS	4000
+#define LZ4_KUNIT_MALFORMED_ITERS	4000
+#define LZ4_KUNIT_CORRUPT_BYTES		3
+#define LZ4_KUNIT_INPLACE_ITERS		30000
+#define LZ4_KUNIT_COMPRESS_ITERS	1500
+#define LZ4_KUNIT_ACCEL_ITERS		200
+#define LZ4_KUNIT_DICT_ITERS		500
+#define LZ4_KUNIT_HC_LEVEL_ITERS	60
+#define LZ4_KUNIT_HC_DICT_ITERS		100
+
+KUNIT_DEFINE_ACTION_WRAPPER(lz4_kunit_kvfree, kvfree, const void *);
+
+/* zeroed, and freed when the case ends even if an assertion aborts it */
+static void *lz4_kunit_alloc(struct kunit *test, size_t size)
+{
+	void *p = kvzalloc(size, GFP_KERNEL);
+
+	KUNIT_ASSERT_NOT_NULL(test, p);
+	KUNIT_ASSERT_EQ(test, 0,
+			kunit_add_action_or_reset(test, lz4_kunit_kvfree, p));
+	return p;
+}
+
+/* deterministic xorshift32, so every run sees the same streams */
+static u32 prng(u32 *s)
+{
+	u32 x = *s;
+
+	x ^= x << 13;
+	x ^= x >> 17;
+	x ^= x << 5;
+	return (*s = x);
+}
+
+/*
+ * Structured data that makes the compressor emit every token shape: short
+ * and long literal runs, short and long matches, and offsets below 8, 8..15
+ * and beyond.  @lit_pct is the percentage of literal runs.
+ */
+static void gen(u8 *buf, int size, u32 *s, int lit_pct)
+{
+	int pos = 0;
+
+	while (pos < size) {
+		int mtype = prng(s) % 100;
+		int i;
+
+		if (pos == 0 || mtype < lit_pct) {
+			int lit = 1 + prng(s) % 40;
+
+			if ((prng(s) & 7) == 0)
+				lit += prng(s) % 300;
+			lit = min(lit, size - pos);
+			for (i = 0; i < lit; i++)
+				buf[pos + i] = prng(s);
+			pos += lit;
+		} else {
+			int off, len;
+
+			switch (prng(s) & 3) {
+			case 0:
+				off = 1 + prng(s) % 7;
+				break;
+			case 1:
+				off = 8 + prng(s) % 8;
+				break;
+			default:
+				off = 1 + prng(s) % min(pos, 65535);
+				break;
+			}
+			off = min(off, pos);
+			len = 4 + prng(s) % 40;
+			if ((prng(s) & 7) == 0)
+				len += prng(s) % 400;
+			len = min(len, size - pos);
+			for (i = 0; i < len; i++)
+				buf[pos + i] = buf[pos - off + i];
+			pos += len;
+		}
+	}
+}
+
+enum { FILL_RANDOM, FILL_MIXED, FILL_ZERO, FILL_SHAPES };
+
+static void fill(u8 *buf, int size, u32 *s, int shape)
+{
+	int i;
+
+	switch (shape) {
+	case FILL_RANDOM:
+		for (i = 0; i < size; i++)
+			buf[i] = prng(s);
+		break;
+	case FILL_MIXED:
+		gen(buf, size, s, 10 + prng(s) % 85);
+		break;
+	default:
+		memset(buf, 0, size);
+		break;
+	}
+}
+
+static void fill_fixed_noise(u8 *buf, int size)
+{
+	u32 s = 0x5eed1234;
+	int i;
+
+	for (i = 0; i < size; i++)
+		buf[i] = prng(&s);
+}
+
+static void poison(u8 *p, int cap)
+{
+	memset(p + cap, LZ4_KUNIT_POISON, LZ4_K
```
