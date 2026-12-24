---
name: code-style
description: "Use when writing, changing or reviewing any Rust function, type, constant or other code, including small helpers: a value with fixed choices such as an HTTP method or sort order, generics, dyn, formatting, comments, #[allow] or Clippy lint settings."
metadata:
  always-on: true
---

# Rust style

Owns formatting, idioms, comments, documentation, and the lint policy above the repository's clippy configuration.

- Clippy runs `all` and `pedantic` at warn, allowing `must_use_candidate`, `missing_errors_doc`, `missing_panics_doc`, `similar_names` and `too_many_lines`; warnings fail CI (`cargo clippy -- -D warnings`). `check-rust-standards` checks the lint table turns on `all` and `pedantic` (RS104); review checks the allowed lints.
- In a library, document every exported item with a one-line summary, plus `# Errors` and `# Panics` where not obvious, under `missing_docs = "warn"` (RS104). In an application, document only what needs it. Make each doc say more than the name.
- Give a value from a fixed set a type, not a string, once it is past the wire or row type that carries it as stored: the type a dependency already provides, such as `http::Method`, otherwise an enum. Use a `const` for a single fixed value whose meaning the literal doesn't show.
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

## Check

Check the lint table, that docs add more than the name, that no string stands for a value from a fixed set outside a wire or row type, and that each `dyn` holds a mixed collection or erases a type at a boundary.
