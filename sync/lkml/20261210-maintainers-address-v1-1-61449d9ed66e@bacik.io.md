---
title: [PATCH] MAINTAINERS: update my email address
list: linux-block
message_id: 20261210-maintainers-address-v1-1-61449d9ed66e@bacik.io
link: https://lore.kernel.org/linux-block/20261210-maintainers-address-v1-1-61449d9ed66e@bacik.io/
---

# [PATCH] MAINTAINERS: update my email address

来源：[https://lore.kernel.org/linux-block/20261210-maintainers-address-v1-1-61449d9ed66e@bacik.io/](https://lore.kernel.org/linux-block/20261210-maintainers-address-v1-1-61449d9ed66e@bacik.io/)

```
I use josef@bacik.io for upstream work now.  Change the entries for NBD and
the block I/O controller, and map my old addresses to it.

Signed-off-by: Josef Bacik <josef@bacik.io>
---
 .mailmap    | 6 ++++++
 MAINTAINERS | 4 ++--
 2 files changed, 8 insertions(+), 2 deletions(-)

diff --git a/.mailmap b/.mailmap
index 21af998382714..29eae1bfe0a4d 100644
--- a/.mailmap
+++ b/.mailmap
@@ -497,6 +497,12 @@ Jonas Gorski <jonas.gorski@gmail.com> <jogo@openwrt.org>
 Jonathan Cameron <jic23@kernel.org> <jonathan.cameron@huawei.com>
 Jordan Crouse <jordan@cosmicpenguin.net> <jcrouse@codeaurora.org>
 Jorge Ramirez-Ortiz <jorge.ramirez@oss.qualcomm.com> <jorge.ramirez-ortiz@linaro.org>
+Josef Bacik <josef@bacik.io> <jbacik@fb.com>
+Josef Bacik <josef@bacik.io> <jbacik@fusionio.com>
+Josef Bacik <josef@bacik.io> <jbacik@redhat.com>
+Josef Bacik <josef@bacik.io> <josef@redhat.com>
+Josef Bacik <josef@bacik.io> <josef@toxicpanda.com>
+Josef Bacik <josef@bacik.io> <jwhiter@redhat.com>
 <josh@joshtriplett.org> <josh@freedesktop.org>
 <josh@joshtriplett.org> <josh@kernel.org>
 <josh@joshtriplett.org> <josht@linux.vnet.ibm.com>
diff --git a/MAINTAINERS b/MAINTAINERS
index 9b8568961409c..aef65a6740ef7 100644
--- a/MAINTAINERS
+++ b/MAINTAINERS
@@ -6822,7 +6822,7 @@ F:	tools/testing/selftests/cgroup/
 
 CONTROL GROUP - BLOCK IO CONTROLLER (BLKIO)
 M:	Tejun Heo <tj@kernel.org>
-M:	Josef Bacik <josef@toxicpanda.com>
+M:	Josef Bacik <josef@bacik.io>
 M:	Jens Axboe <axboe@kernel.dk>
 L:	cgroups@vger.kernel.org
 L:	linux-block@vger.kernel.org
@@ -19370,7 +19370,7 @@ S:	Odd Fixes
 F:	drivers/net/ethernet/netronome/
 
 NETWORK BLOCK DEVICE (NBD)
-M:	Josef Bacik <josef@toxicpanda.com>
+M:	Josef Bacik <josef@bacik.io>
 L:	linux-block@vger.kernel.org
 L:	nbd@other.debian.org
 S:	Maintained
```
