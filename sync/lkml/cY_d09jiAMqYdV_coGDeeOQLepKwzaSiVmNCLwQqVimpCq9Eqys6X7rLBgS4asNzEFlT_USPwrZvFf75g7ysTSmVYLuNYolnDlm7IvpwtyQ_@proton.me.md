---
title: [PATCH] block/aix: bound %s reads of on-disk lvname.name fields
list: linux-block
message_id: cY_d09jiAMqYdV_coGDeeOQLepKwzaSiVmNCLwQqVimpCq9Eqys6X7rLBgS4asNzEFlT_USPwrZvFf75g7ysTSmVYLuNYolnDlm7IvpwtyQ=@proton.me
link: https://lore.kernel.org/linux-block/cY_d09jiAMqYdV_coGDeeOQLepKwzaSiVmNCLwQqVimpCq9Eqys6X7rLBgS4asNzEFlT_USPwrZvFf75g7ysTSmVYLuNYolnDlm7IvpwtyQ=@proton.me/
---

# [PATCH] block/aix: bound %s reads of on-disk lvname.name fields

来源：[https://lore.kernel.org/linux-block/cY_d09jiAMqYdV_coGDeeOQLepKwzaSiVmNCLwQqVimpCq9Eqys6X7rLBgS4asNzEFlT_USPwrZvFf75g7ysTSmVYLuNYolnDlm7IvpwtyQ=@proton.me/](https://lore.kernel.org/linux-block/cY_d09jiAMqYdV_coGDeeOQLepKwzaSiVmNCLwQqVimpCq9Eqys6X7rLBgS4asNzEFlT_USPwrZvFf75g7ysTSmVYLuNYolnDlm7IvpwtyQ=@proton.me/)

```
The AIX LVM partition parser reads an array of 256 logical-volume
name records (struct lvname, 64 bytes each) directly from disk via
alloc_lvn(), with no guarantee that any entry is NUL-terminated --
the on-disk format reserves no terminator byte for this field.

Two call sites format an individual entry with a bare "%s" (no
precision):

  - seq_buf_printf(&state->pp_buf, " <%s>\n", n[lv_ix].name);
  - snprintf(tmp, sizeof(tmp), "%s", n[i].name);

In lib/vsprintf.c, string_nocheck() scans the source for a NUL byte
regardless of the destination buffer's remaining space -- only the
*write* is bounded by the destination, not the *read*. If the last
lvname slot (index 255, which sits flush against the end of the
16384-byte kmalloc allocation) contains no NUL within its 64 bytes,
both call sites walk past the end of the allocation looking for one.

Note that commit d43fdae7bac2 ("partitions/aix: append null character
to print data from disk") already attempted to fix this exact problem
for the snprintf() site, but copying through an intermediate
NUL-sized buffer does not help: the unbounded read still happens
during the copy itself, before truncation. The seq_buf_printf() site
lost its own (equally ineffective, but present) protection entirely
when converted from the original snprintf()+strlcat() pattern.

Fix both sites by giving the %s conversion an explicit precision of
sizeof(name), which actually bounds the number of bytes
string_nocheck() will read from the source, instead of relying on
the destination size.

Fixes: d43fdae7bac2 ("partitions/aix: append null character to print data f=
rom disk")
Fixes: c2d466b9fe19 ("block: partitions: Replace pp_buf with struct seq_buf=
")
Signed-off-by: Nicolas BINAND <nibi8z@proton.me>
---
Reproduced under CONFIG_KASAN=3Dy: a crafted AIX-labelled image with a
non-NUL-terminated name at logical-volume slot 255, attached via
losetup/LOOP_CONFIGURE, makes the kernel read past the kmalloc-16384
allocation into an adjacent freed page, reported by KASAN as a
use-after-free in string(). The same crafted image no longer
triggers any KASAN report after applying this fix.

 block/partitions/aix.c | 6 ++++--
 1 file changed, 4 insertions(+), 2 deletions(-)

diff --git a/block/partitions/aix.c b/block/partitions/aix.c
index b01b2c62162d..159f98129e79 100644
--- a/block/partitions/aix.c
+++ b/block/partitions/aix.c
@@ -272,7 +272,8 @@ int aix_partition(struct parsed_partitions *state)
 =09=09=09=09put_partition(state, lv_ix + 1,
 =09=09=09=09  (i + 1 - lp_ix) * pp_blocks_size + psn_part1,
 =09=09=09=09  lvip[lv_ix].pps_per_lv * pp_blocks_size);
-=09=09=09=09seq_buf_printf(&state->pp_buf, " <%s>\n",
+=09=09=09=09seq_buf_printf(&state->pp_buf, " <%.*s>\n",
+=09=09=09=09=09       (int)sizeof(n[lv_ix].name),
 =09=09=09=09=09       n[lv_ix].name);
 =09=09=09=09lvip[lv_ix].lv_is_contiguous =3D 1;
 =09=09=09=09ret =3D 1;
@@ -284,7 +285,8 @@ int aix_partition(struct parsed_partitions *state)
 =09=09=09if (lvip[i].pps_found && !lvip[i].lv_is_contiguous) {
 =09=09=09=09char tmp[sizeof(n[i].name) + 1]; // null char
=20
-=09=09=09=09snprintf(tmp, sizeof(tmp), "%s", n[i].name);
+=09=09=09=09snprintf(tmp, sizeof(tmp), "%.*s",
+=09=09=09=09=09 (int)sizeof(n[i].name), n[i].name);
 =09=09=09=09pr_warn("partition %s (%u pp's found) is "
 =09=09=09=09=09"not contiguous\n",
 =09=09=09=09=09tmp, lvip[i].pps_found);
--=20
2.56.1
```
