---
title: [PATCH v24 4/5] rust: rename `AlwaysRefCounted` to `RefCounted`
list: linux-block
message_id: 20261215-unique-ref-v24-4-ceae387e3f20@kernel.org
link: https://lore.kernel.org/linux-block/20261215-unique-ref-v24-4-ceae387e3f20@kernel.org/
---

# [PATCH v24 4/5] rust: rename `AlwaysRefCounted` to `RefCounted`

来源：[https://lore.kernel.org/linux-block/20261215-unique-ref-v24-4-ceae387e3f20@kernel.org/](https://lore.kernel.org/linux-block/20261215-unique-ref-v24-4-ceae387e3f20@kernel.org/)

```
From: Oliver Mangold <oliver.mangold@pm.me>

There are types whose objects may be reference counted in some cases and
owned in others. For such types, obtaining an `ARef<T>` from a `&T` may
be unsound, as it allows creation of an `ARef<T>` from a `&Owned<T>`.

Therefore, split `AlwaysRefCounted` into `RefCounted` (which `ARef<T>`
would require) and a marker trait to indicate that the `&T` -> `ARef<T>`
conversion is sound for the type. A type that implements `Ownable` may
only implement the marker trait if it allows an `ARef<T>` to exist
together with an `Owned<T>`.

- Rename `AlwaysRefCounted` to `RefCounted`.
- Add a new unsafe trait `AlwaysRefCounted`.
- Implement the new trait `AlwaysRefCounted` for the newly renamed
  `RefCounted` implementations. This leaves functionality of existing
  implementers of `AlwaysRefCounted` intact.
- Make `RefCounted::inc_ref()` unsafe. A `&T` no longer proves that a new
  reference to the object may be created, so the caller has to ensure
  that the type allows it. This is the case when an `ARef<T>` to the
  object exists, or when `T` implements `AlwaysRefCounted`.
- Require callers of `ARef::from_raw()` to ensure that `T` allows an
  `ARef<T>` to the object to exist.

Suggested-by: Alice Ryhl <aliceryhl@google.com>
Signed-off-by: Oliver Mangold <oliver.mangold@pm.me>
[ Andreas: Updated commit message, rebased on v7.4-rc2, converted new
  implementers, relaxed the `ForeignOwnable` bound for `ARef<T>`, updated
  safety comments, made `RefCounted::inc_ref()` unsafe. ]
Acked-by: Igor Korotin <igor.korotin.linux@gmail.com>
Acked-by: Danilo Krummrich <dakr@kernel.org>
Acked-by: Viresh Kumar <viresh.kumar@linaro.org>
Acked-by: Uwe Kleine-König <ukleinek@kernel.org> # for pwm.rs
Acked-by: Christian Brauner <brauner@kernel.org> # fs, pid_namespace
Acked-by: Markus Probst <markus.probst@posteo.de> # serdev
Acked-by: Greg Kroah-Hartman <gregkh@linuxfoundation.org>
Co-developed-by: Andreas Hindborg <a.hindborg@kernel.org>
Signed-off-by: Andreas Hindborg <a.hindborg@kernel.org>
---
 rust/kernel/auxiliary.rs         |  12 ++++-
 rust/kernel/block/mq/request.rs  |  19 ++++---
 rust/kernel/cred.rs              |  18 +++++--
 rust/kernel/device.rs            |  27 +++++++---
 rust/kernel/device/property.rs   |  13 +++--
 rust/kernel/dma_buf/dma_fence.rs |  11 ++--
 rust/kernel/drm/device.rs        |  15 ++++--
 rust/kernel/drm/gem/mod.rs       |  19 +++++--
 rust/kernel/drm/gpuvm/mod.rs     |  11 ++--
 rust/kernel/drm/gpuvm/vm_bo.rs   |   8 ++-
 rust/kernel/fs/file.rs           |  27 +++++++---
 rust/kernel/fwctl.rs             |  11 ++--
 rust/kernel/i2c.rs               |  17 +++++--
 rust/kernel/mm.rs                |  27 +++++++---
 rust/kernel/mm/mmput_async.rs    |  14 ++++--
 rust/kernel/opp.rs               |  16 ++++--
 rust/kernel/owned.rs             |   2 +-
 rust/kernel/pci.rs               |  12 ++++-
 rust/kernel/pid_namespace.rs     |  17 +++++--
 rust/kernel/platform.rs          |  12 ++++-
 rust/kernel/pwm.rs               |  16 ++++--
 rust/kernel/serdev.rs            |  16 ++++--
 rust/kernel/sync/aref.rs         | 106 +++++++++++++++++++++++++++------------
 rust/kernel/task.rs              |  19 +++++--
 rust/kernel/usb.rs               |  21 ++++++--
 rust/kernel/workqueue.rs         |   8 +--
 26 files changed, 365 insertions(+), 129 deletions(-)

diff --git a/rust/kernel/auxiliary.rs b/rust/kernel/auxiliary.rs
index 9d3de109b381..f8841b9de110 100644
--- a/rust/kernel/auxiliary.rs
+++ b/rust/kernel/auxiliary.rs
@@ -19,6 +19,10 @@
         to_result, //
     },
     prelude::*,
+    sync::aref::{
+        AlwaysRefCounted,
+        RefCounted, //
+    },
     types::{
         CovariantForLt,
         ForLt,
@@ -389,8 +393,8 @@ unsafe impl<Ctx: device::DeviceContext> device::AsBusDevice<Ctx> for Device<Ctx>
 kernel::impl_device_context_into_aref!(Device);
 
 // SAFETY: Instances of `Device` are always reference-counted.
-unsafe impl crate::sync::aref::AlwaysRefCounted for Device {
-    fn inc_ref(&self) {
+unsafe impl RefCounted for Device {
+    unsafe fn inc_ref(&self) {
         // SAFETY: The existence of a shared reference guarantees that the refcount is non-zero.
         unsafe { bindings::get_device(self.as_ref().as_raw()) };
     }
@@ -408,6 +412,10 @@ unsafe fn dec_ref(obj: NonNull<Self>) {
     }
 }
 
+// SAFETY: All instances of `Device` are reference counted, so a `&Device` proves that the refcount
+// is non-zero and it is okay to obtain an `ARef<Device>` from it.
+unsafe impl AlwaysRefCounted for Device {}
+
 impl<Ctx: device::DeviceContext> AsRef<device::Device<Ctx>> for Device<Ctx> {
     fn as_ref(&self) -> &device::Device<Ctx> {
         // SAFETY: By the type invariant of `Self`, `self.as_raw()` is a pointer to a valid
diff --git a/rust/kernel/block/mq/request.rs b/rust/kernel/block/mq/request.rs
index 6115f9aec228..2637811026d7 100644
--- a/rust/kernel/block/mq/request.rs
+++ b/rust/kernel/block/mq/request.rs
@@ -11,7 +11,8 @@
     sync::{
         aref::{
             ARef,
-            AlwaysRefCounted, //
+            AlwaysRefCounted,
+            RefCounted, //
         },
         atomic::Relaxed,
         Refcount, //
@@ -235,12 +236,11 @@ unsafe impl<T: Operations> Send for Request<T> {}
 // mutate `self` are internally synchronized`
 unsafe impl<T: Operations> Sync for Request<T> {}
 
-// SAFETY: All instances of `Request<T>` are reference counted. This
-// implementation of `AlwaysRefCounted` ensure that increments to the ref count
-// keeps the object alive in memory at least until a matching reference count
-// decrement is executed.
-unsafe impl<T: Operations> AlwaysRefCounted for Request<T> {
-    fn inc_ref(&self) {
+// SAFETY: All instances of `Request<T>` are reference counted. This implementation of `RefCounted`
+// ensures that increments to the ref count keep the object alive in memory at least until a
+// matching reference count decrement is executed.
+unsafe impl<T: Operations> RefCounted for Request<T> {
+    unsafe fn inc_ref(&self) {
         self.wrapper_ref().refcount().inc();
     }
 
@@ -261,3 +261,8 @@ unsafe fn dec_ref(obj: core::ptr::NonNull<Self>) {
         }
     }
 }
+
+// SAFETY: All instances of `Request<T>` are currently reference counted, so a `&Request<T>` proves
+// that the refcount is non-zero and it is okay to obtain an `ARef<Request<T>>` from it (but this
+// will change in the future).
+unsafe impl<T: Operations> AlwaysRefCounted for Request<T> {}
diff --git a/rust/kernel/cred.rs b/rust/kernel/cred.rs
index ffa156b9df37..ca424fdbb91c 100644
--- a/rust/kernel/cred.rs
+++ b/rust/kernel/cred.rs
@@ -8,7 +8,15 @@
 //!
 //! Reference: <https://www.kernel.org/doc/html/latest/security/credentials.html>
 
-use crate::{bindings, sync::aref::AlwaysRefCounted, task::Kuid, types::Opaque};
+use crate::{
+    bindings,
+    sync::aref::{
+        AlwaysRefCounted,
+        RefCounted, //
+    },
+    task::Kuid,
+    types::Opaque, //
+};
 
 /// Wraps the kernel's `struct cred`.
 ///
@@ -76,9 +84,9 @@ pub fn euid(&self) -> Kuid {
 }
 
 // SAFETY: The type invariants guarantee that `Credential` is always ref-counted.
-unsafe impl AlwaysRefCounted for Credential {
+unsafe impl RefCounted for Credential {
     #[inline]
-    fn inc_ref(&self) {
+    unsafe fn inc_ref(&self) {
         // SAFETY: The existence of a shared reference means that the refcount is nonzero.
         unsafe { bindings::get_cred(self.0.get()) };
     }
@@ -90,3 +98,7 @@ unsafe fn dec_ref(obj: core::ptr::NonNull<Credential>) {
         unsafe { bindings::put_cred(obj.cast().as_ptr()) };
     }
 }
+
+// SAFETY: All instances of `Credential` are reference counted, so a `&Credential` proves that the
+// refcount is non-zero and it is okay to obtain an `ARef<Credential>` from it.
+unsafe impl AlwaysRefCounted for Credential {}
diff --git a/rust/kernel/device.rs b/rust/kernel/device.rs
index 2291d85b6849..0c417ab5f08a 100644
--- a/rust/kernel/device.rs
+++ b/rust/kernel/device.rs
@@ -8,7 
```
