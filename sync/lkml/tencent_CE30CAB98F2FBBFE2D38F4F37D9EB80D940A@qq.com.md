---
title: [PATCH] drbd: fix net_conf TOCTOU and use-after-free in maybe_pull_ahead()
list: linux-block
message_id: tencent_CE30CAB98F2FBBFE2D38F4F37D9EB80D940A@qq.com
link: https://lore.kernel.org/linux-block/tencent_CE30CAB98F2FBBFE2D38F4F37D9EB80D940A@qq.com/
---

# [PATCH] drbd: fix net_conf TOCTOU and use-after-free in maybe_pull_ahead()

来源：[https://lore.kernel.org/linux-block/tencent_CE30CAB98F2FBBFE2D38F4F37D9EB80D940A@qq.com/](https://lore.kernel.org/linux-block/tencent_CE30CAB98F2FBBFE2D38F4F37D9EB80D940A@qq.com/)

```
maybe_pull_ahead() obtains connection->net_conf via rcu_dereference(),
reads on_congestion, then drops the RCU read lock before continuing.
The remaining net_conf fields, cong_fill and cong_extents, are
dereferenced later, after get_ldev_if_state(), while nc is no longer
protected by RCU.

Configuration updates (drbd_nl_chg_net_opts_doit(),
drbd_nl_connect_doit(), receive_protocol(), receive_SyncParam() and
w_after_conn_state_ch()) replace connection->net_conf with
rcu_assign_pointer() and free the old object after the RCU grace period
(kvfree_rcu_mightsleep() or synchronize_rcu() + kfree()).  Once
maybe_pull_ahead() calls rcu_read_unlock(), that grace period can
complete and the old net_conf may be reclaimed before it is used again,
resulting in a slab-use-after-free.  Even without reclamation, the
congestion decision can mix fields from different net_conf versions.

There is also a check-then-use TOCTOU window: the congestion policy
checked via on_congestion, the thresholds used for the decision, and
the resulting state transition are not serialized against net_conf
replacement.  A concurrent configuration update can disable the
configured policy (for example, switching on_congestion to OC_BLOCK)
or change the thresholds after maybe_pull_ahead() has checked them,
yet the stale snapshot is still used to call start_new_tl_epoch() and
_drbd_set_state(C_AHEAD/C_DISCONNECTING).

Fix both issues:

- Snapshot on_congestion, cong_fill and cong_extents while still inside
  the RCU read-side critical section and use only those local copies
  afterwards.  This prevents any dereference of nc after
  rcu_read_unlock() and keeps all decision inputs consistent with a
  single net_conf version.

- Replace connection->net_conf under connection->resource->req_lock at
  all net_conf update sites.  maybe_pull_ahead() is called with req_lock
  held and keeps it until _drbd_set_state() has completed, so the
  configuration cannot change between the check and the action: a
  concurrent update either happens before this call sees the pointer or
  waits until the state transition is finished.  This closes the
  check-then-use window and makes the policy decision and state change
  atomic with respect to configuration updates.

The new lock order is existing mutexes -> req_lock; no code path takes
conf_update or data.mutex while holding req_lock.

Fixes: 607f25e56ee0 ("drbd: fix drbd epoch write count for ahead/behind mode")

Signed-off-by: Syh-Xiong <1850029304@qq.com>
---
 drivers/block/drbd/drbd_nl.c       |  4 ++++
 drivers/block/drbd/drbd_receiver.c |  4 ++++
 drivers/block/drbd/drbd_req.c      | 18 ++++++++++++------
 drivers/block/drbd/drbd_state.c    |  2 ++
 4 files changed, 22 insertions(+), 6 deletions(-)

diff --git a/drivers/block/drbd/drbd_nl.c b/drivers/block/drbd/drbd_nl.c
index 6f5d059394b3..88468615bf2a 100644
--- a/drivers/block/drbd/drbd_nl.c
+++ b/drivers/block/drbd/drbd_nl.c
@@ -2515,7 +2515,9 @@ int drbd_nl_chg_net_opts_doit(struct sk_buff *skb, struct genl_info *info)
 	if (retcode != NO_ERROR)
 		goto fail;
 
+	spin_lock_irq(&connection->resource->req_lock);
 	rcu_assign_pointer(connection->net_conf, new_net_conf);
+	spin_unlock_irq(&connection->resource->req_lock);
 
 	if (!rsr) {
 		crypto_free_shash(connection->csums_tfm);
@@ -2677,7 +2679,9 @@ int drbd_nl_connect_doit(struct sk_buff *skb, struct genl_info *info)
 		mutex_unlock(&adm_ctx->resource->conf_update);
 		goto fail;
 	}
+	spin_lock_irq(&connection->resource->req_lock);
 	rcu_assign_pointer(connection->net_conf, new_net_conf);
+	spin_unlock_irq(&connection->resource->req_lock);
 
 	conn_free_crypto(connection);
 	connection->cram_hmac_tfm = crypto.cram_hmac_tfm;
diff --git a/drivers/block/drbd/drbd_receiver.c b/drivers/block/drbd/drbd_receiver.c
index 3799b8dece37..b0291f321e64 100644
--- a/drivers/block/drbd/drbd_receiver.c
+++ b/drivers/block/drbd/drbd_receiver.c
@@ -3567,7 +3567,9 @@ static int receive_protocol(struct drbd_connection *connection, struct packet_in
 	new_net_conf->after_sb_2p = convert_after_sb(p_after_sb_2p);
 	new_net_conf->two_primaries = p_two_primaries;
 
+	spin_lock_irq(&connection->resource->req_lock);
 	rcu_assign_pointer(connection->net_conf, new_net_conf);
+	spin_unlock_irq(&connection->resource->req_lock);
 	mutex_unlock(&connection->resource->conf_update);
 	mutex_unlock(&connection->data.mutex);
 
@@ -3819,7 +3821,9 @@ static int receive_SyncParam(struct drbd_connection *connection, struct packet_i
 				peer_device->connection->csums_tfm = csums_tfm;
 				drbd_info(device, "using csums-alg: \"%s\"\n", p->csums_alg);
 			}
+			spin_lock_irq(&connection->resource->req_lock);
 			rcu_assign_pointer(connection->net_conf, new_net_conf);
+			spin_unlock_irq(&connection->resource->req_lock);
 		}
 	}
 
diff --git a/drivers/block/drbd/drbd_req.c b/drivers/block/drbd/drbd_req.c
index 70f75ef07945..327396bb8f9f 100644
--- a/drivers/block/drbd/drbd_req.c
+++ b/drivers/block/drbd/drbd_req.c
@@ -987,11 +987,17 @@ static void maybe_pull_ahead(struct drbd_device *device)
 	struct drbd_connection *connection = first_peer_device(device)->connection;
 	struct net_conf *nc;
 	bool congested = false;
-	enum drbd_on_congestion on_congestion;
+	enum drbd_on_congestion on_congestion = OC_BLOCK;
+	u32 cong_fill = 0;
+	u32 cong_extents = 0;
 
 	rcu_read_lock();
 	nc = rcu_dereference(connection->net_conf);
-	on_congestion = nc ? nc->on_congestion : OC_BLOCK;
+	if (nc) {
+		on_congestion = nc->on_congestion;
+		cong_fill = nc->cong_fill;
+		cong_extents = nc->cong_extents;
+	}
 	rcu_read_unlock();
 	if (on_congestion == OC_BLOCK ||
 	    connection->agreed_pro_version < 96)
@@ -1007,13 +1013,13 @@ static void maybe_pull_ahead(struct drbd_device *device)
 	if (!get_ldev_if_state(device, D_UP_TO_DATE))
 		return;
 
-	if (nc->cong_fill &&
-	    atomic_read(&device->ap_in_flight) >= nc->cong_fill) {
+	if (cong_fill &&
+	    atomic_read(&device->ap_in_flight) >= cong_fill) {
 		drbd_info(device, "Congestion-fill threshold reached\n");
 		congested = true;
 	}
 
-	if (device->act_log->used >= nc->cong_extents) {
+	if (device->act_log->used >= cong_extents) {
 		drbd_info(device, "Congestion-extents threshold reached\n");
 		congested = true;
 	}
@@ -1024,7 +1030,7 @@ static void maybe_pull_ahead(struct drbd_device *device)
 
 		if (on_congestion == OC_PULL_AHEAD)
 			_drbd_set_state(_NS(device, conn, C_AHEAD), 0, NULL);
-		else  /*nc->on_congestion == OC_DISCONNECT */
+		else  /*on_congestion == OC_DISCONNECT */
 			_drbd_set_state(_NS(device, conn, C_DISCONNECTING), 0, NULL);
 	}
 	put_ldev(device);
diff --git a/drivers/block/drbd/drbd_state.c b/drivers/block/drbd/drbd_state.c
index adcba7f1d8ea..e8ba447f593c 100644
--- a/drivers/block/drbd/drbd_state.c
+++ b/drivers/block/drbd/drbd_state.c
@@ -2076,7 +2076,9 @@ static int w_after_conn_state_ch(struct drbd_work *w, int unused)
 		old_conf = connection->net_conf;
 		connection->my_addr_len = 0;
 		connection->peer_addr_len = 0;
+		spin_lock_irq(&connection->resource->req_lock);
 		RCU_INIT_POINTER(connection->net_conf, NULL);
+		spin_unlock_irq(&connection->resource->req_lock);
 		conn_free_crypto(connection);
 		mutex_unlock(&connection->resource->conf_update);
 
-- 
2.34.1
```
