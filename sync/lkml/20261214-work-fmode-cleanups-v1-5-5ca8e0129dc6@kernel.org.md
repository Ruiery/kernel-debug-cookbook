---
title: [PATCH 5/6] docs/vfs: document where flags of an open file go
list: linux-block
message_id: 20261214-work-fmode-cleanups-v1-5-5ca8e0129dc6@kernel.org
link: https://lore.kernel.org/linux-block/20261214-work-fmode-cleanups-v1-5-5ca8e0129dc6@kernel.org/
---

# [PATCH 5/6] docs/vfs: document where flags of an open file go

来源：[https://lore.kernel.org/linux-block/20261214-work-fmode-cleanups-v1-5-5ca8e0129dc6@kernel.org/](https://lore.kernel.org/linux-block/20261214-work-fmode-cleanups-v1-5-5ca8e0129dc6@kernel.org/)

```
We keep getting requests for new FMODE_* bits for flags that have a
better home. Let's document where a new flag for an open file should go
so that FOP_* flags, internal open flags, inode and mapping flags and
private_data are considered first.

The examples are the requests we got this year: keeping the mappings
of a file out of the reverse mapping, telling ->atomic_open() about the
intent of an open, marking files that support dma-buf I/O, and the
directory EOF handling that ended up as FOP_DIR_EOF.

Signed-off-by: Christian Brauner (Amutable) <brauner@kernel.org>
---
 Documentation/filesystems/vfs.rst | 48 +++++++++++++++++++++++++++++++++++++++
 1 file changed, 48 insertions(+)

diff --git a/Documentation/filesystems/vfs.rst b/Documentation/filesystems/vfs.rst
index 9ab182dbbd73..5c5df3e74cd6 100644
--- a/Documentation/filesystems/vfs.rst
+++ b/Documentation/filesystems/vfs.rst
@@ -1201,6 +1201,54 @@ in the filesystem eventually ends up calling the device driver open()
 method.
 
 
+Flags of an open file
+---------------------
+
+There are several places to keep a flag for an open file and they serve
+different purposes.  ``f_mode`` is a single 32 bit field that the VFS
+tests in hot paths and we're short of FMODE_* bits.  So before adding a
+new one go through these questions in order:
+
+1. Is the flag the same for every file that uses a given struct
+   file_operations?  Then it belongs in ``fop_flags`` as a FOP_* flag.
+   For example, FOP_DIR_EOF tells the VFS that a directory can be
+   parked at a fixed position once it was read to its end.  Whether a
+   file supports a feature at all can also be expressed by the
+   presence of a method, the way ``->init_dma_buf_io_ctx()`` does for
+   dma-buf I/O.  Anything that can change after the file was opened
+   (O_DIRECT, the layout of the file, ...) has to be checked for each
+   I/O anyway.
+
+2. Is the flag only needed while the file is opened, e.g., to tell
+   ``->atomic_open()`` about the intent of the open?  Then pass it down
+   with the open as a kernel internal open flag like __O_REGULAR and
+   don't keep it around for the lifetime of the file.  The internal
+   open flags share their bits with the O_* flags of all architectures
+   so we're short of them as well.
+
+3. Is the flag a property of the inode or of the mapping rather than of
+   the open file?  Then it belongs in the inode flags or in the flags
+   of the address_space.  For example, keeping the mappings of a file
+   out of the reverse mapping is a property of the mapping no matter
+   which file it was opened through.
+
+4. Is the flag private to the code that provides the file operations?
+   Then keep it in ``private_data``.
+
+5. Is the flag per open file and set or tested by the VFS?  Only then
+   does it belong in ``f_mode``.
+
+That leaves flags that are per open file and passed between other
+subsystems without the VFS ever looking at them, e.g., set by a
+filesystem and tested by io_uring.  None of the above fits those.
+Bring them up on linux-fsdevel before taking an FMODE_* bit for them.
+
+Flags that aren't open flags never go into ``f_flags``.  fcntl(F_GETFL)
+returns ``f_flags`` to userspace, the values of the O_* flags are uapi
+and differ between architectures, and fcntl(F_SETFL) changes some of
+the bits.
+
+
 Directory Entry Cache (dcache)
 ==============================
 

-- 
2.53.0
```
