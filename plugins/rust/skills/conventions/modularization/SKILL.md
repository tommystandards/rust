---
name: modularization
description: Use when adding, changing or reviewing a decision in a Rust module, designing or reviewing a modular monolith, dividing responsibilities, changing cross-module calls, sharing contracts or lifecycle logic or writing or reviewing Rust adapters.
metadata:
  covers-files: ["**/src/**/*.rs"]
  loads-on: {write: src/export.rs}
  not-on: {write: tests/it/export.rs}
---

# Rust modularization

Owns the boundaries between capabilities in a modular monolith, the decisions each module makes and the contracts its callers use.

- Group decisions that change together under the capability that owns the state. Give each shared decision and reusable contract one owner in the module for its concept. This includes read-only queries and [lifecycle decisions](../domain-design/SKILL.md#state).
- Expose operations and outcomes through the owning module. Other modules call those operations instead of inspecting its storage or reproducing its transition rules. Keep dependencies acyclic. When two modules need each other to complete a workflow, identify which caller coordinates the work.
- Keep protocol-specific identifiers, message ordering and concurrency in the adapter that needs them. Share a contract when the implementations promise the same behaviour. Keep a capability specific to one implementation out of the contract others must satisfy.

For example, the CLI and a queue consumer both call `Job::cancel` to learn whether cancellation is still allowed. The queue consumer alone orders deliveries and acknowledges messages.

[Project layout](../project-layout/SKILL.md) covers files, visibility and wiring.

## Check

Trace each shared decision and contract from its callers to its owner, including operations that only read state. Can another module bypass that operation or decide the outcome independently? For each new or changed adapter, compare another implementation when one exists. Check that the same domain facts produce the same decision and that changing one protocol does not require the other to emulate it.
