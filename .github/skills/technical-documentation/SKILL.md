---
name: technical-documentation
description: "Use when: writing or reviewing README files, architecture notes, API documentation, examples, diagrams, comments, plans, release descriptions, or developer guides."
---

# Technical Documentation

## Core rule

The best documentation is the code that expresses its meaning directly. Documentation should explain relationships, constraints, and decisions that the code cannot reveal in a short reading.

Use documentation to reduce a reader's required effort, not to repeat every declaration or restate implementation details.

## Be concise and direct

Use simple language and short paragraphs. Prefer active voice and concrete statements.

Remove:

- Marketing language.
- Repeated introductions.
- General claims without a result or example.
- Details that do not change a reader's decision or understanding.
- Planned behavior written as an existing feature.

Keep complex material compact. Split it into clear sections only when the split improves scanning and understanding.

## Separate present, future, and limitation

Label documentation status accurately:

- What exists and works.
- What is partially implemented.
- What is planned.
- What is intentionally unsupported.
- What is temporary or may change.

Use labels such as "planned", "temporary", or "limited" where an existing description could be mistaken for a ready API.

Do not derive style guidance or architecture rules from TODOs or unfinished code.

## Start with the mental model

For architecture or library documentation, begin with:

1. Purpose.
2. Main components or responsibilities.
3. Their relationship or data flow.
4. The lifecycle or sequence that affects correctness.
5. Practical examples.
6. Detailed reference only when needed.

For a short guide, keep only the purpose, required steps, and relevant caveats.

## Use diagrams when they clarify relationships

Add a diagram for a flow, lifecycle, ownership boundary, or component relationship that is harder to infer from text.

Keep diagrams small and aligned with the documented behavior. Prefer labels that state responsibilities and direction. Remove decorative detail.

Do not replace a clear short explanation with a large diagram.

## Use examples deliberately

An example should demonstrate a real use, not every feature.

Good examples:

- Show the ordinary path first.
- Use exact names and valid syntax.
- Include setup or cleanup when it affects the result.
- Separate minimal usage from advanced customization.
- Reveal hidden assumptions or limitations nearby.

Use generic examples for reusable guidance. Do not tie a skill or general rule to repository-specific names, paths, APIs, or source locations.

## Document contracts, not only mechanics

Explain:

- What a component owns.
- What depends on it.
- When failures or absence are expected.
- Which values or operations require caller action.
- What ordering is significant.
- What behavior is replaceable.

Make the important trade-off visible. For example, state why a concrete API is simple or why a customizable API needs additional parameters.

## Keep documentation scoped

Place a rule next to the work it governs:

- Module rules with module documentation.
- Build rules with CMake documentation.
- API behavior with the public API.
- Development workflow rules with the developer guide.

Avoid global prose that is not usable outside its project context.

## Review for reader effort

Before finishing documentation, ask:

- Can the reader find the goal in a few seconds?
- Does the first example show the normal use?
- Are implementation plans clearly separated from existing behavior?
- Are diagrams and examples doing useful work?
- Is every section needed by the reader?
- Can a new reader understand the main contract without reading all the implementation?
- Does the wording force one naming system onto a project that already has a coherent one?

## Documentation style

Unless the project specifies another language, write skills and developer-facing documentation in English.

Use short, technically precise sentences. Explain jargon once when it is necessary. Do not use broad technical metaphors unless they improve the explanation.
