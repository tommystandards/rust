---
name: integration-tests
description: Use when writing, changing or reviewing Rust integration tests under tests/, exercising a public crate API or compiled binary, or isolating files, processes and services in a Cargo test.
metadata:
  covers-files: ["**/tests/**/*.rs"]
  loads-on: {write: tests/it/export.rs}
  not-on: {write: src/export.rs}
---

# Rust integration tests

Owns how to exercise Rust components together. [Testing](../testing/SKILL.md) owns suite placement.

Enter through the public operation or launch the package binary by target name, such as `env!("CARGO_BIN_EXE_board")` for `board`. Check the result a caller observes. For a command, distinguish exit status, output and lasting effects. Verify persisted changes by reading them back through a fresh handle.

Give each case its own writable resources. Set the working directory and environment on the child command. Bound waits for external processes and arrange cleanup on assertion failure as well as success.

Exercise the real adapter whose contract the case checks. Substitute a controlled peer beyond that boundary when needed. Use the [persistence rules](../persistence/SKILL.md) for engine behaviour.

## Check

Check that the case exercises the intended boundary, runs alone and alongside other cases, and leaves the developer's files, services and credentials untouched.
