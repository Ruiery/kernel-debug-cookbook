---
title: [PATCH 0/6] ublk: make QUIESCE_DEV and STOP_DEV wait for the right requests
list: linux-block
message_id: cover.1797567835.git.tom.leiming@gmail.com
link: https://lore.kernel.org/linux-block/cover.1797567835.git.tom.leiming@gmail.com/
---

# [PATCH 0/6] ublk: make QUIESCE_DEV and STOP_DEV wait for the right requests

来源：[https://lore.kernel.org/linux-block/cover.1797567835.git.tom.leiming@gmail.com/](https://lore.kernel.org/linux-block/cover.1797567835.git.tom.leiming@gmail.com/)

```
Hi Jens,

QUIESCE_DEV cancels the io commands of ublk server with one scan, and
ublk_wait_for_idle_io() is meant to run before it. It never waits, so a
command which comes back after the scan is left pending, and the device
doesn't get QUIESCED. After b79225a8965f, Shao Mingyin found two more
of these cases [1].

Josef Bacik found that a FUA write waiting for its post-flush stays in
flight after ublk ends it: STOP_DEV of a recoverable device hangs for
ever, and QUIESCE_DEV fails with -EBUSY [2]. He also found that the
quiesce cancel can take away the commands of a new server.

- patch 1 pins ublk char device over the quiesce cancel, so it only
  meets the commands of the server it was issued for

- patch 2 marks a request complete before ending it, as
  blk_mq_complete_request() does, and makes STOP_DEV wait only for the
  requests in flight

- patch 3-4 make QUIESCE_DEV wait until no request is in flight, then
  cancel every command with one scan. The io path isn't touched.
  QUIESCE_DEV now needs ublk server to complete all the requests it
  owns within the timeout; one idle command per queue was enough before.

- patch 5-6 add selftests: test_recover_05 for the quiesce cases, and
  test_recover_06 from Josef's reproducer

The series is against for-7.5/block. All ublk selftests pass, and Josef's
reproducer passes 10/10 for STOP_DEV and QUIESCE_DEV. Without the
series, test_recover_06 hangs STOP_DEV.

[1] https://lore.kernel.org/linux-block/202612151506363504N2QOwB5zywEb4ibd879G@zte.com.cn/
[2] https://lore.kernel.org/linux-block/1797484374.ab37f673ca09@bacik.io/

Ming Lei (5):
  ublk: pin ublk char device over the quiesce cancel
  ublk: don't wait for a completed flush data request in STOP_DEV
  ublk: let the cancel helpers take a drained flag
  ublk: drain the requests owned by ublk server before quiesce cancels
  selftests: ublk: test STOP_DEV and QUIESCE_DEV with emulated FUA
    writes

Shao Mingyin (1):
  selftests: ublk: test that QUIESCE_DEV drains ublk server's requests

 drivers/block/ublk_drv.c                      | 132 +++--
 include/uapi/linux/ublk_cmd.h                 |  10 +-
 tools/testing/selftests/ublk/Makefile         |   2 +
 .../testing/selftests/ublk/test_recover_05.sh |  83 ++++
 .../testing/selftests/ublk/test_recover_06.sh | 116 +++++
 .../selftests/ublk/ublk_cancel_ready.c        | 462 +++++++++++++++++-
 6 files changed, 733 insertions(+), 72 deletions(-)
 create mode 100755 tools/testing/selftests/ublk/test_recover_05.sh
 create mode 100755 tools/testing/selftests/ublk/test_recover_06.sh


base-commit: e4e0c57b3ba9268862cf8feab23247bc02ef1f75
-- 
2.56.1
```
