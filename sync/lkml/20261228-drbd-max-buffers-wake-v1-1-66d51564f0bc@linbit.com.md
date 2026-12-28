---
title: [PATCH] drbd: wake the receiver throttled at max-buffers when pages are freed
list: linux-block
message_id: 20261228-drbd-max-buffers-wake-v1-1-66d51564f0bc@linbit.com
link: https://lore.kernel.org/linux-block/20261228-drbd-max-buffers-wake-v1-1-66d51564f0bc@linbit.com/
---

# [PATCH] drbd: wake the receiver throttled at max-buffers when pages are freed

来源：[https://lore.kernel.org/linux-block/20261228-drbd-max-buffers-wake-v1-1-66d51564f0bc@linbit.com/](https://lore.kernel.org/linux-block/20261228-drbd-max-buffers-wake-v1-1-66d51564f0bc@linbit.com/)

```
From: Lars Ellenberg <lars.ellenberg@linbit.com>

When a device holds max-buffers pages of received data,
drbd_alloc_pages() sleeps a full 100 ms, even when local writes complete
and free their pages a millisecond later: nothing wakes it. On a
Secondary the receiver thread does the sleep, so replication throughput
is capped at about max-buffers pages per 100 ms, 80 MiB/s with the
default of 2048 and 4 KiB pages.

Fix this by waiting on a wait queue that drbd_free_pages() wakes when
pp_in_use drops below max-buffers. The wait still ends after 100 ms and
then allocates anyway, so max-buffers stays a soft limit.

Do not wait at all for read_for_csum(), which asks for a non-blocking
allocation: return NULL, and the checksum based resync retries later.
Until now it slept in the worker thread, which also sends the
application writes.

Fixes: d5dd409812ec ("drbd: Remove the open-coded page pool")
Cc: stable@vger.kernel.org # 6.17+
Signed-off-by: Lars Ellenberg <lars.ellenberg@linbit.com>
Signed-off-by: Christoph Böhmwalder <christoph.boehmwalder@linbit.com>
---
 drivers/block/drbd/drbd_int.h      |  1 +
 drivers/block/drbd/drbd_main.c     |  1 +
 drivers/block/drbd/drbd_receiver.c | 31 ++++++++++++++-----------------
 3 files changed, 16 insertions(+), 17 deletions(-)

diff --git a/drivers/block/drbd/drbd_int.h b/drivers/block/drbd/drbd_int.h
index 20899a0d7e45..5a8958fdb5b1 100644
--- a/drivers/block/drbd/drbd_int.h
+++ b/drivers/block/drbd/drbd_int.h
@@ -902,6 +902,7 @@ struct drbd_device {
 
 	struct list_head resync_reads;
 	atomic_t pp_in_use;		/* allocated from page pool */
+	wait_queue_head_t pp_wait;	/* pp_in_use dropped below max-buffers */
 	atomic_t pp_in_use_by_net;	/* sendpage()d, still referenced by tcp */
 	wait_queue_head_t ee_wait;
 	struct drbd_md_io md_io;
diff --git a/drivers/block/drbd/drbd_main.c b/drivers/block/drbd/drbd_main.c
index 38026d38aa38..22eca5bc214c 100644
--- a/drivers/block/drbd/drbd_main.c
+++ b/drivers/block/drbd/drbd_main.c
@@ -1974,6 +1974,7 @@ void drbd_init_set_defaults(struct drbd_device *device)
 	init_waitqueue_head(&device->misc_wait);
 	init_waitqueue_head(&device->state_wait);
 	init_waitqueue_head(&device->ee_wait);
+	init_waitqueue_head(&device->pp_wait);
 	init_waitqueue_head(&device->al_wait);
 	init_waitqueue_head(&device->seq_wait);
 
diff --git a/drivers/block/drbd/drbd_receiver.c b/drivers/block/drbd/drbd_receiver.c
index 4869434dc73a..203fda71f03e 100644
--- a/drivers/block/drbd/drbd_receiver.c
+++ b/drivers/block/drbd/drbd_receiver.c
@@ -85,17 +85,14 @@ static struct page *__drbd_alloc_pages(unsigned int number)
 }
 
 /**
- * drbd_alloc_pages() - Returns @number pages, retries forever (or until signalled)
+ * drbd_alloc_pages() - Returns @number pages
  * @peer_device:	DRBD device.
  * @number:		number of pages requested
- * @retry:		whether to retry, if not enough pages are available right now
- *
- * Tries to allocate number pages, first from our own page pool, then from
- * the kernel.
- * Possibly retry until DRBD frees sufficient pages somewhere else.
+ * @may_wait:		whether to wait while at or above max-buffers
  *
  * If this allocation would exceed the max_buffers setting, we throttle
- * allocation (schedule_timeout) to give the system some room to breathe.
+ * allocation: wait until pages are freed, for at most 100 ms, to give the
+ * system some room to breathe. A caller that may not wait gets NULL instead.
  *
  * We do not use max-buffers as hard limit, because it could lead to
  * congestion and further to a distributed deadlock during online-verify or
@@ -105,20 +102,18 @@ static struct page *__drbd_alloc_pages(unsigned int number)
  * Returns a page chain linked via page->private.
  */
 struct page *drbd_alloc_pages(struct drbd_peer_device *peer_device, unsigned int number,
-			      bool retry)
+			      bool may_wait)
 {
 	struct drbd_device *device = peer_device->device;
 	struct page *page;
-	struct net_conf *nc;
-	unsigned int mxb;
 
-	rcu_read_lock();
-	nc = rcu_dereference(peer_device->connection->net_conf);
-	mxb = nc ? nc->max_buffers : 1000000;
-	rcu_read_unlock();
-
-	if (atomic_read(&device->pp_in_use) >= mxb)
-		schedule_timeout_interruptible(HZ / 10);
+	if (may_wait)
+		wait_event_interruptible_timeout(device->pp_wait,
+						 atomic_read(&device->pp_in_use) <
+						 drbd_get_max_buffers(device),
+						 HZ / 10);
+	else if (atomic_read(&device->pp_in_use) >= drbd_get_max_buffers(device))
+		return NULL;
 	page = __drbd_alloc_pages(number);
 
 	if (page)
@@ -149,6 +144,8 @@ static void drbd_free_pages(struct drbd_device *device, struct page *page)
 	i = atomic_sub_return(i, &device->pp_in_use);
 	if (i < 0)
 		drbd_warn(device, "ASSERTION FAILED: pp_in_use: %d < 0\n", i);
+	if (wq_has_sleeper(&device->pp_wait) && i < drbd_get_max_buffers(device))
+		wake_up(&device->pp_wait);
 }
 
 /*

---
base-commit: b4157e095cd34c055d821541deaec9dab2d71209
change-id: 20261228-drbd-max-buffers-wake-94765baf877d

Best regards,
-- 
Christoph Böhmwalder <christoph.boehmwalder@linbit.com>
```
