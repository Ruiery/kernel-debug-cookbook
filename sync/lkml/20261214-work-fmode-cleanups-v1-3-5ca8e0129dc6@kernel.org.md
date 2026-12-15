---
title: [PATCH 3/6] fs: free up FMODE_EXEC
list: linux-block
message_id: 20261214-work-fmode-cleanups-v1-3-5ca8e0129dc6@kernel.org
link: https://lore.kernel.org/linux-block/20261214-work-fmode-cleanups-v1-3-5ca8e0129dc6@kernel.org/
---

# [PATCH 3/6] fs: free up FMODE_EXEC

来源：[https://lore.kernel.org/linux-block/20261214-work-fmode-cleanups-v1-3-5ca8e0129dc6@kernel.org/](https://lore.kernel.org/linux-block/20261214-work-fmode-cleanups-v1-3-5ca8e0129dc6@kernel.org/)

```
FMODE_EXEC is never set in file->f_mode. OPEN_FMODE() only keeps the
access mode of the open flags so the bit never makes it from the open
flags into f_mode. execve() passes it as __FMODE_EXEC in the open flags
and that's where the LSMs, fsnotify and NFS test for it, in
file->f_flags.

Now that NFS doesn't use FMODE_EXEC anymore define __FMODE_EXEC as a
kernel internal open flag next to __O_REGULAR and free up FMODE_* bit 5.
__FMODE_EXEC keeps its value so nothing changes for the open flags and
fcntl_init() still makes sure that it doesn't alias an open flag.

No functional changes.

Signed-off-by: Christian Brauner (Amutable) <brauner@kernel.org>
---
 fs/notify/fanotify/fanotify_user.c |  2 +-
 include/linux/fcntl.h              | 11 +++++++++++
 include/linux/fs.h                 |  7 +++----
 include/uapi/asm-generic/fcntl.h   |  4 ++--
 security/apparmor/lsm.c            |  2 +-
 security/tomoyo/tomoyo.c           |  2 +-
 6 files changed, 19 insertions(+), 9 deletions(-)

diff --git a/fs/notify/fanotify/fanotify_user.c b/fs/notify/fanotify/fanotify_user.c
index 63c9759fc3b0..29be75b8660b 100644
--- a/fs/notify/fanotify/fanotify_user.c
+++ b/fs/notify/fanotify/fanotify_user.c
@@ -200,7 +200,7 @@ static void fanotify_perm_watchdog_group_add(struct fsnotify_group *group)
  *
  * Internal and external open flags are stored together in field f_flags of
  * struct file. Only external open flags shall be allowed in event_f_flags.
- * Internal flags like FMODE_EXEC shall be excluded.
+ * Internal flags like __FMODE_EXEC shall be excluded.
  */
 #define	FANOTIFY_INIT_ALL_EVENT_F_BITS				( \
 		O_ACCMODE	| O_APPEND	| O_NONBLOCK	| \
diff --git a/include/linux/fcntl.h b/include/linux/fcntl.h
index 204e16bbe263..ff0c3e04e1b3 100644
--- a/include/linux/fcntl.h
+++ b/include/linux/fcntl.h
@@ -16,6 +16,17 @@
 /* List of all valid flags for openat2(2)'s how->flags argument. */
 #define VALID_OPENAT2_FLAGS	(VALID_OPEN_FLAGS | OPENAT2_REGULAR)
 
+/*
+ * Kernel-internal open flag for files opened for execution by execve() and
+ * execveat(), including interpreters and AT_EXECVE_CHECK. It propagates
+ * through op->open_flag into f->f_flags where LSMs and fsnotify test it. It
+ * is never set in f->f_mode.
+ *
+ * Bit 5 is not claimed by any O_* flag on any architecture. fcntl_init()
+ * enforces that it never aliases an open-flag bit.
+ */
+#define __FMODE_EXEC		(1 << 5)
+
 /*
  * Kernel-internal carrier for OPENAT2_REGULAR. The UAPI bit lives in the
  * upper 32 bits of open_how::flags so open()/openat() cannot encode it.
diff --git a/include/linux/fs.h b/include/linux/fs.h
index 352fb2c31471..687c609b0086 100644
--- a/include/linux/fs.h
+++ b/include/linux/fs.h
@@ -115,8 +115,9 @@ typedef int (dio_iodone_t)(struct kiocb *iocb, loff_t offset,
 #define FMODE_PREAD		((__force fmode_t)(1 << 3))
 /* file can be accessed using pwrite */
 #define FMODE_PWRITE		((__force fmode_t)(1 << 4))
-/* File is opened for execution with sys_execve / sys_uselib */
-#define FMODE_EXEC		((__force fmode_t)(1 << 5))
+
+/* FMODE_* bit 5 */
+
 /* File writes are restricted (block device specific) */
 #define FMODE_WRITE_RESTRICTED	((__force fmode_t)(1 << 6))
 /* File supports atomic writes */
@@ -3689,8 +3690,6 @@ ssize_t simple_attr_write_signed(struct file *file, const char __user *buf,
 
 int __init list_bdev_fs_names(char *buf, size_t size);
 
-#define __FMODE_EXEC		((__force int) FMODE_EXEC)
-
 #define ACC_MODE(x) ("\004\002\006\006"[(x)&O_ACCMODE])
 #define OPEN_FMODE(flag) ((__force fmode_t)((flag + 1) & O_ACCMODE))
 
diff --git a/include/uapi/asm-generic/fcntl.h b/include/uapi/asm-generic/fcntl.h
index 883cfd7de2ef..b716764b2914 100644
--- a/include/uapi/asm-generic/fcntl.h
+++ b/include/uapi/asm-generic/fcntl.h
@@ -5,7 +5,7 @@
 #include <linux/types.h>
 
 /*
- * FMODE_EXEC is 0x20
+ * __FMODE_EXEC is 0x20
  * These cannot be used by userspace O_* until internal and external open
  * flags are split.
  * -Eric Paris
@@ -22,7 +22,7 @@
 /* (1 << 2) must not be used -- it collides with flags on alpha, sparc */
 /* (1 << 3) must not be used -- it collides with flags on alpha, mips, parisc, sparc */
 /* (1 << 4) must not be used -- it collides with flags on mips */
-/* (1 << 5) is free */
+/* (1 << 5) must not be used -- it is the kernel-internal __FMODE_EXEC */
 #ifndef O_CREAT
 #define O_CREAT		(1 << 6)	/* not fcntl */
 #endif
diff --git a/security/apparmor/lsm.c b/security/apparmor/lsm.c
index c5f4abc4eab8..b9c526dcd9af 100644
--- a/security/apparmor/lsm.c
+++ b/security/apparmor/lsm.c
@@ -477,7 +477,7 @@ static int apparmor_file_open(struct file *file)
 	 * implicit read and executable mmap which are required to
 	 * actually execute the image.
 	 *
-	 * Illogically, FMODE_EXEC is in f_flags, not f_mode.
+	 * Illogically, __FMODE_EXEC is in f_flags, not f_mode.
 	 */
 	if (file->f_flags & __FMODE_EXEC) {
 		fctx->allow = MAY_EXEC | MAY_READ | AA_EXEC_MMAP;
diff --git a/security/tomoyo/tomoyo.c b/security/tomoyo/tomoyo.c
index c66e02ed8ee3..6453669bdd7e 100644
--- a/security/tomoyo/tomoyo.c
+++ b/security/tomoyo/tomoyo.c
@@ -328,7 +328,7 @@ static int tomoyo_file_fcntl(struct file *file, unsigned int cmd,
 static int tomoyo_file_open(struct file *f)
 {
 	/* Don't check read permission here if called from execve(). */
-	/* Illogically, FMODE_EXEC is in f_flags, not f_mode. */
+	/* Illogically, __FMODE_EXEC is in f_flags, not f_mode. */
 	if (f->f_flags & __FMODE_EXEC)
 		return 0;
 	return tomoyo_check_open_permission(tomoyo_domain(), &f->f_path,

-- 
2.53.0
```
