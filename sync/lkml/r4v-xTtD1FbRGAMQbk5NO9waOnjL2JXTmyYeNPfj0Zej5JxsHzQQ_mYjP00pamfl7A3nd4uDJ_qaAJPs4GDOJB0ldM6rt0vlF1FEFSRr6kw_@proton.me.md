---
title: [PATCH 1/2] sbitmap: fix batch allocation skipping last-bit-free word
list: linux-block
message_id: r4v-xTtD1FbRGAMQbk5NO9waOnjL2JXTmyYeNPfj0Zej5JxsHzQQ_mYjP00pamfl7A3nd4uDJ_qaAJPs4GDOJB0ldM6rt0vlF1FEFSRr6kw=@proton.me
link: https://lore.kernel.org/linux-block/r4v-xTtD1FbRGAMQbk5NO9waOnjL2JXTmyYeNPfj0Zej5JxsHzQQ_mYjP00pamfl7A3nd4uDJ_qaAJPs4GDOJB0ldM6rt0vlF1FEFSRr6kw=@proton.me/
---

# [PATCH 1/2] sbitmap: fix batch allocation skipping last-bit-free word

来源：[https://lore.kernel.org/linux-block/r4v-xTtD1FbRGAMQbk5NO9waOnjL2JXTmyYeNPfj0Zej5JxsHzQQ_mYjP00pamfl7A3nd4uDJ_qaAJPs4GDOJB0ldM6rt0vlF1FEFSRr6kw=@proton.me/](https://lore.kernel.org/linux-block/r4v-xTtD1FbRGAMQbk5NO9waOnjL2JXTmyYeNPfj0Zej5JxsHzQQ_mYjP00pamfl7A3nd4uDJ_qaAJPs4GDOJB0ldM6rt0vlF1FEFSRr6kw=@proton.me/)

```
__sbitmap_queue_get_batch() skips a word whenval =3D=3D (1UL << (map_depth =
- 1)) - 1, i.e. when every bit except the
last is set. That is wrong for nr_tags =3D=3D 1: the last free bit should
be allocated (mask 1 at offset map_depth - 1, after the existing
>> nr normalisation). An empty depth=3D1 bitmap therefore always
returns 0, and a bitmap whose words are all in that state does too.
Delete the skip entirely; find_first_zero_bit() plus the existing
nr + nr_tags <=3D map_depth test already reject words that cannot
satisfy the request, so semantics for nr_tags > 1 are unchanged.

The same function computes ((1UL << nr_tags) - 1) << nr, which is
undefined behaviour when nr_tags =3D=3D BITS_PER_LONG (reachable when
nr =3D=3D 0 in a full-width empty word) and for nr_tags <=3D 0. Guard
1 <=3D nr_tags <=3D BITS_PER_LONG up front (returning 0 otherwise, which
matches the previous outcome for nr_tags > BITS_PER_LONG since no
single word can hold such a run) and build the mask as
(~0UL >> (BITS_PER_LONG - nr_tags)) << nr, whose shift is always
in range; nr_tags =3D=3D BITS_PER_LONG then correctly yields ~0UL.

__map_depth_with_shallow() distributes a whole-bitmap shallow_depth
over the words, but its per-word remainder test
(reminder >=3D (index + 1) * word_depth) loses one bit for many uneven
geometries: e.g. depth=3D7, shift=3D2, shallow=3D4 gives allowances
[2, 1] instead of summing to 4, and depth=3D100, shift=3D6,
shallow=3D10 gives [6, 3] instead of summing to 10. Replace it with
differences of floor(cumulative_bits * shallow_depth / depth) at
the word boundaries, which telescope to exactly shallow_depth for
every geometry. Only the distribution of remainder bits changes;
the whole-bitmap total documented since commit 42e6c6ce03fd becomes
exact.

In-tree impact today is limited because blk-mq falls back to the
single-tag path when batch allocation returns 0, and affected
elevators are at most one request stricter than configured. The
API contracts themselves are nevertheless violated, and a direct
caller has no such fallback.

Testing: new KUnit suite in [PATCH 2/2]: test-only kernel reports
'# sbitmap: pass:2 fail:5 total:7'; with this fix
'# sbitmap: pass:7 fail:0 total:7' (QEMU run
https://github.com/thisisforlearn/kproof/actions/runs/48776777043).
checkpatch --strict: 0 errors.

Fixes: 9672b0d43782 ("sbitmap: add __sbitmap_queue_get_batch()")
Fixes: 42e6c6ce03fd ("lib/sbitmap: convert shallow_depth from one word to t=
he whole sbitmap")
Signed-off-by: Vaibhav Agarwal <contectforbusiness@proton.me>
---

diff --git a/lib/sbitmap.c b/lib/sbitmap.c
index 4d188d0..2e647b1 100644
--- a/lib/sbitmap.c
+++ b/lib/sbitmap.c
@@ -212,20 +212,27 @@ static unsigned int __map_depth_with_shallow(const st=
ruct sbitmap *sb,
=C2=A0 =C2=A0 =C2=A0 int index,
=C2=A0 =C2=A0 =C2=A0 unsigned int shallow_depth)
=C2=A0{
- u64 shallow_word_depth;
- unsigned int word_depth, reminder;
+ unsigned int word_depth;
+ u64 start, end;

=C2=A0 word_depth =3D __map_depth(sb, index);
=C2=A0 if (shallow_depth >=3D sb->depth)
=C2=A0 return word_depth;

- shallow_word_depth =3D word_depth * shallow_depth;
- reminder =3D do_div(shallow_word_depth, sb->depth);
-
- if (reminder >=3D (index + 1) * word_depth)
- shallow_word_depth++;
+ /*
+ * The allowance for this word is the difference between the
+ * cumulative proportional boundaries at the end and the start
+ * of the word, so the per-word allowances telescope to exactly
+ * shallow_depth over the whole bitmap.
+ */
+ start =3D (u64)index << sb->shift;
+ end =3D start + word_depth;
+ end *=3D shallow_depth;
+ do_div(end, sb->depth);
+ start *=3D shallow_depth;
+ do_div(start, sb->depth);

- return (unsigned int)shallow_word_depth;
+ return end - start;
=C2=A0}

=C2=A0static int sbitmap_find_bit(struct sbitmap *sb,
@@ -522,6 +529,8 @@ unsigned long __sbitmap_queue_get_batch(struct sbitmap_=
queue *sbq, int nr_tags,

=C2=A0 if (unlikely(sb->round_robin))
=C2=A0 return 0;
+ if (nr_tags <=3D 0 || nr_tags > BITS_PER_LONG)
+ return 0;

=C2=A0 depth =3D READ_ONCE(sb->depth);
=C2=A0 hint =3D update_alloc_hint_before_get(sb, depth);
@@ -536,14 +545,12 @@ unsigned long __sbitmap_queue_get_batch(struct sbitma=
p_queue *sbq, int nr_tags,

=C2=A0 sbitmap_deferred_clear(map, 0, 0, 0);
=C2=A0 val =3D READ_ONCE(map->word);
- if (val =3D=3D (1UL << (map_depth - 1)) - 1)
- goto next;

=C2=A0 nr =3D find_first_zero_bit(&val, map_depth);
=C2=A0 if (nr + nr_tags <=3D map_depth) {
=C2=A0 atomic_long_t *ptr =3D (atomic_long_t *) &map->word;

- get_mask =3D ((1UL << nr_tags) - 1) << nr;
+ get_mask =3D (~0UL >> (BITS_PER_LONG - nr_tags)) << nr;
=C2=A0 while (!atomic_long_try_cmpxchg(ptr, &val,
=C2=A0 =C2=A0get_mask | val))
=C2=A0 ;
@@ -555,7 +562,6 @@ unsigned long __sbitmap_queue_get_batch(struct sbitmap_=
queue *sbq, int nr_tags,
=C2=A0 return get_mask;
=C2=A0 }
=C2=A0 }
-next:
=C2=A0 /* Jump to next index. */
=C2=A0 if (++index >=3D sb->map_nr)
=C2=A0 index =3D 0;
```
