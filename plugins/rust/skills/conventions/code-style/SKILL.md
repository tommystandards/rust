---
name: code-style
description: "Use when writing, changing or reviewing any Rust function, type, constant or other code, including small helpers, fixed choices, protocol messages, generics, dyn, formatting, comments, docs, #[allow] or rustc and Clippy lint settings."
metadata:
  always-on: true
---

# Rust style

Owns Rust formatting, idioms, comments, documentation and lint policy.

- Clippy runs `all` and `pedantic` at warn, allowing `must_use_candidate`, `missing_errors_doc`, `missing_panics_doc`, `similar_names` and `too_many_lines`; warnings fail CI (`cargo clippy -- -D warnings`). `check-rust-standards` checks the lint table turns on `all` and `pedantic` (RS104); review checks the allowed lints.
- In a library, document every exported item with a one-line summary, plus `# Errors` and `# Panics` where not obvious, under `missing_docs = "warn"` (RS104). In an application, add item docs where needed. Make each doc say more than the name. Use `//!` at the top of a file or inside an inline module for the enclosing crate or module. `///` documents the following item.
- Represent a fixed choice with a type a dependency provides, such as `http::Method`, or an enum. Keep its string spelling in the wire or row representation and the conversion to or from it. Use a `const` for a single fixed value whose meaning the literal doesn't show.
- Accept a capability through generics (`impl Trait`, `<T: Trait>`), and `dyn Trait` only for a mixed collection or to erase a type at a boundary. Share behaviour through small traits with default methods.

```rust
client.request(Method::PATCH, url)         // not request("PATCH", url)
enum Order { Newest, Oldest }              // no dependency provides it; not order: &str
const API_VERSION: &str = "2022-11-28";    // one fixed value, named for its meaning
```

```toml
[lints.clippy]
all = { level = "warn", priority = -1 }
pedantic = { level = "warn", priority = -1 }
module_name_repetitions = "warn"
```

## Incoming messages

Before routing or acting on an incoming message, decode just the fields the decision needs into typed values and validate them at the [adapter](../project-layout/SKILL.md). Match known outcomes explicitly. Handle malformed or unknown input as the protocol requires. Leave opaque payloads and extension fields as raw data or `serde_json::Value` until you need to interpret them.

For example, a relay matches the message kind, then the request ID for a control response. It forwards other kinds and other requests unchanged. For its own reply it decodes the nested `response` object. A missing, mistyped or unknown `subtype` returns an error.

```rust
#[derive(Deserialize)]
#[serde(tag = "subtype", rename_all = "snake_case")]
enum Reply { Success, Error }

match Reply::deserialize(response)? {
    Reply::Success => consume(),
    Reply::Error => refuse(),
}
```

## Check

Check the lint table, that docs attach to the intended item and add more than its name, that fixed choices stay typed outside their wire or row representation and conversion, and that each `dyn` holds a mixed collection or erases a type at a boundary.

Trace each decision to its validated fields. Test each known outcome and check that missing, mistyped and unknown tags cannot count as success. Where the protocol calls for passthrough, test that unrelated messages and unknown fields survive unchanged.
