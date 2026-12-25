---
title: [PATCH blktests v2] nvme/085: test a file namespace on overlayfs
list: linux-block
message_id: 20261225-blktests-nvme-085-v2-1-zwwe1f@gmail.com
link: https://lore.kernel.org/linux-block/20261225-blktests-nvme-085-v2-1-zwwe1f@gmail.com/
---

# [PATCH blktests v2] nvme/085: test a file namespace on overlayfs

来源：[https://lore.kernel.org/linux-block/20261225-blktests-nvme-085-v2-1-zwwe1f@gmail.com/](https://lore.kernel.org/linux-block/20261225-blktests-nvme-085-v2-1-zwwe1f@gmail.com/)

```
overlayfs leaves the i_blkbits of its inodes at 0.  A target that takes
the block size of a file namespace from the inode reports an LBA data
size of 0 for a file on overlayfs, and the host hides the namespace:

  nvme nvme0: invalid LBA data size 0, skipping namespace

Back a namespace with a file on overlayfs and check that the host shows
it, with the size of the file and a logical block size of st_blksize,
capped at 4k.  The kernel fix is "nvmet: use vfs_getattr_nosec() for the
size and block size of file-ns".

Tested-by: Soumyadip Saha <soumyadipsaha1990@gmail.com>
Signed-off-by: Chung-Wei Lan <zwwe1f@gmail.com>
---
Changes in v2:
- Use long options for mkdir, mount, truncate and stat (Shin'ichiro).
- Skip the test without CONFIG_TMPFS, stop when a mount or truncate
  fails, and unmount in a cleanup function too.  When v1 was
  interrupted, both mounts and its temporary directory stayed behind.
  Sashiko's review of v1 pointed these out.
- Rebase on master (bf3b597fb2a5).

What the test checks is the same as in v1, so Soumyadip's Tested-by is
kept.

v1: https://lore.kernel.org/r/20261221-blktests-nvme-085-v1-1-zwwe1f@gmail.com

Tested on arm64 in a virtme-ng guest with nvme-loop, on nvme-7.5
(aa83af9da4f6) without and with [1], each with native NVMe multipath
on and off (nvme_core.multipath), 20 runs each.  Without [1] every run
fails:

  the host hides the namespace
  logical block size 512, expected 4096
  size 0, expected 1073741824

Every run with [1] passes.  The guest has the coreutils of Ubuntu
26.04 (uutils); 3 runs per kernel with GNU coreutils end the same way.
A failing mount or truncate, or Ctrl-C while the host is connected,
leaves no mount, temporary directory, subsystem or controller behind.
make check is clean.

Keith's "nvme: test passthrough metadata with mixed memory data
vectors" [2] adds its test as nvme/084, so this one stays nvme/085.

Claude Code (Claude Opus 5.5 for v1, Opus 5.6 for v2, an AI coding
assistant) wrote this test and ran it.  I reviewed it.

[1] https://lore.kernel.org/r/20261221-nvmet-file-blksize-v3-1-zwwe1f@gmail.com
[2] https://lore.kernel.org/r/20261215171524.2631442-1-kbusch@meta.com

 tests/nvme/085     | 92 ++++++++++++++++++++++++++++++++++++++++++++++
 tests/nvme/085.out |  2 +
 2 files changed, 94 insertions(+)
 create mode 100755 tests/nvme/085
 create mode 100644 tests/nvme/085.out

diff --git a/tests/nvme/085 b/tests/nvme/085
new file mode 100755
index 0000000..8846193
--- /dev/null
+++ b/tests/nvme/085
@@ -0,0 +1,92 @@
+#!/bin/bash
+# SPDX-License-Identifier: GPL-3.0+
+# Copyright (C) 2026 Chung-Wei Lan
+#
+# Test a namespace backed by a file on overlayfs. overlayfs leaves the
+# i_blkbits of its inodes at 0, so a target that takes the block size from
+# the inode reports an LBA data size of 0 and the host hides the namespace.
+# The target has to ask the file system, with getattr, for the size and the
+# block size.
+#
+# Regression test for patch "nvmet: use vfs_getattr_nosec() for the size and
+# block size of file-ns".
+
+. tests/nvme/rc
+
+DESCRIPTION="test a file namespace on overlayfs"
+QUICK=1
+
+requires() {
+	_nvme_requires
+	_have_driver overlay
+	_have_kernel_option TMPFS
+	_require_nvme_trtype_is_fabrics
+	_require_kernel_nvme_target
+}
+
+set_conditions() {
+	_set_nvme_trtype "$@"
+}
+
+cleanup_nvmet_overlay() {
+	_cleanup_nvmet
+	umount --quiet "${TMPDIR}/ovl/merged" "${TMPDIR}/ovl/rw"
+}
+
+test() {
+	echo "Running ${TEST_NAME}"
+
+	_setup_nvmet
+
+	local dir="${TMPDIR}/ovl"
+	local file opts uuid ns bs lbs size fsize
+
+	# The layers get a tmpfs of their own: TMPDIR may be on a file system
+	# that overlayfs can't use as its upper layer.
+	mkdir --parents "${dir}/rw" "${dir}/merged"
+	_register_test_cleanup cleanup_nvmet_overlay
+	mount --types tmpfs tmpfs "${dir}/rw" || return 1
+	mkdir "${dir}/rw/lower" "${dir}/rw/upper" "${dir}/rw/work"
+	opts="lowerdir=${dir}/rw/lower,upperdir=${dir}/rw/upper"
+	opts+=",workdir=${dir}/rw/work"
+	mount --types overlay --options "${opts}" overlay "${dir}/merged" ||
+		return 1
+	file="${dir}/merged/img"
+	truncate --size="${NVME_IMG_SIZE}" "${file}" || return 1
+	fsize=$(stat --format=%s "${file}")
+
+	# The LBA data size follows st_blksize, capped at 4k.
+	bs=$(stat --format=%o "${file}")
+	if ((bs > 4096)); then
+		bs=4096
+	fi
+
+	# Add the namespace before connecting, so that the host finds it in its
+	# first scan. --no-wait-ns: a hidden namespace has no device node to
+	# wait for.
+	_nvmet_target_setup --blkdev none
+	uuid=$(_create_nvmet_ns --blkdev "${file}")
+	_nvme_connect_subsys --no-wait-ns
+
+	if _nvmf_wait_for_ns "${uuid}" created; then
+		ns=$(_find_nvme_ns "${uuid}")
+		if [[ "$(cat "/sys/block/${ns}/hidden")" != 0 ]]; then
+			echo "the host hides the namespace"
+		fi
+		lbs=$(cat "/sys/block/${ns}/queue/logical_block_size")
+		if ((lbs != bs)); then
+			echo "logical block size ${lbs}, expected ${bs}"
+		fi
+		size=$(($(cat "/sys/block/${ns}/size") * 512))
+		if ((size != fsize)); then
+			echo "size ${size}, expected ${fsize}"
+		fi
+	fi
+
+	_nvme_disconnect_subsys >> "${FULL}" 2>&1
+	_nvmet_target_cleanup
+
+	umount "${dir}/merged" "${dir}/rw"
+
+	echo "Test complete"
+}
diff --git a/tests/nvme/085.out b/tests/nvme/085.out
new file mode 100644
index 0000000..373fbd2
--- /dev/null
+++ b/tests/nvme/085.out
@@ -0,0 +1,2 @@
+Running nvme/085
+Test complete

base-commit: bf3b597fb2a5e600044e2e8bccfeac84e29406a2
-- 
2.53.0
```
