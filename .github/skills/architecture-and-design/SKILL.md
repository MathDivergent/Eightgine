---
name: architecture-and-design
description: "Use when: designing modules, APIs, abstractions, subsystem boundaries, extension points, lifecycle order, dependency contracts, or reusable library components."
---

# Architecture and Design

## Core rule

Prefer simple code that a person can understand at first reading. Judge simplicity by the number and visibility of dependencies and relationships, not only by line count.

## Separate intent from implementation

- Describe what a boundary promises before describing how it works.
- Keep contracts, platforms, implementations, modules, and application policy in distinct responsibilities.
- Let each implementation reveal its own details behind a stable or replaceable boundary.
- Make dependencies and their direction visible. Avoid relying on hidden state, implicit registration, or an undisclosed ordering rule.

## Use contracts to control relationships

Before adding a shared component, define:

1. The responsibility it owns.
2. The operations or facts another component depends on.
3. Which values represent success, absence, and failure.
4. What resource or lifecycle ownership the component has.
5. Which behavior is replaceable and which behavior is fixed.

Keep contracts narrow enough to understand and broad enough to support real implementations. Do not expose implementation details only because they exist.

## Choose the smallest fitting design

Use an open extension point for a part of the architecture that is expected to receive independently developed implementations, replacement backends, or named future variants.

Use a direct conditional or fixed implementation for a small closed choice that is unlikely to grow. Still preserve the local contract and keep the conditional near the responsibility that owns the choice.

Do not use extensibility as a cosmetic goal. If the set of cases is known and stable, an explicit branch can be clearer than a framework.

## Abstract when a future need is clear

Invest early in reusable abstractions when a plausible future need can be named and is likely to share real behavior.

A good abstraction:

- Removes repeated behavioral responsibility.
- Defines a clear replacement or customization point.
- Preserves an understandable default path.
- Makes its purpose visible in names and type relationships.

Avoid abstraction that only anticipates an unspecified future. Introduce it when named needs, repeated behavior, or an established extension boundary justify the extra relationship.

## Library design

For reusable libraries, offer both a direct concrete path and a focused customization path when both are useful.

- Prefer composable pieces when users need to combine behaviors or replace one internal mechanism.
- Prefer a simple concrete API when the added generality would obscure normal use.
- State the trade-off between convenience and flexibility.
- Keep declarations and implementations organized so the default use remains easy to find.

Templates and customization parameters should reduce a real limitation. Remove wrappers, indirection, or policies that do not change behavior for the caller.

## Model lifecycle and ownership

When operations must happen in order, make the phases explicit:

- Creation or loading.
- Registration or resolution.
- Start or activation.
- Active processing.
- Stop or deactivation.
- Cleanup or unloading.

Perform reverse-order cleanup when resources or components are acquired in dependency order. Keep the lifecycle sequence close to the code that owns it.

Do not hide order in scattered side effects. If order affects correctness, document the responsibility and encode it visibly.

## Preserve context-specific conventions

Do not impose one naming or formatting system across unrelated codebases or subsystem dialects. Follow the conventions already established by the project being changed.

Keep each subsystem coherent internally. Preserve meaningful prefixes or suffixes when they communicate ownership, role, or compatibility across that subsystem.

## Decision check

Before accepting a design, ask:

- Can a reader understand the responsibility after one pass?
- Is the dependency direction explicit?
- Does the contract explain failure and ownership?
- Does the abstraction solve a named need?
- Is the extension point located at the real boundary?
- Does each extra relationship earn its complexity?

Do not turn TODOs, placeholders, temporary implementations, or unfinished code into architectural principles.
