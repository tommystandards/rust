---
name: code-style
description: "Use when writing, changing or reviewing any Rust function, type, constant or other code, including small helpers, fixed choices, protocol messages, generics, dyn, formatting, comments, docs, #[allow] or rustc and Clippy lint settings."
metadata:
  covers-files: ["**/*.rs", "**/Cargo.toml", "**/clippy.toml", "**/.clippy.toml", "**/rustfmt.toml", "**/.rustfmt.toml"]
  loads-on: {write: src/export.rs}
  not-on: {write: src/export.py}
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

At the [adapter](../project-layout/SKILL.md), decode and validate the fields that drive each decision as typed values. Before routing, changing state or causing other side effects, validate the wire structure the protocol requires for that action, including any required container type for opaque data. Keep uninterpreted contents and extensions raw or as `serde_json::Value`. Match known outcomes explicitly and handle malformed or unknown input as the protocol requires.

For example, a relay matches the message kind, then the request ID for a control response. It forwards other kinds and other requests unchanged. For its own reply, the nested `response` object must carry an explicit outcome. Success requires a payload object with opaque contents.

```rust
use serde_json::{Map, Value};

#[derive(Deserialize)]
#[serde(tag = "subtype", rename_all = "snake_case")]
enum Reply {
    Success { payload: Map<String, Value> },
    Error,
}

if !response.is_object() {
    return Err(serde::de::Error::custom("expected a response object"));
}
match Reply::deserialize(response)? {
    Reply::Success { payload } => consume(payload),
    Reply::Error => refuse(),
}
```

## Check

Check the lint table, that docs attach to the intended item and add more than its name, that fixed choices stay typed outside their wire or row representation and conversion, and that each `dyn` holds a mixed collection or erases a type at a boundary.

Trace each decision to its validated fields. Test each known outcome. Verify that missing, mistyped or unknown tags and correctly tagged messages with invalid structure cannot trigger success or its side effects. Include forms the decoder accepts, such as a positional array where the protocol requires an object. Where the protocol calls for passthrough, test that unrelated messages and unknown fields survive unchanged.
