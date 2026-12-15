---
title: [PATCH 0/6] fs: free up FMODE_* bits
list: linux-block
message_id: 20261214-work-fmode-cleanups-v1-0-5ca8e0129dc6@kernel.org
link: https://lore.kernel.org/linux-block/20261214-work-fmode-cleanups-v1-0-5ca8e0129dc6@kernel.org/
---

# [PATCH 0/6] fs: free up FMODE_* bits

来源：[https://lore.kernel.org/linux-block/20261214-work-fmode-cleanups-v1-0-5ca8e0129dc6@kernel.org/](https://lore.kernel.org/linux-block/20261214-work-fmode-cleanups-v1-0-5ca8e0129dc6@kernel.org/)

```
Hey,

Another year has passed (almost) and it's time for another round of
"Let's free up FMODE_* bits.". For 2027, the VFS will start requiring
expensive gifts, praise, and sacrifices to Cthulhu for anyone that wants
to use an FMODE_* bit.

We have three bits left 8, 30, and
31. Bits 30 and 31 were freed when FMODE_BUF_RASYNC and FMODE_BUF_WASYNC
moved to fop_flags in 2024 but we never added a comment for them so
they're easy to miss. And FMODE_EXEC is never raised in f_mode at all.
It only ever shows up as __FMODE_EXEC in the open flags.

This series frees up four precious more bits so we go from 3 free bits
to 7

(1) 5
(2) 8
(3) 12
(4) 13
(5) 23
(6) 30
(7) 31

struct file stays the same size. These are the pahole numbers from gcc
16 builds and they're the same before and after this series:

                    struct file   filp object   file_ra_state
    x86_64              176           192             32
    arm64               176           192             32
    i386                120           128             28
    x86_64 RT           216           256             32

* Fix the outdated cacheline comments in struct file and add the
  missing comment for bits 30 and 31.

* Free up FMODE_EXEC. NFS stashes the bit in nfs_open_context->mode so
  it gets its own NFS_FMODE_EXEC with the same value and nothing changes
  for NFS. __FMODE_EXEC becomes a plain kernel internal open flag next
  to __O_REGULAR.

* Move FMODE_HAS_METADATA to fop_flags. Whether ->read_iter() and
  ->write_iter() understand IOCB_HAS_METADATA is a property of
  def_blk_fops. Whether the disk has an integrity profile is now checked
  for each I/O and a disk without one still gets -EINVAL. Without
  O_DIRECT io_uring now returns -EOPNOTSUPP instead of -EINVAL and a
  disk that gets an integrity profile after it has been opened can use
  it without being reopened. I don't think either matters.

* Document where a new flag for an open file should go. None of the
  requests we got this year actually needed a bit in struct file:
  FMODE_RMAP_EXCLUDE is a property of the mapping and mm NAKed it,
  FMODE_CAN_DMABUF_IO is ->init_dma_buf_io_ctx() plus checks for each
  I/O, FMODE_SERVE_FILE is only needed during open, and Linus'
  FMODE_DIR_EOF ended up as FOP_DIR_EOF.

* Move FMODE_RANDOM and FMODE_NOREUSE into struct file_ra_state. Only
  readahead and reclaim look at them.

Thanks!
Christian

Signed-off-by: Christian Brauner (Amutable) <brauner@kernel.org>
---
Christian Brauner (6):
      fs: update outdated struct file comments
      nfs: don't use FMODE_EXEC
      fs: free up FMODE_EXEC
      block: move FMODE_HAS_METADATA to fop_flags
      docs/vfs: document where flags of an open file go
      mm: move FMODE_RANDOM and FMODE_NOREUSE into f_ra

 Documentation/filesystems/vfs.rst  | 51 ++++++++++++++++++++++++++++++++++++++
 block/fops.c                       | 12 ++++++---
 fs/ceph/addr.c                     |  2 +-
 fs/f2fs/file.c                     |  2 +-
 fs/nfs/internal.h                  |  5 +++-
 fs/nfs/nfs4proc.c                  |  6 ++---
 fs/nfs/nfs4trace.h                 |  2 +-
 fs/nfs/nfstrace.h                  |  4 +--
 fs/notify/fanotify/fanotify_user.c |  2 +-
 fs/smb/server/vfs.c                |  4 +--
 include/linux/fcntl.h              | 11 ++++++++
 include/linux/fs.h                 | 32 ++++++++++++++----------
 include/linux/mm_inline.h          |  2 +-
 include/linux/nfs_fs.h             |  2 ++
 include/trace/misc/fs.h            |  3 +--
 include/trace/misc/nfs.h           |  7 ++++++
 include/uapi/asm-generic/fcntl.h   |  4 +--
 io_uring/rw.c                      |  2 +-
 mm/fadvise.c                       |  8 +++---
 mm/readahead.c                     |  3 ++-
 security/apparmor/lsm.c            |  2 +-
 security/tomoyo/tomoyo.c           |  2 +-
 22 files changed, 127 insertions(+), 41 deletions(-)
---
base-commit: 4ee2c390d71c910f9d981bd18b895e6b85f572b4
change-id: 20261214-work-fmode-cleanups-ecf09515c66e
```
