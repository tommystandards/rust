---
name: naming
description: Use when naming, renaming or reviewing a Rust type, function, method, module, field or variable, or when allowing new values for a Rust type or putting an unchanged type to a new use.
metadata:
  covers-files: ["**/*.rs"]
  loads-on: {write: src/export.rs}
  not-on: {write: src/export.py}
---

# Rust naming

Owns how Rust items are named.

## Type names

- Name a type for what its fields and construction guarantee. Leave the module name out of the type name (`session::Handle` instead of `session::SessionHandle`). Keep the subject visible at the point of use by qualifying the type. For example, use `items::ownership::Conflict` under `items`, or `item_ownership::Conflict` without that parent. The main type may equal its module (`card::Card`). Import types by path, call functions through their module (`service::finish_card`), and qualify a generic or clashing name (`item: tracker::Reference`, `card::Status`). This covers every item at any visibility: Clippy `module_name_repetitions = "warn"` checks exported items, review the rest.
- Add a category word (`Record`, `Data`, `Model`, `Info`, `Details`, `Parts`, `Manager`, `Helper`, `Util`) only when it tells the reader something the rest of the name doesn't. Name a second representation of one concept by how it differs: `session::Saved`, a session's saved values unchecked until restore, beside `session::Session`, not `SessionRecord`.
- Add a type only for a concept the domain has, first using or extending the domain type the values already form.

## Other names

- Follow the API Guidelines naming chapter: acronyms are one word (`Uuid`); `as_` is a free borrow, `to_` builds a value, `into_` consumes; getters have no `get_` prefix; `iter`, `iter_mut`, `into_iter`; `new` is the primary constructor, `with_*` a variant, `from_*` a conversion. Clippy checks `wrong_self_convention`, `iter_without_into_iter` and `upper_case_acronyms`; `check-rust-standards` checks `get_` getters (RS012); review checks the rest.

## Check

Read a type at its call sites and in field declarations when you introduce it, rename it or allow new values. Do the same for a new use even if the type and its valid values stay the same. Check that the visible path makes the subject clear. Only the main type may repeat its module name. Check that the name fits every valid value and supported use, and that each category word adds meaning.
