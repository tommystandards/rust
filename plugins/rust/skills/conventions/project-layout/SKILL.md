---
name: project-layout
description: Use when adding, changing or reviewing Rust adapters, platform code or traits for I/O, mocks or several types, adding, moving, renaming or removing files, modules or crates, editing pub or mod, reading the clock or env, or wiring dependencies.
---

# Rust project layout

Owns workspace and crate layout, module structure and responsibilities, visibility, port traits, platform code and dependency wiring.

## File structure

```text
Cargo.toml
src/
  lib.rs          # declares the modules
  main.rs         # thin entry point: reads input and the clock, wires adapters, calls the domain
  domain.rs
  domain/
    id.rs         # Id<T>, for IDs the store assigns
    card.rs       # an area's model: Card, Title, Status, CardEvent
    card/
      ports.rs    # traits the area's use cases need
      service.rs  # the area's use cases
  cli.rs          # adapters, each named for what it adapts
  sqlite.rs
tests/
  it/
    main.rs       # the one integration-test binary
```

A workspace:

```text
Cargo.toml        # [workspace] only
crates/
  termboard/      # the binary
  board/          # a subsystem crate, folder named as the crate
```

## Rules

- Keep one package: logic in `lib.rs`, a thin `main.rs` (RS002: only imports, module declarations, `main` and `run`). Split into a workspace only for a concrete reason (compile parallelism, isolating a heavy dependency, a second binary, publishing), by subsystem, not by layer.
- Put workspace crates flat in `crates/<crate-name>/`, each folder named exactly as its crate; only published crates take the project prefix (RS107).
- Give a crate with I/O boundaries a `domain` module whose areas hold their model, port traits (`ports.rs`) and use cases (`service.rs`). Make adapters top-level modules named for what they adapt (`cli`, `sqlite`, `terminal`), not `application` or `infrastructure`. Group a pure library by concept. RS007 checks `domain` names no other top-level module, no I/O module or crate, no clock and no `print!` family; RS008 checks the module names.
- Add a port trait only for an external boundary (storage, terminal, network) or several real implementations, not just to mock.
- Put shared domain vocabulary in a domain module named for its concept (`domain::id`), not a `shared` or `common` bucket (RS008).
- Give each shared [lifecycle decision](../domain-design/SKILL.md#state) and reusable contract one owner in the module for its concept. For example, `job::Job::cancel` decides whether cancellation is still allowed. Both the CLI and the HTTP handler call it.
- Group related modules under the concept they share and omit the parent name from child filenames. Use `gates/items/ownership.rs` and `gates/items/completion.rs` when both govern items. Keep a single concept such as `rate_limit.rs` together. Write a module with children as `foo.rs` plus `foo/` (Clippy `mod_module_files`).
- Make items private by default, `pub(crate)` for sharing inside the crate and `pub` only for exported API, with rustc `unreachable_pub = "warn"`.
- In an application, give each item one path and re-export nothing. A library may `pub use` its API at the crate root and re-export dependency types its API exposes (RS001). Import by name, with a glob only for `use super::*` in test modules (`wildcard_imports`).
- Make `main`, or one `run` it calls, the composition root: it reads input, configuration and values such as the current time, constructs the adapters, and passes the values and the adapters to the domain, adapters by reference or generic parameter, without a dependency-injection container.
- Keep protocol-specific IDs, event ordering and concurrency rules in the adapter that needs them. Adapters own their wire and row types and convert them into domain types with `TryFrom` or `From` at the edge. Wire types carry the serde derives, domain types none (RS007).

[Testing](../testing/SKILL.md) owns test layout, including tests for one platform.

## Platform code

```text
src/processes/
  ending.rs       # what the platforms share, and the interface callers use
  ending/
    unix.rs       # macOS and Linux
    unix/
      linux.rs    # where Linux differs
      macos.rs
    windows.rs
```

```rust
// ending.rs
#[cfg(unix)]
mod unix;
#[cfg(windows)]
mod windows;

#[cfg(unix)]
use unix as imp;
#[cfg(windows)]
use windows as imp;

pub fn end(children: Vec<Child>) -> Result<Vec<Ended>, EndError> {
    imp::end(children)
}
```

- Outside tests, put code that needs a platform `#[cfg]`, such as `unix`, `windows` or `target_os`, in a platform file, not an inline module (RS014). Leave in a shared function only its sole `#[cfg]` statement, when that is one line, alone or in a block with its `use`: `#[cfg(unix)] builder.mode(0o700);`. Code that compiles on every platform is shared, and branches with `cfg!(…)`.
- Name each platform file for its `#[cfg]`, with `other.rs` for the remaining platforms, in the folder of the module it serves. Put the `#[cfg]`s on that module's `mod` and `use … as imp` lines only.
- Define every name the module uses in each platform file, with the same signature, including a type for fields or variants that differ, so callers use the parent module and need no `#[cfg]`.
- Share `unix.rs` between macOS and Linux, and move what differs, by the same test, to `unix/linux.rs` and `unix/macos.rs`. Where they share nothing, put `linux.rs` and `macos.rs` beside `windows.rs`.

## Check

Check that each folder names a shared concept and that child filenames omit the parent name. Check the ownership of logic, item visibility, dependency direction, what each port trait stands for, and that every platform `#[cfg]` outside tests is on a `mod` or `use … as imp` line or a function's sole one-line statement. [Naming](../naming/SKILL.md)

For every new or changed adapter, trace each shared decision and contract to its owner. Compare with another implementation when one exists. Look for duplicated decisions and for shared code that assumes the behaviour of one adapter.
