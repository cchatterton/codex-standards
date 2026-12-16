# WordPress Function and Source Library Standard

## Purpose and Scope

Use this standard for reusable WordPress PHP functions, classes or snippets that a site, theme, MU plugin or plugin includes. A source library is not an installable WordPress plugin merely because it calls WordPress APIs or registers hooks. Use the [plugin standard](WP_plugin_standards.md) only when the deliverable is an installable plugin package. For editor blocks, also use the [block standard](WP_block_standards.md). The [general development standards](Codex_development_standards.md) always apply.

Do not invent a plugin author, main plugin header, `readme.txt`, updater integration, plugin ZIP or controller catalogue entry for a standalone source repository. If the task asks to preserve supplied code as-is, keep a verifiable baseline and put review notes or proposed changes in separate files or commits.

## Repository and Documentation

- Keep one clear purpose per file or small group of files. Follow the existing layout; do not impose the plugin scaffold on a source library.
- In `README.md`, explain what each component does, its WordPress/PHP requirements, dependencies such as ACF, how the host project loads it, and the public API or hooks it exposes. Describe only integration steps that have been implemented and checked.
- Keep the original author attribution and copyright notices. Declare a repository licence only when its terms and the right to apply them are known; do not invent ownership or relicense third-party material.
- Document compatibility constraints and important side effects, including hooks, global state, database writes, output, and cache behaviour.

## Implementation

- Prefer clear, project-specific names or namespaces for public functions, classes, hooks and constants. Preserve established public names where callers depend on them; change them only with a migration plan.
- Guard loading where necessary to avoid redeclaration. Register hooks at a predictable time and avoid work or output merely from including a file unless that behaviour is part of its documented contract.
- Validate and sanitise untrusted input; escape values at the output context. Check capabilities and nonces for writes. Use WordPress APIs and filters where they fit the existing design.
- State supported PHP and WordPress versions based on actual requirements. Do not add syntax or APIs that exceed the declared minimum without updating and testing that minimum.
- Keep dependencies explicit. If optional integrations are missing, fail safely and preserve the host project's normal behaviour.
- For caches, define whether storage is request-local, persistent object cache or transient; initialise enablement and TTL; key by all output-affecting context or bypass unsafe cases; and define expiry or invalidation. Cache hits must not emit debug output.

## Validation and Delivery

- Apply the [Codex testing standards](Codex_testing_standards.md), assessing the risk and effects on the host project. Test changed public hooks and APIs against representative callers and check any affected persistent writes, permissions and failure paths.
- Run PHP syntax checks on changed files. Test meaningful behaviour in WordPress, including missing dependencies, repeated inclusion, input validation, and any cache hit, expiry or invalidation paths touched by the change.
- Compare against the supplied source when exact preservation was requested. Record what was tested and what needs a host-site check.
- Commit and push repository changes under the established workflow. Use version tags or releases when the source library already has a distribution process or the task asks for one; do not substitute the plugin ZIP, update-controller or catalogue workflow.
- Do not claim production readiness for an unchanged source snapshot with known defects. Keep those defects visible until a fix is requested and verified.
