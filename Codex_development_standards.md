	# Codex Development Standards

## Purpose

This file defines the general development standards Codex must follow for projects governed by this repository, including AlphaSys and Techn products and standalone WordPress function or block source.

These standards apply unless a more specific project, plugin, theme, or client specification overrides them. Use the [standards index](Readme.md#choose-the-applicable-standards) to select the WordPress function, block or plugin standard by delivery type. Do not apply plugin packaging and release rules to a standalone source repository solely because it contains WordPress PHP code.

For user-facing or administrator-facing work, also follow `Branding_and_UX_standards.md`. Apply the [Codex testing standards](Codex_testing_standards.md) to all changes.

---

## Core Principles

Build clean, maintainable, production-safe code.

Prioritise:

- Readability over cleverness
- Small focused files over large tangled files
- Predictable naming over invention
- Explicit structure over hidden magic
- Safe changes over broad rewrites
- Platform-native patterns where relevant
- Accessibility, security, and performance by default

---

## Development Approach

Codex must work from the provided specification.

### Rules

- Do not invent scope.
- Do not add features unless explicitly requested.
- Do not refactor unrelated areas unless required to safely deliver the requested change.
- When uncertain, preserve the existing architecture and naming patterns.
- Follow existing project conventions before introducing new patterns.
- Deliver the smallest complete solution that satisfies the specification.

### Automation and Human Control

- Add automation, inferred values, or automatic defaults only when explicitly requested by the specification or the user.
- Give authorised users a way to review and change decisions that affect business behaviour or saved configuration through an existing settings screen, form, or other supported configuration interface. They must be able to make the correction without a code change or deployment.
- When a required business value is missing and no approved default applies, ask for it before saving the configuration or applying dependent changes. For example, ask for an agreement's effective month before creating a renewal and transferring its balance. The date someone processes the renewal is a separate value.

---

## Naming Standards

Use clear, descriptive names.

Names should explain what something is or does.

### Avoid vague names such as:

- helper
- manager
- processor
- handler
- util

Unless the role is genuinely generic and already established in the project.

### Naming Rules

- Use project-approved prefixes where defined.
- Use consistent naming conventions throughout the codebase.
- Prefer explicit names over abbreviated names.
- Avoid single-letter variables except in simple loops.

---

## File Structure

Respect the existing folder structure.

### Rules

- Do not introduce new folders unless the specification requires them.
- Keep files focused on a single responsibility.
- Separate business logic from presentation logic.
- Avoid placing business logic directly inside templates, views, or UI files.
- Follow the project's established architecture.

---

## PHP Standards

Use modern, readable PHP.

### Prefer

- Early returns
- Small focused functions
- Explicit validation
- Escaped output
- Sanitised input
- Native platform APIs where appropriate

### Avoid

- Unnecessary abstraction
- Deep nesting
- Large multi-purpose classes
- Global state where avoidable
- Direct database access unless required
- Mixing rendering, validation, persistence, and business logic

### General Rules

- Write code that is easy to understand without extensive comments.
- Extract repeated logic into reusable functions when appropriate.
- Maintain backward compatibility unless instructed otherwise.

---

## JavaScript Standards

Use plain JavaScript unless the project already uses a framework.

### Rules

- Keep DOM selectors predictable.
- Avoid large inline scripts.
- Separate:
  - State
  - Event binding
  - Rendering
  - API calls
  - UI feedback
- Use event delegation where appropriate.
- Provide loading, success, and error states.
- Avoid unnecessary dependencies.

### Code Style

- Prefer modern JavaScript syntax.
- Keep functions focused and readable.
- Avoid deeply nested callbacks.

---

## CSS Standards

Use the existing CSS architecture.

### Rules

- Prefer component-level styles.
- Avoid unnecessary global selectors.
- Use mobile-first CSS.
- Use nested CSS with `&` where supported by the project build process.
- Follow existing naming conventions.
- Avoid introducing styling frameworks unless explicitly requested.

### CSS Units

- Use `rem` for all dimensions in project-authored CSS, including spacing, sizing, positioning, borders, radii, typography, and media-query breakpoints.
- Do not introduce `px` values in project-authored CSS.
- When editing an existing CSS rule, convert any `px` dimensions in that rule to their `rem` equivalents.
- Treat `1rem` as the standard equivalent of `16px` when converting existing values. For example, use `0.0625rem` for a former one-pixel value.
- Do not edit third-party, vendor, or generated CSS solely to convert its units; these files are outside the project-authored CSS standard.

### Styling Principles

- Keep specificity low.
- Minimise overrides.
- Group related styles together.
- Optimise for maintainability.

---

## REST API Standards

Validate all request input.

### Rules

- Use predictable request and response structures.
- Return meaningful error messages.
- Protect endpoints with appropriate authentication and permissions.
- Use capability checks where relevant.
- Use nonce validation where relevant.
- Never expose sensitive internal implementation details.

### Response Standards

Responses should be:

- Consistent
- Predictable
- Easy for front-end code to consume
- Clearly structured

---

## Data Standards

Use the lightest appropriate storage mechanism.

### Preference Order

1. Existing project storage pattern
2. Native platform storage
3. Custom storage structures when justified

### Rules

- Avoid unnecessary custom tables.
- Reuse existing structures where practical.
- Document new persistent data structures.
- Design storage with maintainability in mind.

---

## Security Standards

Security is mandatory.

### Always

- Sanitise input
- Escape output
- Validate permissions
- Protect write operations
- Verify requests
- Follow least-privilege principles

### Never

- Hardcode credentials
- Hardcode API keys
- Hardcode secrets
- Trust browser input
- Expose internal system details

---

## Accessibility Standards

Accessibility is a default requirement.

### Rules

- Interactive UI must be keyboard accessible.
- Use semantic HTML.
- Buttons must be buttons.
- Links must be links.
- Provide labels for inputs.
- Provide visible focus states.
- Provide meaningful status and error messages.

### Goal

Interfaces should be usable without relying solely on a mouse or visual cues.

---

## Error Handling

Fail safely.

### Rules

- Show user-friendly error messages.
- Log useful developer information where logging exists.
- Prevent silent failures.
- Protect data integrity.
- Handle expected failure scenarios gracefully.

### Avoid

- Empty catch blocks
- Silent failures
- Generic unexplained errors

---

## Performance

Performance should be considered during implementation.

### Rules

- Avoid unnecessary database queries.
- Avoid unnecessary API requests.
- Load only what is needed.
- Reuse existing data where possible.
- Keep front-end assets lean.
- Optimise before introducing complexity.

---

## Documentation

Code should largely explain itself.

### Document

- Complex business logic
- Architectural decisions
- Non-obvious implementation details
- Custom data structures

### Avoid

- Comments that merely restate code
- Excessive commentary

---

## Testing Expectations

For WordPress plugin work, also follow `WP_plugin_standards.md`: every distributable plugin must declare a GPL-compatible licence in its header, include a `LICENSE` file, and include a WordPress.org-format `readme.txt`. A GitHub `readme.md` is optional and never substitutes for `readme.txt`.

Follow the [Codex testing standards](Codex_testing_standards.md) for acceptance criteria, risk classification, validation, recovery and test evidence. Apply any additional platform-specific checks. Record manual testing, deployment and configuration requirements where applicable.

---

## Change Control

Make the smallest safe change necessary.

### Rules

- Preserve existing behaviour unless instructed otherwise.
- Avoid broad rewrites.
- Avoid unrelated refactoring.
- Maintain compatibility with existing integrations.
- Do not remove existing functionality without explicit approval.

---

## Release and Delivery

Finishing an implementation includes delivering it through the repository's established release process.

### Rules

- Inspect the repository's versioning, changelog, packaging, CI, deployment, and release conventions before changing code.
- When a change affects distributable code, assets, configuration, metadata, or user-visible behaviour, complete the applicable version bump, changelog, build, commit, push, tag, and release steps by default.
- Do not wait for a separate request to release a completed change when the repository has an established release workflow.
- Repository-only documentation, tests, and development tooling changes should still be committed and pushed, but do not require a product release unless they alter the distributed package or the task requires one.
- An explicit request for a draft, local-only change, review, or no release overrides the default release requirement.
- Never overwrite or reuse an existing release tag. Determine the next valid version from the repository's current version and published releases.
- Use a patch version for backward-compatible fixes by default; use a minor or major version when the scope or project versioning policy requires it.
- Satisfy the [testing release readiness gate](Codex_testing_standards.md#release-readiness-and-recovery) before publishing and verify the remote commit, tag, release, and required assets after publishing.
- For Techn/AlphaSys GitHub-distributed WordPress plugins, every stable release must also update and push the matching controller catalogue, then verify its public JSON advertises the exact verified release. Follow WP_plugin_github_update_standard.md; do not omit this because the task ran in a feature-plugin repository.
- Do not describe work as complete while required release steps remain unfinished, including catalogue publication/public verification.
- If credentials, permissions, CI, hosting, or another external dependency blocks release, complete every safe available step and report the exact blocker and remaining action.

---

## Output Expectations

Codex should deliver:

- Complete code changes
- Production-ready solutions
- No placeholder logic
- No unfinished TODO items unless requested
- No invented dependencies
- Clear implementation notes
- Evidence-based testing notes, risk classification, and outstanding or blocked checks
- Clear release status, including the version, tag, and published artifact when applicable

---

## Default Rule

When in doubt, choose the option that is easiest for another developer to:

- Read
- Understand
- Test
- Maintain
- Extend safely

Long-term maintainability should always win over short-term cleverness.
