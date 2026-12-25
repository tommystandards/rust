---
name: testing
description: "Use when writing, changing or reviewing Rust tests: #[test] functions, integration tests under tests/, their names, fixtures, fakes and layout."
metadata:
  covers-files: ["**/*.rs"]
---

# Rust testing

Owns unit and integration tests, their naming and layout, fixtures and fakes.

Put unit tests in a `#[cfg(test)] mod tests` at the bottom of the file they test, and integration tests in one binary, `tests/it/main.rs`, with a module per area (RS009). Test a [platform file's](../project-layout/SKILL.md#platform-code) code in that file, and keep any other test only one platform can run with its subject's tests, under `#[cfg]`. Give a test that needs a port a real adapter or an in-memory fake.

## Check

Check where each new test sits, and that any port it needs is a real adapter or an in-memory fake.
