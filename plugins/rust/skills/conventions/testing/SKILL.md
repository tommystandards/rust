---
name: testing
description: Use when planning, placing, moving or reviewing Rust tests, deciding between unit and integration coverage, or organising tests.rs, tests/it, platform cases or shared fixtures.
metadata:
  covers-files: ["**/*.rs"]
  loads-on: {write: tests/it/export.rs}
  not-on: {write: src/export.py}
---

# Rust testing

Owns the choice of test boundary and the layout of Rust test suites.

Choose the smallest boundary that can expose the failure.

- [Unit tests](../unit-tests/SKILL.md) exercise a module's behaviour. For a new suite, end the module with `#[cfg(test)] mod tests;` and put the body in its child file, such as `src/card/tests.rs` for `src/card.rs`. Keep one tests child. If both crate roots would load the same `src/tests.rs`, put each suite under its subject module. Existing inline suites may stay at the end (RS009).
- [Integration tests](../integration-tests/SKILL.md) exercise the public API, executable or wiring between real components. Group them by area under one test target, `tests/it/main.rs` (RS009).

Keep platform cases with their subject. A [platform module](../project-layout/SKILL.md#platform-code) passes its platform condition to its children. In a shared suite, gate only the cases and helpers that need it.

## Check

Check which defect each boundary can expose. When extracting a suite, check relative fixture paths and compare the tests discovered by `cargo test -- --list` before and after the move.
