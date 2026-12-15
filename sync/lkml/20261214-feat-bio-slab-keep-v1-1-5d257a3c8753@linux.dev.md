---
title: [PATCH] block: keep bio slab caches after their last bio_set exits
list: linux-block
message_id: 20261214-feat-bio-slab-keep-v1-1-5d257a3c8753@linux.dev
link: https://lore.kernel.org/linux-block/20261214-feat-bio-slab-keep-v1-1-5d257a3c8753@linux.dev/
---

# [PATCH] block: keep bio slab caches after their last bio_set exits

来源：[https://lore.kernel.org/linux-block/20261214-feat-bio-slab-keep-v1-1-5d257a3c8753@linux.dev/](https://lore.kernel.org/linux-block/20261214-feat-bio-slab-keep-v1-1-5d257a3c8753@linux.dev/)

```
bio_find_or_create_slab() shares one slab cache among all bio_sets with
the same bio size, and bio_put_slab() destroys the cache once the last
of them exits. dm sizes the front pad of its bio_sets from the per-bio
data of the targets in a table, so creating and removing a dm-delay or
snapshot device usually creates and destroys a bio slab cache of its
own.

The bio slab is SLAB_TYPESAFE_BY_RCU, and kmem_cache_destroy() runs
rcu_barrier() before tearing down any cache and again after shutting
down a SLAB_TYPESAFE_BY_RCU one. Removing such a dm device thus waits
for several RCU barriers, with bio_slab_lock held across them.

Leave the cache in bio_slabs when its reference count drops to zero, so
that the next bio_set of the same size reuses it. Only a few distinct
sizes are in use, each costing one empty cache.

On a 32-vCPU VM, booting each kernel three times alternately, median of
the per-boot medians of 21 create and remove cycles on a loop device,
range of the per-boot medians in parentheses:

  operation          before (ms)             after (ms)              change
  dm-delay           78.03 (77.86-78.61)     46.11 (44.04-47.17)       -41%
  LVM snapshot      296.50 (292.62-309.00)  265.80 (265.58-270.00)     -10%
  dm-linear          45.80 (43.12-45.81)     45.28 (43.77-47.94)        -1%

Signed-off-by: Qiliang Yuan <qiliang.yuan@linux.dev>
---
 block/bio.c | 10 +---------
 1 file changed, 1 insertion(+), 9 deletions(-)

diff --git a/block/bio.c b/block/bio.c
index 0bf72f7b9f4dc..8f1b583a2898b 100644
--- a/block/bio.c
+++ b/block/bio.c
@@ -154,15 +154,7 @@ static void bio_put_slab(struct bio_set *bs)
 	WARN_ON_ONCE(bslab->slab != bs->bio_slab);
 
 	WARN_ON(!bslab->slab_ref);
-
-	if (--bslab->slab_ref)
-		goto out;
-
-	xa_erase(&bio_slabs, slab_size);
-
-	kmem_cache_destroy(bslab->slab);
-	kfree(bslab);
-
+	bslab->slab_ref--;
 out:
 	mutex_unlock(&bio_slab_lock);
 }

---
base-commit: 0c2bc7e77f8a46125d6da37a048612fe7dd4be24
change-id: 20261214-feat-bio-slab-keep-3da66fae8c00

Best regards,
-- 
Qiliang Yuan <qiliang.yuan@linux.dev>
```
