---
title: [PATCH 2/2] sbitmap: add KUnit tests for batch and shallow allocation
list: linux-block
message_id: tUCDx4Ks4BgP5e9K_Csn4a6ZDuPuf6XddHzGqjyJ0HJJXkakGCu94PCV_tB1mugKXKICYNNpVYYzOiZqCoPTOBMD9L9PGiPhEhleauEpEKM=@proton.me
link: https://lore.kernel.org/linux-block/tUCDx4Ks4BgP5e9K_Csn4a6ZDuPuf6XddHzGqjyJ0HJJXkakGCu94PCV_tB1mugKXKICYNNpVYYzOiZqCoPTOBMD9L9PGiPhEhleauEpEKM=@proton.me/
---

# [PATCH 2/2] sbitmap: add KUnit tests for batch and shallow allocation

来源：[https://lore.kernel.org/linux-block/tUCDx4Ks4BgP5e9K_Csn4a6ZDuPuf6XddHzGqjyJ0HJJXkakGCu94PCV_tB1mugKXKICYNNpVYYzOiZqCoPTOBMD9L9PGiPhEhleauEpEKM=@proton.me/](https://lore.kernel.org/linux-block/tUCDx4Ks4BgP5e9K_Csn4a6ZDuPuf6XddHzGqjyJ0HJJXkakGCu94PCV_tB1mugKXKICYNNpVYYzOiZqCoPTOBMD9L9PGiPhEhleauEpEKM=@proton.me/)

```
Add a KUnit suite covering the batch-allocation edge cases fixed bythe prec=
eding patch and the shallow-depth distribution:

- depth=3D1 batch allocation of the only (last) bit;
- allocating the last free bit of a full-width word;
- allocating when every word has only its last bit free;
- a full BITS_PER_LONG batch request (nr_tags =3D=3D BITS_PER_LONG);
- rejection of nr_tags <=3D 0 and nr_tags > BITS_PER_LONG;
- shallow allocation summing to the requested shallow_depth for
=C2=A0 uneven geometries (depth=3D7/shift=3D2/shallow=3D4 and, on 64-bit,
=C2=A0 depth=3D100/shift=3D6/shallow=3D10).

These are new tests in a suite that does not exist yet; the cases
fail on the unfixed code (except the invalid-nr_tags guard, which
already passes on x86-64) and pass with the fix.

The test must be built-in (=3Dy), not a module, because
__sbitmap_queue_get_batch() is not exported; do not add an export
just for the test. Config fragment:

CONFIG_KUNIT=3Dy
CONFIG_SBITMAP=3Dy
CONFIG_SBITMAP_KUNIT_TEST=3Dy

Testing: on unfixed code these cases fail (pass:2 fail:5);
with [PATCH 1/2] all pass (pass:7 fail:0) -- QEMU run
https://github.com/thisisforlearn/kproof/actions/runs/48776777043.

Signed-off-by: Vaibhav Agarwal <contectforbusiness@proton.me>
---

diff --git a/lib/Kconfig.debug b/lib/Kconfig.debug
index 2d22638..322618a 100644
--- a/lib/Kconfig.debug
+++ b/lib/Kconfig.debug
@@ -3571,6 +3571,23 @@ config GLOB_KUNIT_TEST

=C2=A0 =C2=A0If unsure, say N

+config SBITMAP_KUNIT_TEST
+ tristate "KUnit test for sbitmap queue allocation" if !KUNIT_ALL_TESTS
+ depends on KUNIT
+ select SBITMAP
+ default KUNIT_ALL_TESTS
+ help
+ =C2=A0Enable this option to test sbitmap queue allocation at runtime.
+
+ =C2=A0This test suite verifies the correctness of
+ =C2=A0__sbitmap_queue_get_batch() and sbitmap_queue_get_shallow(),
+ =C2=A0including edge cases for the last bit of a word, a full-word
+ =C2=A0batch request, and uneven word depths with a shallow depth.
+ =C2=A0The test must be built-in (=3Dy), not a module, because
+ =C2=A0__sbitmap_queue_get_batch() is not exported.
+
+ =C2=A0If unsure, say N.
+
=C2=A0config PRANDOM_KUNIT_TEST
=C2=A0 tristate "KUnit test for prandom" if !KUNIT_ALL_TESTS
=C2=A0 depends on KUNIT
diff --git a/lib/tests/Makefile b/lib/tests/Makefile
index df0537e..294b219 100644
--- a/lib/tests/Makefile
+++ b/lib/tests/Makefile
@@ -47,6 +47,7 @@ obj-$(CONFIG_PRANDOM_KUNIT_TEST) +=3D random32_kunit.o
=C2=A0obj-$(CONFIG_PRINTF_KUNIT_TEST) +=3D printf_kunit.o
=C2=A0obj-$(CONFIG_RANDSTRUCT_KUNIT_TEST) +=3D randstruct_kunit.o
=C2=A0obj-$(CONFIG_SCANF_KUNIT_TEST) +=3D scanf_kunit.o
+obj-$(CONFIG_SBITMAP_KUNIT_TEST) +=3D sbitmap_kunit.o
=C2=A0obj-$(CONFIG_SEQ_BUF_KUNIT_TEST) +=3D seq_buf_kunit.o
=C2=A0obj-$(CONFIG_SLUB_KUNIT_TEST) +=3D slub_kunit.o
=C2=A0obj-$(CONFIG_TEST_SORT) +=3D test_sort.o
diff --git a/lib/tests/sbitmap_kunit.c b/lib/tests/sbitmap_kunit.c
new file mode 100644
index 0000000..8f338aa
--- /dev/null
+++ b/lib/tests/sbitmap_kunit.c
@@ -0,0 +1,139 @@
+// SPDX-License-Identifier: GPL-2.0-only
+/*
+ * Test cases for sbitmap queue allocation.
+ */
+
+#include <kunit/test.h>
+#include <linux/log2.h>
+#include <linux/numa.h>
+#include <linux/sbitmap.h>
+#include <linux/slab.h>
+
+static void sbitmap_get_batch_depth1_last_bit(struct kunit *test)
+{
+ struct sbitmap_queue sbq;
+ unsigned int offset =3D 0xdead;
+
+ KUNIT_ASSERT_EQ(test, sbitmap_queue_init_node(&sbq, 1, -1, false,
+ =C2=A0 =C2=A0 =C2=A0GFP_KERNEL, NUMA_NO_NODE), 0);
+ KUNIT_EXPECT_EQ(test, __sbitmap_queue_get_batch(&sbq, 1, &offset), 1UL);
+ KUNIT_EXPECT_EQ(test, offset, 0U);
+ sbitmap_queue_free(&sbq);
+}
+
+static void sbitmap_get_batch_last_bit_full_word(struct kunit *test)
+{
+ struct sbitmap_queue sbq;
+ unsigned int offset;
+
+ KUNIT_ASSERT_EQ(test, sbitmap_queue_init_node(&sbq, BITS_PER_LONG,
+ =C2=A0 =C2=A0 =C2=A0ilog2(BITS_PER_LONG), false, GFP_KERNEL,
+ NUMA_NO_NODE), 0);
+ /* Only the last bit of the word is free. */
+ sbq.sb.map[0].word =3D (1UL << (BITS_PER_LONG - 1)) - 1;
+ KUNIT_EXPECT_EQ(test, __sbitmap_queue_get_batch(&sbq, 1, &offset), 1UL);
+ KUNIT_EXPECT_EQ(test, offset, (unsigned int)(BITS_PER_LONG - 1));
+ sbitmap_queue_free(&sbq);
+}
+
+static void sbitmap_get_batch_last_bit_each_word(struct kunit *test)
+{
+ struct sbitmap_queue sbq;
+ unsigned int offset;
+
+ /* depth=3D8, shift=3D2: only bits 3 and 7 are free. */
+ KUNIT_ASSERT_EQ(test, sbitmap_queue_init_node(&sbq, 8, 2, false,
+ =C2=A0 =C2=A0 =C2=A0GFP_KERNEL, NUMA_NO_NODE), 0);
+ sbq.sb.map[0].word =3D 0x77;
+ sbq.sb.map[1].word =3D 0x77;
+ KUNIT_EXPECT_EQ(test, __sbitmap_queue_get_batch(&sbq, 1, &offset), 1UL);
+ KUNIT_EXPECT_TRUE(test, offset =3D=3D 3 || offset =3D=3D 7);
+ sbitmap_queue_free(&sbq);
+}
+
+static void sbitmap_get_batch_full_word(struct kunit *test)
+{
+ struct sbitmap_queue sbq;
+ unsigned int offset;
+
+ KUNIT_ASSERT_EQ(test, sbitmap_queue_init_node(&sbq, BITS_PER_LONG,
+ =C2=A0 =C2=A0 =C2=A0ilog2(BITS_PER_LONG), false, GFP_KERNEL,
+ NUMA_NO_NODE), 0);
+ KUNIT_EXPECT_EQ(test,
+ __sbitmap_queue_get_batch(&sbq, BITS_PER_LONG, &offset),
+ ~0UL);
+ KUNIT_EXPECT_EQ(test, offset, 0U);
+ sbitmap_queue_free(&sbq);
+}
+
+static void sbitmap_get_batch_invalid_nr_tags(struct kunit *test)
+{
+ struct sbitmap_queue sbq;
+ unsigned int offset;
+
+ KUNIT_ASSERT_EQ(test, sbitmap_queue_init_node(&sbq, BITS_PER_LONG,
+ =C2=A0 =C2=A0 =C2=A0ilog2(BITS_PER_LONG), false, GFP_KERNEL,
+ NUMA_NO_NODE), 0);
+ KUNIT_EXPECT_EQ(test, __sbitmap_queue_get_batch(&sbq, 0, &offset), 0UL);
+ KUNIT_EXPECT_EQ(test, __sbitmap_queue_get_batch(&sbq, -1, &offset), 0UL);
+ KUNIT_EXPECT_EQ(test,
+ __sbitmap_queue_get_batch(&sbq, BITS_PER_LONG + 1,
+ =C2=A0&offset),
+ 0UL);
+ sbitmap_queue_free(&sbq);
+}
+
+static void sbitmap_get_shallow_uneven_words(struct kunit *test)
+{
+ struct sbitmap_queue sbq;
+ int n =3D 0, nr;
+
+ /* depth=3D7, shift=3D2 (word depths 4, 3), shallow_depth=3D4. */
+ KUNIT_ASSERT_EQ(test, sbitmap_queue_init_node(&sbq, 7, 2, false,
+ =C2=A0 =C2=A0 =C2=A0GFP_KERNEL, NUMA_NO_NODE), 0);
+ sbitmap_queue_min_shallow_depth(&sbq, 4);
+ while ((nr =3D sbitmap_queue_get_shallow(&sbq, 4)) >=3D 0 && n < 16)
+ n++;
+ KUNIT_EXPECT_EQ(test, n, 4);
+ sbitmap_queue_free(&sbq);
+}
+
+#if BITS_PER_LONG =3D=3D 64
+static void sbitmap_get_shallow_uneven_words_large(struct kunit *test)
+{
+ struct sbitmap_queue sbq;
+ int n =3D 0, nr;
+
+ /* depth=3D100, shift=3D6 (word depths 64, 36), shallow_depth=3D10. */
+ KUNIT_ASSERT_EQ(test, sbitmap_queue_init_node(&sbq, 100, 6, false,
+ =C2=A0 =C2=A0 =C2=A0GFP_KERNEL, NUMA_NO_NODE), 0);
+ sbitmap_queue_min_shallow_depth(&sbq, 10);
+ while ((nr =3D sbitmap_queue_get_shallow(&sbq, 10)) >=3D 0 && n < 32)
+ n++;
+ KUNIT_EXPECT_EQ(test, n, 10);
+ sbitmap_queue_free(&sbq);
+}
+#endif
+
+static struct kunit_case sbitmap_kunit_test_cases[] =3D {
+ KUNIT_CASE(sbitmap_get_batch_depth1_last_bit),
+ KUNIT_CASE(sbitmap_get_batch_last_bit_full_word),
+ KUNIT_CASE(sbitmap_get_batch_last_bit_each_word),
+ KUNIT_CASE(sbitmap_get_batch_full_word),
+ KUNIT_CASE(sbitmap_get_batch_invalid_nr_tags),
+ KUNIT_CASE(sbitmap_get_shallow_uneven_words),
+#if BITS_PER_LONG =3D=3D 64
+ KUNIT_CASE(sbitmap_get_shallow_uneven_words_large),
+#endif
+ {}
+};
+
+static struct kunit_suite sbitmap_kunit_test_suite =3D {
+ .name =3D "sbitmap",
+ .test_cases =3D sbitmap_kunit_test_cases,
+};
+
+kunit_test_suite(sbitmap_kunit_test_suite);
+
+MODULE_DESCRIPTION("Test cases for sbitmap queue allocation");
+MODULE_LICENSE("GPL");
```
