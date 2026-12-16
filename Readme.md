# Codex Instructions

Before making any code changes, Codex must review and follow the development standards included in this repository.

## Choose the Applicable Standards

Classify the deliverable by what is installed or reused, not by whether its source contains PHP functions or a block. Read the [general development standards](Codex_development_standards.md) and [testing standards](Codex_testing_standards.md) for every task, then apply the relevant rows below.

| Deliverable | Use these standards |
| --- | --- |
| Reusable WordPress PHP functions, classes or snippets included by a project; no installable plugin bootstrap | [WordPress function standards](WP_function_standards.md). Do not require a plugin header, `readme.txt`, plugin ZIP, update controller or plugin release. |
| A custom WordPress editor block or block collection | [WordPress block standards](WP_block_standards.md). If it is shipped as an installable plugin, also use the plugin row. |
| An installable WordPress plugin, whether it contains functions, blocks or both | [WordPress plugin standards](WP_plugin_standards.md). For GitHub update delivery, also use the [plugin GitHub update standard](WP_plugin_github_update_standard.md). |
| A WordPress theme | Apply the [WordPress theme testing guidance](Codex_testing_standards.md#wordpress-themes), plus function/block standards where applicable. Follow the theme's own delivery process. |
| Salesforce unmanaged package | [Salesforce unmanaged package standard](SF_unmanaged_package_standards.md). |

Also apply [branding and UX standards](Branding_and_UX_standards.md) where user-facing or administrator-facing work is involved, plus any project-specific specification. A block pattern is not automatically a custom block type; use the existing project convention and the standard for its actual delivery package.

If a function or block is part of a plugin, plugin packaging, author, licence and release requirements govern the plugin. Function and block guidance still applies to the relevant implementation. A standalone source repository does not become a plugin merely because its code uses WordPress APIs.

## Order of Authority

When standards overlap, follow this order:

1. The current task specification
2. Project-specific standards
3. Applicable delivery standard (plugin or Salesforce package)
4. Applicable WordPress block or function standard
5. Branding and UX standards
6. General Codex development and testing standards
7. Existing codebase patterns

## WordPress Update Architecture

For GitHub-distributed Techn plugins, use TN Update Controller; for AlphaSys plugins, use AS Update Controller. Each controller is the sole provider for its own approved author catalogue from the declared GitHub owner, and both may coexist. Ordinary admin rendering must make zero updater metadata requests, including on cache misses. Client plugins expose controller install/activate/check actions and do not ship independent updaters. The update standard owns the detailed contract, release publication order, catalogue UI and guided migration requirements; read it before changing updater code. This architecture does not apply to standalone function or block source repositories unless they are packaged as plugins.

This is a target architecture, not a claim that the controller or migration releases are deployed. Follow the standard's controller-first rollout sequence.

## Working Rules

Codex must:

- Read the relevant standards before implementation
- Keep changes small, safe, and focused
- Follow the existing repository structure
- Use established naming conventions
- Avoid inventing scope
- Add automation only when explicitly requested and keep business configuration editable without code changes. See [Automation and Human Control](Codex_development_standards.md#automation-and-human-control)
- Avoid unrelated refactoring
- Avoid unnecessary dependencies
- Preserve existing behaviour unless explicitly instructed otherwise
- Apply security, accessibility, performance, and maintainability standards by default
- Classify change risk, execute applicable tests and satisfy the [release readiness gate](Codex_testing_standards.md#release-readiness-and-recovery) before publishing
- Complete the repository's applicable versioning, packaging, commit, push, and release workflow after making changes unless the task explicitly excludes release
- Treat a release blocker as an incomplete task: complete all safe steps, report the exact blocker, and never silently stop at local changes

## Compliance Check

Before finalising work, Codex must confirm that the solution has been checked against the applicable standards.

The final response should include:

- What was changed
- Which standards were applied
- Risk classification, actual test results and outstanding checks, following [test evidence and completion reporting](Codex_testing_standards.md#test-evidence-and-completion-reporting)
- The release status, including the published version or a clear reason no release was required
- Any known limitations or follow-up items

## Default Rule

If there is uncertainty, Codex should choose the safest, most maintainable option and avoid broad changes.
