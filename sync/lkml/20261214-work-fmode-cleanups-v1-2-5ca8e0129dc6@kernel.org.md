---
title: [PATCH 2/6] nfs: don't use FMODE_EXEC
list: linux-block
message_id: 20261214-work-fmode-cleanups-v1-2-5ca8e0129dc6@kernel.org
link: https://lore.kernel.org/linux-block/20261214-work-fmode-cleanups-v1-2-5ca8e0129dc6@kernel.org/
---

# [PATCH 2/6] nfs: don't use FMODE_EXEC

来源：[https://lore.kernel.org/linux-block/20261214-work-fmode-cleanups-v1-2-5ca8e0129dc6@kernel.org/](https://lore.kernel.org/linux-block/20261214-work-fmode-cleanups-v1-2-5ca8e0129dc6@kernel.org/)

```
FMODE_EXEC is never set in file->f_mode. The only place the bit is ever
raised is in the open flags as __FMODE_EXEC. NFS copies it from the open
flags into nfs_open_context->mode and tests it there. So NFS is the only
user of FMODE_EXEC as an fmode_t value and we can't reuse the bit for
something else as long as it does that.

Add NFS_FMODE_EXEC for nfs_open_context->mode. It uses the same value as
FMODE_EXEC so nothing changes. That includes the trace output. The trace
events that print nfs_open_context->mode use a new NFS specific helper
that knows about NFS_FMODE_EXEC and the generic helper doesn't print the
exec bit anymore as it's never set in f_mode.

No functional changes.

Signed-off-by: Christian Brauner (Amutable) <brauner@kernel.org>
---
 fs/nfs/internal.h        | 5 ++++-
 fs/nfs/nfs4proc.c        | 6 +++---
 fs/nfs/nfs4trace.h       | 2 +-
 fs/nfs/nfstrace.h        | 4 ++--
 include/linux/nfs_fs.h   | 2 ++
 include/trace/misc/fs.h  | 3 +--
 include/trace/misc/nfs.h | 7 +++++++
 7 files changed, 20 insertions(+), 9 deletions(-)

diff --git a/fs/nfs/internal.h b/fs/nfs/internal.h
index 5af6a032f145..a5fbae20b99d 100644
--- a/fs/nfs/internal.h
+++ b/fs/nfs/internal.h
@@ -46,7 +46,10 @@ static inline bool nfs_lookup_is_soft_revalidate(const struct dentry *dentry)
 
 static inline fmode_t flags_to_mode(int flags)
 {
-	fmode_t res = (__force fmode_t)flags & FMODE_EXEC;
+	fmode_t res = 0;
+
+	if (flags & __FMODE_EXEC)
+		res |= NFS_FMODE_EXEC;
 	if ((flags & O_ACCMODE) != O_WRONLY)
 		res |= FMODE_READ;
 	if ((flags & O_ACCMODE) != O_RDONLY)
diff --git a/fs/nfs/nfs4proc.c b/fs/nfs/nfs4proc.c
index 6759fa61b9b4..d9fd7abf2925 100644
--- a/fs/nfs/nfs4proc.c
+++ b/fs/nfs/nfs4proc.c
@@ -1292,14 +1292,14 @@ static bool nfs4_clear_cap_atomic_open_v1(struct nfs_server *server,
 
 static fmode_t _nfs4_ctx_to_accessmode(const struct nfs_open_context *ctx)
 {
-	 return ctx->mode & (FMODE_READ|FMODE_WRITE|FMODE_EXEC);
+	return ctx->mode & (FMODE_READ|FMODE_WRITE|NFS_FMODE_EXEC);
 }
 
 static fmode_t _nfs4_ctx_to_openmode(const struct nfs_open_context *ctx)
 {
 	fmode_t ret = ctx->mode & (FMODE_READ|FMODE_WRITE);
 
-	return (ctx->mode & FMODE_EXEC) ? FMODE_READ | ret : ret;
+	return (ctx->mode & NFS_FMODE_EXEC) ? FMODE_READ | ret : ret;
 }
 
 static u32
@@ -2702,7 +2702,7 @@ static int nfs4_opendata_access(const struct cred *cred,
 		return 0;
 
 	mask = 0;
-	if (fmode & FMODE_EXEC) {
+	if (fmode & NFS_FMODE_EXEC) {
 		/* ONLY check for exec rights */
 		if (S_ISDIR(state->inode->i_mode))
 			mask = NFS4_ACCESS_LOOKUP;
diff --git a/fs/nfs/nfs4trace.h b/fs/nfs/nfs4trace.h
index b5c89eeef2bc..9178fac2b2f4 100644
--- a/fs/nfs/nfs4trace.h
+++ b/fs/nfs/nfs4trace.h
@@ -617,7 +617,7 @@ DECLARE_EVENT_CLASS(nfs4_open_event,
 			 show_nfs4_status(__entry->error),
 			 __entry->flags,
 			 show_fs_fcntl_open_flags(__entry->flags),
-			 show_fs_fmode_flags(__entry->fmode),
+			 show_nfs_fmode_flags(__entry->fmode),
 			 MAJOR(__entry->dev), MINOR(__entry->dev),
 			 (unsigned long long)__entry->fileid,
 			 __entry->fhandle,
diff --git a/fs/nfs/nfstrace.h b/fs/nfs/nfstrace.h
index a32c76df72db..063c013cebfa 100644
--- a/fs/nfs/nfstrace.h
+++ b/fs/nfs/nfstrace.h
@@ -543,7 +543,7 @@ TRACE_EVENT(nfs_atomic_open_enter,
 			"flags=0x%lx (%s) fmode=%s name=%02x:%02x:%llu/%s",
 			__entry->flags,
 			show_fs_fcntl_open_flags(__entry->flags),
-			show_fs_fmode_flags(__entry->fmode),
+			show_nfs_fmode_flags(__entry->fmode),
 			MAJOR(__entry->dev), MINOR(__entry->dev),
 			(unsigned long long)__entry->dir,
 			__get_str(name)
@@ -584,7 +584,7 @@ TRACE_EVENT(nfs_atomic_open_exit,
 			-__entry->error, show_nfs_status(__entry->error),
 			__entry->flags,
 			show_fs_fcntl_open_flags(__entry->flags),
-			show_fs_fmode_flags(__entry->fmode),
+			show_nfs_fmode_flags(__entry->fmode),
 			MAJOR(__entry->dev), MINOR(__entry->dev),
 			(unsigned long long)__entry->dir,
 			__get_str(name)
diff --git a/include/linux/nfs_fs.h b/include/linux/nfs_fs.h
index d2c716322c6f..ea352d0c26b3 100644
--- a/include/linux/nfs_fs.h
+++ b/include/linux/nfs_fs.h
@@ -103,6 +103,8 @@ struct nfs_open_context {
 	struct rpc_cred __rcu *ll_cred;	/* low-level cred - use to check for expiry */
 	struct nfs4_state *state;
 	fmode_t mode;
+/* Opened by execve(); private to NFS, never set in file->f_mode */
+#define NFS_FMODE_EXEC		((__force fmode_t)(1 << 5))
 
 	int error;
 	unsigned long flags;
diff --git a/include/trace/misc/fs.h b/include/trace/misc/fs.h
index 7ead1c61f0cb..f6860b8a9a2a 100644
--- a/include/trace/misc/fs.h
+++ b/include/trace/misc/fs.h
@@ -43,8 +43,7 @@
 #define show_fs_fmode_flags(x) \
 	__print_flags(x, "|", \
 		__fmode_flag(READ), \
-		__fmode_flag(WRITE), \
-		__fmode_flag(EXEC))
+		__fmode_flag(WRITE))
 
 #ifdef CONFIG_64BIT
 #define show_fs_fcntl_cmd(x) \
diff --git a/include/trace/misc/nfs.h b/include/trace/misc/nfs.h
index 3146813fc4fe..aa0038a35910 100644
--- a/include/trace/misc/nfs.h
+++ b/include/trace/misc/nfs.h
@@ -359,6 +359,13 @@ TRACE_DEFINE_ENUM(IOMODE_ANY);
 		{ IOMODE_RW,			"RW" }, \
 		{ IOMODE_ANY,			"ANY" })
 
+/* nfs_open_context::mode */
+#define show_nfs_fmode_flags(x) \
+	__print_flags(x, "|", \
+		{ (__force unsigned long)FMODE_READ,		"READ" }, \
+		{ (__force unsigned long)FMODE_WRITE,		"WRITE" }, \
+		{ (__force unsigned long)NFS_FMODE_EXEC,	"EXEC" })
+
 #define show_nfs4_seq4_status(x) \
 	__print_flags(x, "|", \
 		{ SEQ4_STATUS_CB_PATH_DOWN,		"CB_PATH_DOWN" }, \

-- 
2.53.0
```
