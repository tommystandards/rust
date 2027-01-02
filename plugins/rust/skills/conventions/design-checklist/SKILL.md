---
name: design-checklist
description: Use when writing or reviewing the design of a Rust change, to check that it decides crates, modules, domain types, ports, errors, dependencies and tests before any code.
metadata:
  covers-new-files: ["designs/**/*.md"]
  loads-on: {create: designs/export.md}
  not-on: {create: docs/export/README.md}
---

# Rust design checklist

Owns what a design for Rust code must decide.

`design:levels` says which work needs a design and `design:approach` how much of this list each level answers. Answer each decision in the design, not the requirements, following the linked convention, or say why it doesn't apply.

Answer in Rust what belongs in the key code `design:approach` names: the module tree, and the types, port traits, signatures and error enums the rest of the change depends on, with `…` for a body the build fills in. Answer the rest in as few words as each item allows.

```text
src/
  domain/report.rs  # changed: Report::rename, and Name with its length rule
  cli.rs            # changed: the `rename` command
```

```rust
/// 1 to 80 characters.
#[derive(Debug, Clone, PartialEq, Eq, Hash)]
pub(crate) struct Name(String);

impl Name {
    pub(crate) fn parse(text: &str) -> Result<Self, NameError> { … }
}

#[derive(Debug, thiserror::Error)]
pub(crate) enum NameError {
    #[error("a report name can't be empty")]
    Empty,
    #[error("a report name has at most 80 characters, not {0}")]
    TooLong(usize),
}

impl Report {
    pub(crate) fn rename(&mut self, name: Name) -> Result<(), RenameError> { … }
}

#[derive(Debug, thiserror::Error)]
pub(crate) enum RenameError {
    #[error("a published report keeps its name")]
    Published,
}
```

## Structure

- **Crates.** One package, or a workspace for a concrete reason (compile parallelism, isolating a heavy dependency, a second binary, publishing), split by subsystem. [Project layout](../project-layout/SKILL.md)
- **Modules.** Describe each new module and its responsibility in one sentence. Identify the owner of each changed decision, the operations its callers use and where the modules live. [Modularization](../modularization/SKILL.md) and [project layout](../project-layout/SKILL.md)
- **Visibility.** Which items are exported, private or `pub(crate)`. [Project layout](../project-layout/SKILL.md)
- **Wiring.** What `main` reads (input, configuration, the clock) and which adapters it builds and passes in. [Project layout](../project-layout/SKILL.md)
- **Names.** Show each new type as callers use it and check the path against the naming rules. [Naming](../naming/SKILL.md)

## Domain types

- **Values.** For each value with an invariant: the newtype, the invariant, the fallible constructor and its error enum. [Domain design](../domain-design/SKILL.md#values)
- **Entities.** For each entity: its typed ID (`TypedUuid<Self>` when assigned before the store sees it, `Id<T>` when the store assigns it) and the private fields its getters expose. [Domain design](../domain-design/SKILL.md#entities)
- **Aggregates.** The root, the children it owns by value and the aggregates it holds by ID; every change that can break an invariant is a method on the root. [Domain design](../domain-design/SKILL.md#aggregates)
- **State.** For each lifecycle: the variants with their data, and the transitions as methods returning a result. [Domain design](../domain-design/SKILL.md#state)
- **Behaviour.** The type that owns each operation, by domain design's receiver order: a crate-owned type, a domain newtype, an extension trait; and which operations have no single receiver and stay free functions. [Domain design](../domain-design/SKILL.md#behaviour); [extension traits](../extension-traits/SKILL.md)
- **Events.** The state changes another module or a published contract reacts to, who reacts, and which raise no event. [Domain design](../domain-design/SKILL.md#domain-events)

## Boundaries

- **Ports.** Each port trait with the external boundary or several real implementations it stands for; whether any exists only to be mocked; which values (such as the current time) are read at the entry point and passed in. [Project layout](../project-layout/SKILL.md)
- **Wire and row types.** For each adapter, the wire or row types it owns and how they convert to domain types at the edge; whether any domain type derives serde traits. For each program it starts or whose commands it judges, the typed operations. [Project layout](../project-layout/SKILL.md); [command lines](../code-style/SKILL.md#command-lines); [dependency selection](../dependency-selection/SKILL.md)
- **Storage.** When storing data: the selected persistence plugin, the operation owning each transaction, how storage failures map to not found, conflict and unavailable, the migration that applies, and how an entity is restored. [Persistence](../persistence/SKILL.md); [domain design](../domain-design/SKILL.md#entities)

## Errors

- **Error enums.** One error enum per fallible operation with its outcomes as variants; how a lower error crosses each layer (in a variant naming what failed, with the cause as source); which operations share an enum because their outcomes are identical. [Error handling](../error-handling/SKILL.md)
- **Panics.** Every state treated as impossible and why it cannot occur; which failures a correct program can meet and so return a result. [Error handling](../error-handling/SKILL.md)

## Dependencies

- **Crates compared.** For each general-purpose need (parsing, IDs, errors, arguments, dates, serialisation): the crates surveyed on crates.io with latest release, recent commits and direct dependents, the one chosen and why, or `no crate found`; whether an unreleased crate is pinned to a full commit. [Dependency selection](../dependency-selection/SKILL.md)

## Tests and toolchain

- **Tests.** For each acceptance case, name the observable outcome, the test boundary and any real adapter, in-memory fake or storage engine it needs. [Testing](../testing/SKILL.md); [persistence](../persistence/SKILL.md)
- **Toolchain.** Whether the change touches the edition, toolchain pin, `rust-version`, feature flags or the CI gate, and whether it needs `unsafe`, which crates forbid. [Toolchain](../toolchain/SKILL.md)

## Check

Check that each decision is answered or marked not applicable, following its linked convention, and that the key code answers in Rust those the build must get right.
