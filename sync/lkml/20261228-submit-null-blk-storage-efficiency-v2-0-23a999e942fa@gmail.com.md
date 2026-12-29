---
title: [PATCH v2 0/2] null_blk: reduce work under the storage lock
list: linux-block
message_id: 20261228-submit-null-blk-storage-efficiency-v2-0-23a999e942fa@gmail.com
link: https://lore.kernel.org/linux-block/20261228-submit-null-blk-storage-efficiency-v2-0-23a999e942fa@gmail.com/
---

# [PATCH v2 0/2] null_blk: reduce work under the storage lock

来源：[https://lore.kernel.org/linux-block/20261228-submit-null-blk-storage-efficiency-v2-0-23a999e942fa@gmail.com/](https://lore.kernel.org/linux-block/20261228-submit-null-blk-storage-efficiency-v2-0-23a999e942fa@gmail.com/)

```
For uncached memory-backed devices with 512-byte logical blocks,
skip holes during discard and copy full backing pages in one go.

In ten paired runs, a sparse 512 MiB discard with six written
sectors took 0.61 ms instead of 3.47 ms, including blkdiscard
startup. A dense 16 MiB discard took 16% less time.

With three 127 KiB writers and a 4 KiB reader at saturation,
patch 2 raised write IOPS by 95% and cut read p99 by 41%
(median paired changes). Single-sector writes took 1.4% longer.
Results with 4 KiB logical blocks or caching varied across runs.

---
Changes in v2:
- Rebase on for-next after the XArray conversion and Chung-Wei
  Lan's fix for unaligned I/O.
- Use xa_for_each_range() for discard. Batch only aligned full
  pages and require all sectors to be valid on read.

I checked unaligned direct I/O, including flush and FUA, with
logical blocks from 512 bytes to 4 KiB.

Link to v1: https://lore.kernel.org/r/20261209-submit-null-blk-storage-efficiency-v1-0-fca6d77d843f@gmail.com

---
Peder Bergan (2):
      null_blk: skip holes in uncached discards
      null_blk: batch uncached I/O to full backing pages

 drivers/block/null_blk/main.c | 69 ++++++++++++++++++++++++++++++++++++-------
 1 file changed, 58 insertions(+), 11 deletions(-)
---
base-commit: 8671fbc7b872f0f1c7d3c450b58a0fd61b6c427c
change-id: 20261209-submit-null-blk-storage-efficiency-ac72b5973ec5

Best regards,
--  
Peder Bergan <peder.bergan@gmail.com>
```
