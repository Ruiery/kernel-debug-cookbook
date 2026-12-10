---
title: [PATCH v23 1/5] rust: alloc: add `KBox::into_non_null`
list: linux-block
message_id: 20261209-unique-ref-v23-1-e0aaf7edc1b5@kernel.org
link: https://lore.kernel.org/linux-block/20261209-unique-ref-v23-1-e0aaf7edc1b5@kernel.org/
---

# [PATCH v23 1/5] rust: alloc: add `KBox::into_non_null`

来源：[https://lore.kernel.org/linux-block/20261209-unique-ref-v23-1-e0aaf7edc1b5@kernel.org/](https://lore.kernel.org/linux-block/20261209-unique-ref-v23-1-e0aaf7edc1b5@kernel.org/)

```
Add a method to consume a `Box<T, A>` and return a `NonNull<T>`. This
is a convenience wrapper around `Self::into_raw` for callers that need
a `NonNull` pointer rather than a raw pointer.

Signed-off-by: Andreas Hindborg <a.hindborg@kernel.org>
Reviewed-by: Alice Ryhl <aliceryhl@google.com>
Reviewed-by: Gary Guo <gary@garyguo.net>
Acked-by: Danilo Krummrich <dakr@kernel.org>
---
 rust/kernel/alloc/kbox.rs | 9 +++++++++
 1 file changed, 9 insertions(+)

diff --git a/rust/kernel/alloc/kbox.rs b/rust/kernel/alloc/kbox.rs
index 2c929eb1c3d6..7e8ce3b36673 100644
--- a/rust/kernel/alloc/kbox.rs
+++ b/rust/kernel/alloc/kbox.rs
@@ -211,6 +211,15 @@ pub fn leak<'a>(b: Self) -> &'a mut T {
         // which points to an initialized instance of `T`.
         unsafe { &mut *Box::into_raw(b) }
     }
+
+    /// Consumes the `Box<T, A>` and returns a `NonNull<T>`.
+    ///
+    /// Like [`Self::into_raw`], but returns a `NonNull`.
+    #[inline]
+    pub fn into_non_null(b: Self) -> NonNull<T> {
+        // SAFETY: `Box::into_raw` returns a valid pointer.
+        unsafe { NonNull::new_unchecked(Self::into_raw(b)) }
+    }
 }
 
 impl<T, A> Box<MaybeUninit<T>, A>

-- 
2.54.0
```
