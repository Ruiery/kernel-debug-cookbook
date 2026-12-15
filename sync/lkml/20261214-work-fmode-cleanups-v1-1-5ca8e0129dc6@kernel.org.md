---
title: [PATCH 1/6] fs: update outdated struct file comments
list: linux-block
message_id: 20261214-work-fmode-cleanups-v1-1-5ca8e0129dc6@kernel.org
link: https://lore.kernel.org/linux-block/20261214-work-fmode-cleanups-v1-1-5ca8e0129dc6@kernel.org/
---

# [PATCH 1/6] fs: update outdated struct file comments

来源：[https://lore.kernel.org/linux-block/20261214-work-fmode-cleanups-v1-1-5ca8e0129dc6@kernel.org/](https://lore.kernel.org/linux-block/20261214-work-fmode-cleanups-v1-1-5ca8e0129dc6@kernel.org/)

```
The comments marking the cachelines in struct file are outdated. Commit
11068e0b64cb ("fs: remove f_version") shrunk struct file to 184 bytes
and commit 25500ba7e77c ("locking/mutex: Remove the list_head from
struct mutex") shrunk f_pos_lock by another 8 bytes. So f_wb_err and
f_sb_err are in cacheline 1 now and struct file ends at 176 bytes, not
at 192 bytes.

While at it, add a comment for FMODE_* bits 30 and 31. Commit
210a03c9d51a ("fs: claw back a few FMODE_* bits") freed them up but
didn't add a comment for them. So it looks like bit 8 is the only free
bit left.

No functional changes.

Signed-off-by: Christian Brauner (Amutable) <brauner@kernel.org>
---
 include/linux/fs.h | 6 ++++--
 1 file changed, 4 insertions(+), 2 deletions(-)

diff --git a/include/linux/fs.h b/include/linux/fs.h
index 0b638cb096e5..352fb2c31471 100644
--- a/include/linux/fs.h
+++ b/include/linux/fs.h
@@ -190,6 +190,8 @@ typedef int (dio_iodone_t)(struct kiocb *iocb, loff_t offset,
 /* File does not contribute to nr_files count */
 #define FMODE_NOACCOUNT		((__force fmode_t)(1 << 29))
 
+/* FMODE_* bits 30 to 31 */
+
 /*
  * The two FMODE_NONOTIFY* define which fsnotify events should not be generated
  * for an open file. These are the possible values of
@@ -1283,9 +1285,9 @@ struct file {
 #ifdef CONFIG_SECURITY
 	void				*f_security;
 #endif
-	/* --- cacheline 2 boundary (128 bytes) --- */
 	errseq_t			f_wb_err;
 	errseq_t			f_sb_err;
+	/* --- cacheline 2 boundary (128 bytes) --- */
 #ifdef CONFIG_EPOLL
 	struct hlist_head		*f_ep;
 #endif
@@ -1296,7 +1298,7 @@ struct file {
 		freeptr_t		f_freeptr;
 	};
 	file_ref_t			f_ref;
-	/* --- cacheline 3 boundary (192 bytes) --- */
+	/* --- 176 bytes, 16 bytes left before cacheline 3 (192 bytes) --- */
 } __randomize_layout
   __attribute__((aligned(4)));	/* lest something weird decides that 2 is OK */
 

-- 
2.53.0
```
