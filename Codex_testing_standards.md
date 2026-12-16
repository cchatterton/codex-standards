# Codex Testing Standards

## Purpose and Scope

Apply this standard alongside [general development standards](Codex_development_standards.md), the applicable delivery standards and project specification. It applies to new code and changes to existing code, including AI-generated code. Test proportionately to the risk of the change; do not require a new framework or retrospective audit of unrelated code.

## Plan and Classify Risk

Before implementation, derive testable acceptance criteria from the specification. Identify expected behaviour, affected users and permissions, data changes, dependencies, failure paths and existing behaviour that must be preserved. Do not invent business rules; resolve decisions that block meaningful testing.

Classify the change by the highest credible consequence of failure, not its size. Record the reason and select applicable cases.

| Risk | Examples | Minimum validation |
| --- | --- | --- |
| Low | Copy, isolated styling, non-functional documentation | Inspect the change, run relevant checks and verify affected presentation or links. |
| Moderate | Blocks, settings, UI behaviour, ordinary feature changes | Low-risk checks plus functional tests for normal and invalid inputs and relevant regression tests. |
| High | Integrations, access permissions, persistent data, migrations, shared business logic | Moderate-risk checks plus representative runtime tests, relevant security and data integrity tests, dependency/failure scenarios and a recovery plan. |
| Critical | Payments, authentication, sensitive data exposure, irreversible or destructive operations | High-risk checks plus independent human review and demonstrated recovery in a safe environment before release. |

Escalate the classification when the context warrants it (for example, CSS that hides critical controls). Mark irrelevant checks as not applicable with a reason.

## Test Environments

- Use an isolated local, test or staging environment with representative platform versions, configuration, dependencies and user roles. Record what differs from production.
- Use synthetic, appropriately de-identified or explicitly approved test data. Use sandbox credentials and endpoints; prevent unintended real payments, email, webhooks or writes to production systems.
- Use production only for approved, non-destructive post-deployment verification. Do not run destructive or adversarial tests on live systems.

## Functional and Regression Testing

- Test the intended workflow end to end where relevant, not just isolated functions.
- Test expected input, missing or invalid input, boundary cases, unauthorised requests and dependency failures as applicable; verify useful failure responses and absence of unintended side effects.
- Re-run relevant existing tests and check adjacent workflows affected by the change. For a defect fix, retain a reproducible regression case.
- Prefer existing test tooling and reusable automated tests for repeatable business rules, integrations and regressions. Use documented manual tests when automation is impractical. Run applicable syntax, lint, build and static checks; these do not establish runtime correctness.
- Review AI-generated code and tests against the specification and platform APIs. Automated or AI-assisted review complements, but does not replace, execution or required human review.

## Data Integrity and Security

- For affected writes, compare actual stored state before and after tests. Verify only intended records and fields change, failures do not leave unsafe partial state, and existing data is preserved.
- Where applicable, test repeated submissions, retries, concurrent operations, missing dependencies and interrupted jobs. Verify deduplication or idempotency where an operation should execute only once, and reconciliation or safe recovery where atomic operations are not possible.
- Test relevant security boundaries with permitted and denied roles, including authentication, authorisation, ownership checks, request forgery protections, input validation and output handling. Verify unauthorised actions cannot read or change protected data, and errors/logs do not expose secrets.
- Review applicable static/security scan findings and relevant new or changed dependencies. Do not equate a clean scan with a secure implementation.

## WordPress Themes

For theme work, apply the general and branding/UX standards and the applicable block or function guidance. Use Theme Check where applicable and review its findings. Test activation or switching, editing and rendering representative content, templates, responsive layouts, accessibility, supported WordPress/PHP versions and relevant plugin compatibility. Verify that theme updates preserve existing content and expected customisations. Follow the theme repository's own release process, not the plugin packaging or update-controller workflow.

## Release Readiness and Recovery

- Validate the actual release candidate and associated upgrade/configuration steps as applicable. Identify rollback steps and data recovery implications before deployment; for high-risk changes, confirm the recovery plan is practical; for critical changes, exercise it safely.
- Fix and re-test release-blocking failures. Do not publish a stable release if a required check fails or cannot be executed, if required human approval is outstanding, or if a known material security or data integrity issue remains. Report the blocker and complete safe preparatory steps.
- Non-blocking limitations must be disclosed with a rationale; any exception to a required test must have explicit authorised approval and must not permit a known unsafe release.
- Retain the existing versioning, packaging, publishing, catalogue verification and deployment requirements for the applicable delivery type. Do not conflate a published artifact with a deployed or verified production system.
- Perform and record applicable approved post-deployment smoke checks when deployment is part of the task. If deployment is outside scope, provide the checks for the responsible operator and report them as pending.

## Test Evidence and Completion Reporting

Record concise, verifiable evidence in the existing project test records, PR, release notes or completion report rather than creating unnecessary files. Include:

- Change and source revision or release candidate; risk level and reason.
- Actual test environment and versions, relevant commands/checks or manual scenarios, expected and observed results.
- Status for each required check: Passed, Failed, Not run, or Not applicable (with reason). Include links to logs or test artifacts where available and safe.
- Known limitations, unverified compatibility, required human review or follow-up, and release readiness (Ready, Blocked, or Not applicable).
- Actual publication/deployment status separately from test readiness, including outstanding steps and ownership where known.

Never report code inspection, a proposed test, or an unexecuted command as a passed runtime test. Do not claim production readiness or completion when mandatory validation or delivery steps are outstanding.

## References

- [Wordfence: Building Custom WordPress Plugins and Themes: What to Test and Why (16 December 2026)](https://www.wordfence.com/blog/2026/12/building-custom-wordpress-plugins-and-themes-what-to-test-and-why/)
- [WordPress Developer Blog: Automated unit tests for plugins](https://developer.wordpress.org/news/2025/12/how-to-add-automated-unit-tests-to-your-wordpress-plugin/)
- [WordPress Theme Handbook: Testing](https://developer.wordpress.org/themes/advanced-topics/testing/)
