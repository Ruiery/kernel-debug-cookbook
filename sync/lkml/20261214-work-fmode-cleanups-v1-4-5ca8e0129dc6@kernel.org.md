---
title: [PATCH 4/6] block: move FMODE_HAS_METADATA to fop_flags
list: linux-block
message_id: 20261214-work-fmode-cleanups-v1-4-5ca8e0129dc6@kernel.org
link: https://lore.kernel.org/linux-block/20261214-work-fmode-cleanups-v1-4-5ca8e0129dc6@kernel.org/
---

# [PATCH 4/6] block: move FMODE_HAS_METADATA to fop_flags

来源：[https://lore.kernel.org/linux-block/20261214-work-fmode-cleanups-v1-4-5ca8e0129dc6@kernel.org/](https://lore.kernel.org/linux-block/20261214-work-fmode-cleanups-v1-4-5ca8e0129dc6@kernel.org/)

```
blkdev_open() raises FMODE_HAS_METADATA if the disk has an integrity
profile and io_uring checks it before it passes IOCB_HAS_METADATA and a
uio_meta down to ->read_iter() and ->write_iter(). What io_uring really
needs to know is whether those methods understand IOCB_HAS_METADATA at
all. That's a property of def_blk_fops and doesn't need to use up an
FMODE_* bit. Move it to ->fop_flags and free up FMODE_* bit 13.
def_blk_fops only raises FOP_HAS_METADATA with CONFIG_BLK_DEV_INTEGRITY
so nothing changes without it.

Whether the disk has an integrity profile is now checked for each I/O.
blkdev_read_iter() and blkdev_write_iter() fail metadata I/O for a disk
without one with -EINVAL before doing anything else.
bio_integrity_map_iter() would fail it too but only after we've updated
the timestamps and invalidated the page cache.

Note that a disk that gets an integrity profile after it was opened now
accepts metadata I/O without having to be reopened. And without O_DIRECT
io_uring now fails metadata I/O for a disk without an integrity profile
with -EOPNOTSUPP instead of -EINVAL as it doesn't know about the disk
anymore. That's meaningless as the I/O fails either way.

Signed-off-by: Christian Brauner (Amutable) <brauner@kernel.org>
---
 block/fops.c       | 12 +++++++++---
 include/linux/fs.h |  5 +++--
 io_uring/rw.c      |  2 +-
 3 files changed, 13 insertions(+), 6 deletions(-)

diff --git a/block/fops.c b/block/fops.c
index 084379778413..1fb25c873aae 100644
--- a/block/fops.c
+++ b/block/fops.c
@@ -676,8 +676,6 @@ static int blkdev_open(struct inode *inode, struct file *filp)
 
 	if (bdev_can_atomic_write(bdev))
 		filp->f_mode |= FMODE_CAN_ATOMIC_WRITE;
-	if (blk_get_integrity(bdev->bd_disk))
-		filp->f_mode |= FMODE_HAS_METADATA;
 
 	ret = bdev_open(bdev, mode, filp->private_data, NULL, filp);
 	if (ret)
@@ -756,6 +754,9 @@ static ssize_t blkdev_write_iter(struct kiocb *iocb, struct iov_iter *from)
 	bool need_sync = false;
 	ssize_t ret;
 
+	if ((iocb->ki_flags & IOCB_HAS_METADATA) && !bdev_get_integrity(bdev))
+		return -EINVAL;
+
 	if (bdev_read_only(bdev))
 		return -EPERM;
 
@@ -842,6 +843,9 @@ static ssize_t blkdev_read_iter(struct kiocb *iocb, struct iov_iter *to)
 	ssize_t ret = 0;
 	size_t count;
 
+	if ((iocb->ki_flags & IOCB_HAS_METADATA) && !bdev_get_integrity(bdev))
+		return -EINVAL;
+
 	if (unlikely(pos + iov_iter_count(to) > size)) {
 		if (pos >= size)
 			return 0;
@@ -1034,7 +1038,9 @@ const struct file_operations def_blk_fops = {
 	.splice_write	= iter_file_splice_write,
 	.fallocate	= blkdev_fallocate,
 	.uring_cmd	= blkdev_uring_cmd,
-	.fop_flags	= FOP_BUFFER_RASYNC | FOP_DONTCACHE,
+	.fop_flags	= FOP_BUFFER_RASYNC | FOP_DONTCACHE |
+			  (IS_ENABLED(CONFIG_BLK_DEV_INTEGRITY) ?
+			   FOP_HAS_METADATA : 0),
 	.init_dma_buf_io_ctx = blkdev_init_dma_buf_io_ctx,
 };
 
diff --git a/include/linux/fs.h b/include/linux/fs.h
index 687c609b0086..07a260bf9293 100644
--- a/include/linux/fs.h
+++ b/include/linux/fs.h
@@ -141,8 +141,7 @@ typedef int (dio_iodone_t)(struct kiocb *iocb, loff_t offset,
 /* Expect random access pattern */
 #define FMODE_RANDOM		((__force fmode_t)(1 << 12))
 
-/* Supports IOCB_HAS_METADATA */
-#define FMODE_HAS_METADATA	((__force fmode_t)(1 << 13))
+/* FMODE_* bit 13 */
 
 /* File is opened with O_PATH; almost nothing can be done with it */
 #define FMODE_PATH		((__force fmode_t)(1 << 14))
@@ -1999,6 +1998,8 @@ struct file_operations {
 #define FOP_DIR_EOF		((__force fop_flags_t)(1 << 9))
 /* Directory: parked at LLONG_MAX for callers that take 63-bit positions */
 #define FOP_DIR_EOF64		((__force fop_flags_t)(1 << 10))
+/* Supports IOCB_HAS_METADATA, ->read_iter/->write_iter validate it */
+#define FOP_HAS_METADATA	((__force fop_flags_t)(1 << 11))
 
 /* Wrap a directory iterator that needs exclusive inode access */
 int wrap_directory_iterator(struct file *, struct dir_context *,
diff --git a/io_uring/rw.c b/io_uring/rw.c
index fc6de4e25ceb..92e02524bd43 100644
--- a/io_uring/rw.c
+++ b/io_uring/rw.c
@@ -881,7 +881,7 @@ static int io_rw_init_file(struct io_kiocb *req, fmode_t mode, int rw_type)
 	if (req->flags & REQ_F_HAS_METADATA) {
 		struct io_async_rw *io = req->async_data;
 
-		if (!(file->f_mode & FMODE_HAS_METADATA))
+		if (!(file->f_op->fop_flags & FOP_HAS_METADATA))
 			return -EINVAL;
 
 		/*

-- 
2.53.0
```
