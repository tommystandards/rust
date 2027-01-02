---
name: unit-tests
description: "Use when writing, changing or reviewing a Rust unit test in src/, including a #[test] in mod tests or tests.rs, a module fixture, an in-memory fake or an assertion about a state change."
metadata:
  covers-files: ["**/src/**/tests.rs", "**/src/**/tests/**/*.rs"]
  covers-text: {"**/src/**/*.rs": ["#[test]", "#[test_case", "#[cfg(test", "#[cfg(all(test", "#[cfg(any(test", "#[tokio::test", "#[sqlx::test", "#[rstest"]}
  loads-on: {write: src/export.rs, text: "#[test]"}
  not-on: {write: tests/it/export.rs, text: "#[test]"}
---

# Rust unit tests

Owns how to exercise a Rust module in isolation. [Testing](../testing/SKILL.md) owns suite placement.

Name each case for the behaviour under its starting condition. Build the smallest state that distinguishes the expected outcome from the likely mistake. Keep values that decide the outcome visible in the case when sharing setup.

Use the child module's access to construct private fixtures. Exercise the operation its caller uses. When a refusal must preserve state, assert both the specific error and the state left behind.

Use an in-memory fake for an existing port when the test needs to control a response. Record calls only when their order, count or absence is part of the contract.

## Check

Check that the case fails for the wrong outcome even if the operation returns another error, and that changing an internal helper without changing behaviour leaves the case intact.
