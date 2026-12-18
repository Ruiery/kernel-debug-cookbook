---
title: [PATCH v5] nbd: drop stale partitions on NBD_CLEAR_SOCK
list: linux-block
message_id: 20261217-b4-loop-nbd-stale-partitions-v5-1-705fe1209499@amutable.com
link: https://lore.kernel.org/linux-block/20261217-b4-loop-nbd-stale-partitions-v5-1-705fe1209499@amutable.com/
---

# [PATCH v5] nbd: drop stale partitions on NBD_CLEAR_SOCK

来源：[https://lore.kernel.org/linux-block/20261217-b4-loop-nbd-stale-partitions-v5-1-705fe1209499@amutable.com/](https://lore.kernel.org/linux-block/20261217-b4-loop-nbd-stale-partitions-v5-1-705fe1209499@amutable.com/)

```
Commit 267ec4d7223a ("loop: fix partition scan race between udev and
loop_reread_partitions()") stopped disk_force_media_change() from
setting GD_NEED_PART_SCAN. Besides requesting a rescan, that bit was what
removed stale partitions on the next open, as bdev_disk_changed() drops
all partitions before it consults disk_has_partscan().

nbd_clear_sock_ioctl() relied on that. It zeroes the capacity through
nbd_bdev_reset(), but no longer sets GD_NEED_PART_SCAN. With a nonzero
max_part this doesn't matter, as nbd_open() sets the bit for a
disconnected device and the next open drops the partitions. With
max_part=0 nothing sets it, so the partitions of the disconnected device
are never removed, even though nbd does not set GENHD_FL_NO_PART and
partitions can therefore still be added with BLKPG.

Set GD_NEED_PART_SCAN in nbd_clear_sock_ioctl() so the partitions are
dropped on the next open. Calling bdev_disk_changed() directly is not an
option as it needs open_mutex. nbd_open() acquires config_lock under
open_mutex, and nbd_clear_sock_ioctl() runs with config_lock held.
Taking open_mutex in nbd_clear_sock_ioctl() would invert that lock order.

Fixes: 267ec4d7223a ("loop: fix partition scan race between udev and loop_reread_partitions()")
Cc: stable@vger.kernel.org
Reviewed-by: Christian Brauner (Amutable) <brauner@kernel.org>
Reviewed-by: Bart Van Assche <bvanassche@acm.org>
Tested-by: Shin'ichiro Kawasaki <shinichiro.kawasaki@wdc.com>
Acked-by: Josef Bacik <josef@bacik.io>
Signed-off-by: Daan De Meyer <daan@amutable.com>
---
Commit c4f4c0fc551c ("loop: remove manually added partitions on detach")
fixed the same partition leak for loop detach after it was reported as loop
devices picking up partition devices from a previously built image:

  https://bugs.debian.org/1141434

A regression test has been submitted to blktests:

  https://github.com/linux-blktests/blktests/pull/260
---
Changes in v5:
- Drop the loop patch. LOOP_CHANGE_FD is removed in linux-next by
  d4fabede1da0 ("loop: remove support for swapping loop fds").
- nbd: Fix the commit message. With a nonzero max_part, nbd_open() already
  drops the stale partitions on the next open. Only max_part=0 leaks them
  (Josef Bacik).
- Link to v4: https://patch.msgid.link/20261023-b4-loop-nbd-stale-partitions-v4-0-2baf05e4b2cb@amutable.com

Changes in v4:
- nbd: Fix the lock order described in the comment and commit message.
  nbd_open() takes config_lock under open_mutex, not the other way
  around.
- No functional change, so the review and test tags from v3 were carried
  over.
- Link to v3: https://patch.msgid.link/20261022-b4-loop-nbd-stale-partitions-v3-0-7c58ecab69c8@amutable.com

Changes in v3:
- Rebase onto current mainline.
- No functional changes.
- Link to v2: https://patch.msgid.link/20260824-b4-loop-nbd-stale-partitions-v2-0-9815a577cebd@amutable.com

Changes in v2:
- Rewrap the comments added by both patches so they fit in 80 columns
  (Christoph Hellwig).
- No functional change, so the review and test tags from v1 were carried
  over.
- Link to v1: https://patch.msgid.link/20260806-b4-loop-nbd-stale-partitions-v1-0-67bb75a8d7be@amutable.com
---
 drivers/block/nbd.c | 9 +++++++++
 1 file changed, 9 insertions(+)

diff --git a/drivers/block/nbd.c b/drivers/block/nbd.c
index ffce519bf008..322dbd16dc93 100644
--- a/drivers/block/nbd.c
+++ b/drivers/block/nbd.c
@@ -1616,6 +1616,15 @@ static void nbd_clear_sock_ioctl(struct nbd_device *nbd)
 	nbd_clear_sock(nbd);
 	disk_force_media_change(nbd->disk);
 	nbd_bdev_reset(nbd);
+	/*
+	 * Drop the partitions of the disconnected device on the next open.
+	 * They can exist even with max_part zero as they may have been added
+	 * manually with BLKPG. Dropping them here would need open_mutex.
+	 * nbd_open() acquires config_lock under open_mutex, and we hold
+	 * config_lock here. Taking open_mutex here can deadlock against
+	 * nbd_open().
+	 */
+	set_bit(GD_NEED_PART_SCAN, &nbd->disk->state);
 	if (test_and_clear_bit(NBD_RT_HAS_CONFIG_REF,
 			       &nbd->config->runtime_flags))
 		nbd_config_put(nbd);

---
base-commit: 7be4bc52fd9e0e55dc9a2e0232b89427d2c4b614
change-id: 20260806-b4-loop-nbd-stale-partitions-2d10ede71a2a

Best regards,
--  
Daan De Meyer <daan@amutable.com>
```
