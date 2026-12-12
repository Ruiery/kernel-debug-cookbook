---
title: [PATCH 1/2] sbitmap: fix batch allocation skipping last-bit-free word
list: linux-block
message_id: RX5VRjFQZGaX5pnCb-T-AaXRs0hut5gIw2CV_vV0xOltEpCf4C9wcpgw9dwolIRyJ5Rt5cQwQkXXieNhoA9oVXKId_0feMhK0p2mMLWQ6jg=@proton.me
link: https://lore.kernel.org/linux-block/RX5VRjFQZGaX5pnCb-T-AaXRs0hut5gIw2CV_vV0xOltEpCf4C9wcpgw9dwolIRyJ5Rt5cQwQkXXieNhoA9oVXKId_0feMhK0p2mMLWQ6jg=@proton.me/
---

# [PATCH 1/2] sbitmap: fix batch allocation skipping last-bit-free word

来源：[https://lore.kernel.org/linux-block/RX5VRjFQZGaX5pnCb-T-AaXRs0hut5gIw2CV_vV0xOltEpCf4C9wcpgw9dwolIRyJ5Rt5cQwQkXXieNhoA9oVXKId_0feMhK0p2mMLWQ6jg=@proton.me/](https://lore.kernel.org/linux-block/RX5VRjFQZGaX5pnCb-T-AaXRs0hut5gIw2CV_vV0xOltEpCf4C9wcpgw9dwolIRyJ5Rt5cQwQkXXieNhoA9oVXKId_0feMhK0p2mMLWQ6jg=@proton.me/)

```
__sbitmap_queue_get_batch() skips a word when
    val =3D=3D (1UL << (map_depth - 1)) - 1, i.e. when every bit except the
    last is set. That is wrong for nr_tags =3D=3D 1: the last free bit shou=
ld
    be allocated (mask 1 at offset map_depth - 1, after the existing
    >> nr normalisation). An empty depth=3D1 bitmap therefore always
    returns 0, and a bitmap whose words are all in that state does too.
    Delete the skip entirely; find_first_zero_bit() plus the existing
    nr + nr_tags <=3D map_depth test already reject words that cannot
    satisfy the request, so semantics for nr_tags > 1 are unchanged.
   =20
    The same function computes ((1UL << nr_tags) - 1) << nr, which is
    undefined behaviour when nr_tags =3D=3D BITS_PER_LONG (reachable when
    nr =3D=3D 0 in a full-width empty word) and for nr_tags <=3D 0. Guard
    1 <=3D nr_tags <=3D BITS_PER_LONG up front (returning 0 otherwise, whic=
h
    matches the previous outcome for nr_tags > BITS_PER_LONG since no
    single word can hold such a run) and build the mask as
    (~0UL >> (BITS_PER_LONG - nr_tags)) << nr, whose shift is always
    in range; nr_tags =3D=3D BITS_PER_LONG then correctly yields ~0UL.
   =20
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
   =20
    In-tree impact today is limited because blk-mq falls back to the
    single-tag path when batch allocation returns 0, and affected
    elevators are at most one request stricter than configured. The
    API contracts themselves are nevertheless violated, and a direct
    caller has no such fallback.
   =20
    Testing: new KUnit suite in [PATCH 2/2]: test-only kernel reports
    '# sbitmap: pass:2 fail:5 total:7'; with this fix
    '# sbitmap: pass:7 fail:0 total:7' (QEMU run
    https://github.com/thisisforlearn/kproof/actions/runs/48776777043).
    checkpatch --strict: 0 errors.
   =20
    Fixes: 9672b0d43782 ("sbitmap: add __sbitmap_queue_get_batch()")
    Fixes: 42e6c6ce03fd ("lib/sbitmap: convert shallow_depth from one word =
to the whole sbitmap")
    Signed-off-by: Vaibhav Agarwal <contectforbusiness@proton.me>
    ---
   =20
    diff --git a/lib/sbitmap.c b/lib/sbitmap.c
    index 4d188d0..2e647b1 100644
    --- a/lib/sbitmap.c
    +++ b/lib/sbitmap.c
    @@ -212,20 +212,27 @@ static unsigned int __map_depth_with_shallow(cons=
t struct sbitmap *sb,
    =09=09=09=09=09 =C2=A0 =C2=A0 int index,
    =09=09=09=09=09 =C2=A0 =C2=A0 unsigned int shallow_depth)
    =C2=A0{
    -=09u64 shallow_word_depth;
    -=09unsigned int word_depth, reminder;
    +=09unsigned int word_depth;
    +=09u64 start, end;
    =C2=A0
    =C2=A0=09word_depth =3D __map_depth(sb, index);
    =C2=A0=09if (shallow_depth >=3D sb->depth)
    =C2=A0=09=09return word_depth;
    =C2=A0
    -=09shallow_word_depth =3D word_depth * shallow_depth;
    -=09reminder =3D do_div(shallow_word_depth, sb->depth);
    -
    -=09if (reminder >=3D (index + 1) * word_depth)
    -=09=09shallow_word_depth++;
    +=09/*
    +=09 * The allowance for this word is the difference between the
    +=09 * cumulative proportional boundaries at the end and the start
    +=09 * of the word, so the per-word allowances telescope to exactly
    +=09 * shallow_depth over the whole bitmap.
    +=09 */
    +=09start =3D (u64)index << sb->shift;
    +=09end =3D start + word_depth;
    +=09end *=3D shallow_depth;
    +=09do_div(end, sb->depth);
    +=09start *=3D shallow_depth;
    +=09do_div(start, sb->depth);
    =C2=A0
    -=09return (unsigned int)shallow_word_depth;
    +=09return end - start;
    =C2=A0}
    =C2=A0
    =C2=A0static int sbitmap_find_bit(struct sbitmap *sb,
    @@ -522,6 +529,8 @@ unsigned long __sbitmap_queue_get_batch(struct sbit=
map_queue *sbq, int nr_tags,
    =C2=A0
    =C2=A0=09if (unlikely(sb->round_robin))
    =C2=A0=09=09return 0;
    +=09if (nr_tags <=3D 0 || nr_tags > BITS_PER_LONG)
    +=09=09return 0;
    =C2=A0
    =C2=A0=09depth =3D READ_ONCE(sb->depth);
    =C2=A0=09hint =3D update_alloc_hint_before_get(sb, depth);
    @@ -536,14 +545,12 @@ unsigned long __sbitmap_queue_get_batch(struct sb=
itmap_queue *sbq, int nr_tags,
    =C2=A0
    =C2=A0=09=09sbitmap_deferred_clear(map, 0, 0, 0);
    =C2=A0=09=09val =3D READ_ONCE(map->word);
    -=09=09if (val =3D=3D (1UL << (map_depth - 1)) - 1)
    -=09=09=09goto next;
    =C2=A0
    =C2=A0=09=09nr =3D find_first_zero_bit(&val, map_depth);
    =C2=A0=09=09if (nr + nr_tags <=3D map_depth) {
    =C2=A0=09=09=09atomic_long_t *ptr =3D (atomic_long_t *) &map->word;
    =C2=A0
    -=09=09=09get_mask =3D ((1UL << nr_tags) - 1) << nr;
    +=09=09=09get_mask =3D (~0UL >> (BITS_PER_LONG - nr_tags)) << nr;
    =C2=A0=09=09=09while (!atomic_long_try_cmpxchg(ptr, &val,
    =C2=A0=09=09=09=09=09=09=09 =C2=A0get_mask | val))
    =C2=A0=09=09=09=09;
    @@ -555,7 +562,6 @@ unsigned long __sbitmap_queue_get_batch(struct sbit=
map_queue *sbq, int nr_tags,
    =C2=A0=09=09=09=09return get_mask;
    =C2=A0=09=09=09}
    =C2=A0=09=09}
    -next:
    =C2=A0=09=09/* Jump to next index. */
    =C2=A0=09=09if (++index >=3D sb->map_nr)
    =C2=A0=09=09=09index =3D 0;
```
