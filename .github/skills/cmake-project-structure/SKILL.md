---
name: cmake-project-structure
description: "Use when: creating or reviewing CMakeLists.txt, CMake helper modules, target definitions, dependencies, platform configuration, build options, or source discovery."
---

# CMake Project Structure

## Structure policy

Keep repeated build policy in shared helpers or common configuration units. Keep individual module files focused on the target's own sources, includes, settings, dependencies, and output behavior.

A module description should answer: what is built, what it owns, what it depends on, and where it produces output. Shared policy should answer: how targets across the project consistently apply options, warnings, visibility, exports, and platform behavior.

## Separate platform policy from common policy

Identify platform-specific behavior at a narrow boundary.

- Select platform implementations explicitly.
- Keep the common target description platform-neutral.
- Centralize platform constants and output conventions only when several targets use them.
- Do not scatter repeated platform branches through every module file.

If a project supports a platform override, make the override explicit and keep the default selection beside the common policy.

## Use helpers for stable repeated behavior

Create a helper for a repeated operation only after the operation has a clear contract.

A good build helper:

- Has named arguments and predictable scope.
- Separates required values from configurable values.
- Applies one coherent policy.
- Warns clearly about missing inputs or ignored incompatible settings.
- Does not hide target ownership or dependency direction.

Do not turn a helper into a second build language that modules cannot read directly. The intent of each call should remain visible.

## Keep target declarations declarative

For each target, list the values that distinguish it:

- Target name and type.
- Public or private include boundaries.
- Source directories or source files.
- Compile definitions or options.
- Destination directories.
- Real dependencies.

Use stable target names and aliases. Avoid generating a target's purpose from a long, implicit chain of variables.

## Control dependency visibility

Use dependency scope to match the real relationship:

- Public when downstream targets need the dependency through headers or public API.
- Private when implementation depends on it without exposing it in the public contract.
- Interface for targets that provide configuration or usage requirements rather than a compiled implementation.

Warn or resolve incompatible scope choices instead of silently changing their meaning.

## Source discovery

Prefer explicit source lists when the source set is stable and should be reviewed. Use recursive discovery only when the project already accepts that discovery pattern and the source set can grow safely.

When discovery is used:

- Make source kinds explicit.
- Check missing or optional files deliberately.
- Keep generated files separate from authored sources.
- Do not let discovery hide accidental content inclusion.

## Configure build variants consistently

Apply build-type postfixes, output directories, and runtime policies consistently across targets.

- Define build variants once when they affect the whole project.
- Apply target-specific destinations only where needed.
- Keep debug, release, and platform-specific values visible.
- Avoid names that collide between build configuration and runtime output.

## Validate configuration behavior

CMake policy should make failures understandable.

- Check required environment values.
- Report missing targets or files with the target and path involved.
- Keep readonly or derived values distinguishable from configurable values.
- Prevent a helper from silently substituting a conflicting value.

## Review CMake changes

Ask:

- Is the repeated policy truly shared, or only shared by one current target?
- Can a reader identify this target's responsibility without opening the helper implementation?
- Are public and private boundaries correct?
- Does platform selection happen at one controlled boundary?
- Would changing a build variant update the project consistently?
- Is a missing file or target likely to produce a useful diagnostic?

Do not reproduce repository-specific target names or environment paths in a generic project.
