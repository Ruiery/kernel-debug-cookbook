---
title: [PATCH next] drbd: fix peer_device conf and rs_plan_s memory leak in drbd_create_device()
list: linux-block
message_id: CADCevRaGbVn6W6vqJAyKxzOa9mFUw73bVSSYV7vkYwnb4dEr2Q@mail.gmail.com
link: https://lore.kernel.org/linux-block/CADCevRaGbVn6W6vqJAyKxzOa9mFUw73bVSSYV7vkYwnb4dEr2Q@mail.gmail.com/
---

# [PATCH next] drbd: fix peer_device conf and rs_plan_s memory leak in drbd_create_device()

来源：[https://lore.kernel.org/linux-block/CADCevRaGbVn6W6vqJAyKxzOa9mFUw73bVSSYV7vkYwnb4dEr2Q@mail.gmail.com/](https://lore.kernel.org/linux-block/CADCevRaGbVn6W6vqJAyKxzOa9mFUw73bVSSYV7vkYwnb4dEr2Q@mail.gmail.com/)

```
In drbd_create_device(), create_peer_device() allocates a default
peer_device->conf (32 bytes) and peer_device->rs_plan_s (128 bytes via
adjust_resync_fifo()) inside drbd_create_peer_device_default_config().

However, if a subsequent step in drbd_create_device() fails (for example
idr_alloc(&resource->devices, ...) returning -ENOSPC when a duplicate
volume number is requested with a new minor, or
idr_alloc(&connection->peer_devices, ...) failing), both the
out_remove_peer_device and out_no_peer_device rollback paths directly
call kfree(peer_device) instead of free_peer_device(), leaking both
peer_device->conf and peer_device->rs_plan_s:

  BUG: memory leak
  unreferenced object 0xff11000028301dc0 (size 32):
    comm "repro_drbd2_lea", pid 9396, jiffies 4294950542
    backtrace:
      __kmalloc_cache_noprof+0x55a/0x720
      drbd_create_peer_device_default_config+0x45/0x110
drivers/block/drbd/drbd_nl.c:4822
      create_peer_device+0x24a/0xa20 drivers/block/drbd/drbd_main.c:4363
      drbd_create_device+0x14b8/0x3410 drivers/block/drbd/drbd_main.c:4569
      drbd_adm_new_minor+0x451/0x8b0 drivers/block/drbd/drbd_nl.c:8192
      drbd2_do+0x63/0x230 drivers/block/drbd/drbd_nl_drbd2.c:1967

  unreferenced object 0xff11000039011d00 (size 128):
    comm "repro_drbd2_lea", pid 9396, jiffies 4294950542
    backtrace:
      __kmalloc_noprof+0x5aa/0x850
      fifo_alloc+0x22/0xf0
      adjust_resync_fifo.isra.0+0xc4/0x680
      drbd_create_peer_device_default_config+0x95/0x110
      create_peer_device+0x24a/0xa20
      drbd_create_device+0x14b8/0x3410

Additionally, in drbd_create_peer_device_default_config(), if
adjust_resync_fifo() fails, the freshly allocated conf is returned
without being freed.

Use the existing free_peer_device() helper in both rollback paths of
drbd_create_device(), and free conf on error in
drbd_create_peer_device_default_config().

Tested on linux-next (next-20261211), corresponding to the DRBD 9 rework
series ("[PATCH v6 15/21] drbd: rework module core for DRBD 9 transport
and multi-peer", Message-ID:
20261211175147.688458-16-christoph.boehmwalder@linbit.com).

Signed-off-by: Yuyan Dang <dangyuyan0427@gmail.com>
---
Reproduction & Verification Notes:
  1. Create a resource via DRBD2_CMD_RESOURCE_NEW ("r0", node_id=0).
  2. Create a connection via DRBD2_CMD_CONNECTION_NEW ("r0", peer_node_id=1).
  3. Create a device via DRBD2_CMD_DEVICE_NEW ("r0", volume=0, minor=0).
  4. Request a duplicate volume with a new minor via
     DRBD2_CMD_DEVICE_NEW ("r0", volume=0, minor=1), which bypasses
     pre_doit and fails at idr_alloc(&resource->devices, ...) with -ENOSPC.
  5. Tear down the resource via DRBD2_CMD_RESOURCE_DOWN ("r0") and run
     kmemleak scan.

  Before patch: kmemleak reports unreferenced 32-byte (peer_device->conf)
  and 128-byte (peer_device->rs_plan_s) objects on every failed call.
  After patch: kmemleak reports 0 leaks under the exact same reproducer.

 drivers/block/drbd/drbd_main.c | 4 ++--
 drivers/block/drbd/drbd_nl.c   | 4 +++-
 2 files changed, 5 insertions(+), 3 deletions(-)

diff --git a/drivers/block/drbd/drbd_main.c b/drivers/block/drbd/drbd_main.c
index e5fb543c3..090ef0148 100644
--- a/drivers/block/drbd/drbd_main.c
+++ b/drivers/block/drbd/drbd_main.c
@@ -4662,7 +4662,7 @@ enum drbd_ret_code drbd_create_device(struct
drbd_adm_ctx *adm_ctx, unsigned int

  idr_remove(&connection->peer_devices, device->vnr);
  list_del(&peer_device->peer_devices);
- kfree(peer_device);
+ free_peer_device(peer_device);
  kref_put(&connection->kref, drbd_destroy_connection);
  }
  idr_remove(&resource->devices, vnr);
@@ -4679,7 +4679,7 @@ enum drbd_ret_code drbd_create_device(struct
drbd_adm_ctx *adm_ctx, unsigned int
 out_no_peer_device:
  list_for_each_entry_safe(peer_device, tmp_peer_device,
&peer_devices, peer_devices) {
  list_del(&peer_device->peer_devices);
- kfree(peer_device);
+ free_peer_device(peer_device);
  }

  __free_page(device->md_io.page);
diff --git a/drivers/block/drbd/drbd_nl.c b/drivers/block/drbd/drbd_nl.c
index 1e879a3f7..9db0e9f9d 100644
--- a/drivers/block/drbd/drbd_nl.c
+++ b/drivers/block/drbd/drbd_nl.c
@@ -4825,8 +4825,10 @@ int
drbd_create_peer_device_default_config(struct drbd_peer_device
*peer_device)

  drbd_set_peer_device_conf_defaults(conf);
  err = adjust_resync_fifo(peer_device, conf, NULL);
- if (err)
+ if (err) {
+ kfree(conf);
  return err;
+ }

  RCU_INIT_POINTER(peer_device->conf, conf);

-- 
2.47.0
```
