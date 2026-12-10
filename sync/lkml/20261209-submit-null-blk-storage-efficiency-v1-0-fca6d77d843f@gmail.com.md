---
title: [PATCH 0/2] null_blk: reduce work under the storage lock
list: linux-block
message_id: 20261209-submit-null-blk-storage-efficiency-v1-0-fca6d77d843f@gmail.com
link: https://lore.kernel.org/linux-block/20261209-submit-null-blk-storage-efficiency-v1-0-fca6d77d843f@gmail.com/
---

# [PATCH 0/2] null_blk: reduce work under the storage lock

来源：[https://lore.kernel.org/linux-block/20261209-submit-null-blk-storage-efficiency-v1-0-fca6d77d843f@gmail.com/](https://lore.kernel.org/linux-block/20261209-submit-null-blk-storage-efficiency-v1-0-fca6d77d843f@gmail.com/)

```
Memory-backed null_blk holds the storage lock while it walks holes
in sparse discards and repeatedly looks up the same backing page for
I/O with sub-page logical blocks.

The first patch walks populated radix-tree entries during uncached
discard. The second batches uncached I/O within each backing page.
Both keep the current lock and logical-block validity rules.

I ran six paired comparisons in a four-vCPU x86-64 KVM guest. With
512-byte logical blocks, a sparse 512 MiB discard containing six
occupied sectors took 0.63 ms instead of 3.18 ms, including blkdiscard
startup. A dense 16 MiB discard took 16% less time. With three 127 KiB
writers and a 4 KiB reader at saturation, the series increased write
IOPS by 87.6% and reduced read p99 latency by 38.5%. With 4 KiB logical
blocks, the median changes in warm write IOPS ranged from -2.6% to +0.8%.
In the 32 KiB mixed write test with a strided address layout, read p99
rose 6.4%. Duplicate control runs varied widely in that case.

I based these patches on for-7.5/block. Nilay Vaish's proposed XArray
conversion changes the backing-store API used by the first patch.
I can adapt the discard patch if that series lands first.

https://lore.kernel.org/linux-block/20261126212341.916839-1-nilayvaish@google.com/

---
OpenAI Codex assisted with coding and testing.

---
Peder Bergan (2):
      null_blk: skip holes when discarding uncached backing storage
      null_blk: batch uncached I/O within backing pages

 drivers/block/null_blk/main.c | 122 +++++++++++++++++++++++++++++++++++++++---
 1 file changed, 114 insertions(+), 8 deletions(-)
---
base-commit: c47a6596d8be8f6e79418d7fdd37510a1540cfa2
change-id: 20261209-submit-null-blk-storage-efficiency-ac72b5973ec5

Best regards,
--  
Peder Bergan <peder.bergan@gmail.com>
```
