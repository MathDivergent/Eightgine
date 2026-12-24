---
name: cpp-human-readable
description: "Use when: writing or reviewing C++ headers and source files, C++ APIs, modules, interfaces, templates, comments, naming, ownership, or failure paths."
---

# C++ Human-Readable Implementation

## Primary goal

Write C++ for a human first and the compiler second. A reader should understand the role, ownership, and next step without reconstructing hidden behavior.

Use the local project style before introducing a new convention. Preserve coherent subsystem dialects and nearby patterns.

## Make names carry meaning

Use names that expose:

- Responsibility.
- Ownership.
- Data type or semantic category when it helps.
- Mutability and important state only when those details matter.
- The purpose of a parameter, especially in public interfaces.

Prefer a clear long name over a short name whose role is unclear. Reuse established names for established concepts; do not add alternate names for the same meaning.

Within an existing context, preserve meaningful naming families, prefixes, suffixes, or `_t` conventions. Do not transplant those rules into a subsystem that has another established dialect.

## Separate interface from implementation

Put public promises in headers or public API units. Keep implementation mechanics in source or private units.

An interface should make the intended behavior and ownership understandable without reading the implementation. It should include the operations callers are expected to use and the states callers must handle.

When intent and implementation are represented by separate constructs, keep the relationship obvious. Declaration, registration, implementation, and setup can be separate as long as the reader can trace the sequence.

## Expose meaningful steps

Structure functions around understandable operations:

1. Validate or establish the needed state.
2. Perform the primary responsibility.
3. Record or return success and failure clearly.
4. Clean up in a visible and predictable way.

Break a large operation into named steps when the names improve understanding. Do not extract several tiny helpers that only hide the same sequence.

Prefer visible control flow over abstractions that conceal a crucial branch or lifecycle phase.

## Make failure paths readable

Do not hide failure inside uncertain values or undocumented side effects.

Use the language mechanism that best communicates whether absence or failure is part of normal behavior. A result, optional value, error object, status, or exception should match the API's ownership and failure model.

At each public boundary, make it clear whether the caller must check, handle, release, or retry.

## Keep ownership visible

Make ownership explicit enough that the reader can identify:

- Which component creates a resource.
- Which component stores or owns it.
- Where it is released or transferred.
- Which cleanup may depend on execution order.

Prefer standard ownership types and lifetime rules over manual ownership encoded by convention. Do not use raw handles or pointers as ownership declarations unless the surrounding API already defines that model clearly.

## Use abstraction carefully

Templates and generic components are suitable when they remove meaningful duplication or provide a real customization point.

Before generalizing, identify:

- The stable behavior.
- The replaceable behavior.
- The ordinary call form.
- The actual constraints on types or values.

Keep the ordinary case direct. Move customization into a parameter, contract, helper, or separate specialization only when that improves the public or implementation design.

Avoid generic machinery that obscures a straightforward operation. Complexity must be useful to a reader or caller, not merely available to future developers.

## Write comments for decisions

Add a comment when it communicates:

- Intent or purpose.
- A constraint imposed by another component.
- Ownership or lifetime rules.
- Why a non-obvious branch exists.
- A limitation that affects correctness or portability.

Do not comment to restate the code or describe the mechanics already visible in names and signatures.

Mark incomplete behavior clearly, such as temporary behavior, missing configuration, or a known cleanup change. Do not present a TODO or placeholder as established style.

## Review for simplicity

When reviewing C++, ask:

- Does the first reading show the responsibility?
- Are important dependencies explicit?
- Can the reader identify ownership and failure handling?
- Are names more useful than shorter names nearby?
- Does each template or helper solve a real need?
- Is a direct implementation more readable than the abstraction?

Do not optimize for the fewest lines or the cleverest expression. Optimize for a reliable first understanding.
