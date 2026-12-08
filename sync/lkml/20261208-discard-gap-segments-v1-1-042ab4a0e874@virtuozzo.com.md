---
title: [PATCH] block: fix segment count of a gapped discard on a single-range queue
list: linux-block
message_id: 20261208-discard-gap-segments-v1-1-042ab4a0e874@virtuozzo.com
link: https://lore.kernel.org/linux-block/20261208-discard-gap-segments-v1-1-042ab4a0e874@virtuozzo.com/
---

# [PATCH] block: fix segment count of a gapped discard on a single-range queue

来源：[https://lore.kernel.org/linux-block/20261208-discard-gap-segments-v1-1-042ab4a0e874@virtuozzo.com/](https://lore.kernel.org/linux-block/20261208-discard-gap-segments-v1-1-042ab4a0e874@virtuozzo.com/)

```
blk_recalc_rq_segments() returns 1 for a discard or secure erase request
whenever the queue takes a single discard range. That is right for a
request merged on such a queue: there discard bios merge only when they
are contiguous.

A request-based dm device, such as dm-multipath, can move a request to
a queue with other limits. It inherits max_discard_segments from its
origin, so on nvme or virtio-blk discard bios with gaps merge into one
request.

A table reload installs new limits without freezing the queue, and the
request queued while the device was suspended is cloned onto the new
origin after resume. If that origin takes one range,
blk_insert_cloned_request() counts one segment and accepts the clone.

The origin then discards [blk_rq_pos(), blk_rq_pos() + blk_rq_sectors()):
blocks nobody asked to discard are lost, and the requested blocks past
blk_rq_pos() + blk_rq_sectors() are kept.

Count a new segment for every bio that does not start where the previous
one ended. A request that is not one contiguous range is then rejected by
blk_insert_cloned_request() with "over max segments limit" instead of
hitting the wrong blocks.

The rejection is BLK_STS_IOERR, which dm-multipath takes for a path
error, as it already does for a clone over max_sectors: it fails the path
and retries the request on the next one, which rejects it too. With
queue_if_no_path the request is retried every time the paths are
reinstated; without it, the discard fails with EIO, along with any other
I/O issued while no path is valid.

Fixes: 1e739730c5b9 ("block: optionally merge discontiguous discard bios into a single request")
Signed-off-by: Alexander Ivanov <alexander.ivanov@virtuozzo.com>
---
Reproduced on v7.4-rc6 in a VM: dm-multipath over an nvme-loop
namespace (max_discard_segments 256), mq-deadline on the dm device.
While the device is suspended, 16 io_uring discards of 64K at a 128K
stride merge into one request. The table is then reloaded onto a path
over loop (max_discard_segments 1) and the device is resumed.

Without the patch all 16 discards succeed, and loop discards [0, 1M):
the data in the gaps is lost, and the extents past 1M are kept. With
the patch the clone is rejected with "over max segments limit.
(16 > 1)" and the discards fail with EIO. Adjacent discards in the same
setup still merge into one request and reach loop.

I can post the reproducer if it helps.
---
 block/blk-merge.c | 18 +++++++++++-------
 1 file changed, 11 insertions(+), 7 deletions(-)

diff --git a/block/blk-merge.c b/block/blk-merge.c
index 501ddc01c449..6d21091ee9a7 100644
--- a/block/blk-merge.c
+++ b/block/blk-merge.c
@@ -548,15 +548,19 @@ unsigned int blk_recalc_rq_segments(struct request *rq)
 
 	switch (bio_op(rq->bio)) {
 	case REQ_OP_DISCARD:
-	case REQ_OP_SECURE_ERASE:
-		if (queue_max_discard_segments(rq->q) > 1) {
-			struct bio *bio = rq->bio;
-
-			for_each_bio(bio)
+	case REQ_OP_SECURE_ERASE: {
+		bool multi = queue_max_discard_segments(rq->q) > 1;
+		struct bio *bio = rq->bio;
+		sector_t end = bio_end_sector(bio);
+
+		nr_phys_segs = 1;
+		for (bio = bio->bi_next; bio; bio = bio->bi_next) {
+			if (multi || bio->bi_iter.bi_sector != end)
 				nr_phys_segs++;
-			return nr_phys_segs;
+			end = bio_end_sector(bio);
 		}
-		return 1;
+		return nr_phys_segs;
+	}
 	case REQ_OP_WRITE_ZEROES:
 		return 0;
 	default:

---
base-commit: 292ac9b693fa0ccb541abb54c60a8507507ce364
change-id: 20261207-discard-gap-segments-8d451b9a7bf3

Best regards,
--  
Alexander Ivanov <alexander.ivanov@virtuozzo.com>
```
