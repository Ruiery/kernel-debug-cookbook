---
title: [PATCH v23 0/5] rust: add `Ownable` trait and `Owned` type
list: linux-block
message_id: 20261209-unique-ref-v23-0-e0aaf7edc1b5@kernel.org
link: https://lore.kernel.org/linux-block/20261209-unique-ref-v23-0-e0aaf7edc1b5@kernel.org/
---

# [PATCH v23 0/5] rust: add `Ownable` trait and `Owned` type

来源：[https://lore.kernel.org/linux-block/20261209-unique-ref-v23-0-e0aaf7edc1b5@kernel.org/](https://lore.kernel.org/linux-block/20261209-unique-ref-v23-0-e0aaf7edc1b5@kernel.org/)

```
Add a new trait `Ownable` and type `Owned` for types that specify their
own way of performing allocation and destruction. This is useful for
types from the C side.

At most one `Owned<T>` exists for an object at any time. The type `T`
decides whether other references to the object, such as an `ARef<T>`,
may exist together with the `Owned<T>`.

Implement `ForeignOwnable` for `Owned`.

Split the `RefCounted` trait out of `AlwaysRefCounted`, so that a type
can be used with `ARef` without allowing the `&T` -> `ARef<T>`
conversion.

Add the traits `OwnableIntoShared` and `OwnableTryFromShared` that allow
conversion between `Owned` and `ARef`. This is analogous to conversion
between `UniqueArc` and `Arc`. The two conversions are provided by
separate traits, as some types cannot become unique again after having
been shared.

Patches 1-3 implement `Ownable` and can be merged on their own.

Patch 4 splits the `RefCounted` trait out of `AlwaysRefCounted`.

Patch 5 adds `Owned` <-> `ARef` interop via `OwnableIntoShared` and
`OwnableTryFromShared`.

Signed-off-by: Andreas Hindborg <a.hindborg@kernel.org>
---
Changes in v23:
- Merge the imports added by the `OwnableIntoShared` patch into the
  existing import blocks (Sashiko).
- Reword the commit message of the `RefCounted` rename patch.
- Link to v22: https://msgid.link/20261116-unique-ref-v22-0-12029383206d@kernel.org

Changes in v22:
- Rebase on v7.4-rc2.
- Split `OwnableRefCounted` into `OwnableIntoShared` and
  `OwnableTryFromShared`, so that a type can provide one conversion
  without the other (Alice).
- Rework the safety requirements of `Ownable` and `Owned`. An `Owned<T>`
  is now unique among `Owned<T>` handles, and `T` decides whether other
  references may exist together with it. Document this in a new "Access
  model" section on `Ownable` (Alice).
- Allow `AlwaysRefCounted` to be implemented together with `Ownable` for
  types that allow an `ARef<T>` to exist together with an `Owned<T>`
  (Alice).
- Justify `AlwaysRefCounted` implementations by all instances of the type
  being reference counted, rather than by the type not implementing
  `Ownable` (Alice, Gary).
- Update the safety comments of the `ForeignOwnable` implementation for
  `Owned` and the conversion trait documentation for the reworked
  invariants.
- Split `RefCounted` out of `AlwaysRefCounted` for the fwctl and serdev
  `Device` types (Sashiko).
- Split `RefCounted` out of `AlwaysRefCounted` for `Fence`, which is new
  in v7.4-rc1.
- Relax the `ForeignOwnable` implementation for `ARef<T>` to require
  `T: RefCounted` rather than `T: AlwaysRefCounted` (Sashiko).
- Move the documentation updates for `Ownable` and `Owned` from the
  `OwnableRefCounted` patch to the patch that adds the types (Alice).
- Remove the empty line after the hidden imports in the examples (Alice).
- Document the type invariant of `Foo` in the `Ownable` example.
- Drop Reviewed-by tags from the patches adding `Ownable`/`Owned` and
  `ForeignOwnable` for `Owned`, and from the `RefCounted` rename patch,
  as their safety requirements changed.
- Move `Page` changes to their own series to be submitted separately.
- Drop the patch adding SAFETY documentation for the `ARef` example, it
  will be submitted separately.
- Link to v21: https://msgid.link/20260910-unique-ref-v21-0-e83257373062@kernel.org

Changes in v21:
- Require callers of `Owned::from_raw()` to treat the pointee as
  pinned (Sashiko).
- Import `Page` directly in `allocator.rs` instead of using the
  `page::Page` path (Danilo).
- Update DRM GPUVM for the `RefCounted`/`AlwaysRefCounted` split
  (Sashiko).
- Rework the SAFETY comments in the `ARef::into_raw` doctest to
  justify the correct obligations (Sashiko).
- Use `sync::Refcount` in the `OwnableRefCounted` example (Gary,
  Danilo).
- Add a link to the SAFETY TODO tracking issue to the `ARef` example
  patch (Miguel).
- Convert `Page` to `AlwaysRefCounted` backed by `get_page()` and
  `put_page()` instead of `Ownable`, and return `ARef<Page>` from
  `Page::alloc_page()` (Alice).
- Update Rust Binder to store `ARef<Page>` instead of `Owned<Page>`
  (Alice).
- Add `ExclusivePage` as the in-tree `Owned` user, without
  `Deref<Target = Page>` as that would break its aliasing invariant.
  The type was previously posted as `SafePage` and is renamed here
  (Alice).
- Reorder the series to keep the `Page` patches together at the end.
- Link to v20: https://msgid.link/20260824-unique-ref-v20-0-490735672187@kernel.org

Changes in v20:
- Fix a few copy/paste errors in safety comments (Sashiko).
- Use `self.page.get()` rather than `Opaque::cast_into` (Alice).
- Add a space between generics in a comment (Sashiko).
- Change a safety comment to reference Box rather than KBox (Sashiko).
- Link to v19: https://msgid.link/20260626-unique-ref-v19-0-2607ca88dfdf@kernel.org

Changes in v19:
- Update `workqueue.rs` and the `aref` module docs to use `RefCounted` instead of `AlwaysRefCounted` (Sashiko).
- Remove the default `OwnableRefCounted::into_shared` implementation to keep the trait safe (Sashiko).
- Fix the `ARef<Self>` rustdoc link (Sashiko).
- Reuse `Owned::into_raw`/`from_raw` in the `ForeignOwnable` implementation (Gary).
- Link to v18: https://msgid.link/20260625-unique-ref-v18-0-4e06b5896d47@kernel.org

Changes in v18:
- Rebase on `rust-next` (2026-06-24).
- Drop the `'static` bound on `ForeignOwnable for Owned` (Gary).
- Make `Ownable::release` take a raw pointer instead of `&mut self` (Alice, Sashiko).
- Drop `types::ARef` re-export (Alice).
- Drop unneeded `#[repr(transparent)]` on `Owned` (Gary).
- Fix `FOREIGN_ALIGN` for `Owned` to report the pointee alignment (Sashiko).
- Remove `BorrowedPage`; use `&Page` directly (Alice).
- Update Rust Binder for the `Owned<Page>` conversion (Alice).
- Update `pwm.rs` for the `RefCounted`/`AlwaysRefCounted` split (Sashiko).
- Fix documentation nits: missing `// INVARIANT:` comments, stale `Page` docs, and a stray `mut` (Sashiko).
- Expand the `use` statements touched by the rename patch to the multi-line style (Onur).
- Link to v17: https://msgid.link/20260604-unique-ref-v17-0-7b4c3d2930b9@kernel.org

Changes in v17:
- Rebase on v7.1-rc2.
- Reorder patches so that `Ownable` can merge without `OwnableRefCounted` (Alice).
- Add `#[inline]` directives to short functions added by the series (Gary).
- Link to v16: https://msgid.link/20260224-unique-ref-v16-0-c21afcb118d3@kernel.org

Changes in v16:
- Simplify pointer to reference cast in `Page::from_raw`.
- Use `NonNull<Page>` rather than `Owned<Page>` for `BorrowedPage` internals.
- Use "convertible to reference" wording when converting pointers to references.
- Fix formatting for `Page::from_raw` docs.
- Leave imports alone when adding safety comment to aref example.
- Use `KBox::into_nonnull` for examples.
- Add patch for `KBox::into_nonnull`.
- Change invariants and safety comments of `Ownable` and make the trait safe.
- Make `Ownable::release` take a mutable reference.
- Fix error handling in example for `Ownable`
- Link to v15: https://msgid.link/20260220-unique-ref-v15-0-893ed86b06cc@kernel.org

Changes in v15:
- Update series with original SoB's.
- Rename `AlwaysRefCounted` in `kernel::usb`.
- Rename `Owned::get_pin_mut` to `Owned::as_pin_mut`.
- Link to v14: https://msgid.link/20260204-unique-ref-v14-0-17cb29ebacbb@kernel.org

Changes in v14:
- Rebase on v6.19-rc7.
- Rewrite cover letter.
- Update documentation and safety comments based on v13 feedback.
- Update commit messages.
- Reorder implementation blocks in owned.rs.
- Update example in owned.rs to use try operator rather than `expect`.
- Reformat use statements.
- Add patch: rust: page: convert to `Ownable`.
- Add patch: rust: implement `ForeignOwnable` for `Owned`.
- Add patch: rust: page: add `from_raw()`.
- Link to v13: https://lore.kernel.org/r/20251117-unique-ref-v13-0-b5b243df1250@pm.me

Changes in v13:
- Rebase onto v6.18-rc1 (Andreas's work).
- Documentation and style fixes contributed by Andreas
- Link
```
