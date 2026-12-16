# WordPress Block Standard

## Purpose and Scope

Use this standard when the deliverable defines a custom WordPress block type for the editor. Apply the [general development](Codex_development_standards.md) and [branding and UX](Branding_and_UX_standards.md) standards where relevant. If the block is shipped in an installable plugin, the [plugin standard](WP_plugin_standards.md) also governs that package, its author, licence and release. A standalone block source repository does not need plugin packaging solely because WordPress commonly loads blocks through plugins. A block pattern is not automatically a custom block type.

## Definition and Integration

- Use `block.json` as the canonical metadata for a custom block. Choose a unique, stable namespace and block name, and keep declared attributes, supports, scripts and styles consistent with the implementation.
- Register on the server from block metadata when supported by the project's WordPress baseline. Use one-block registration for a small block and the metadata-collection path when it fits a larger build and supported WordPress version. Keep the editor registration consistent with the same metadata.
- Place the block in the host project's existing theme or plugin structure. Document how it is loaded. Do not invent a plugin bootstrap, ZIP or update controller for source-only block work.
- Declare build dependencies and generated assets. Commit or package the files the host project actually needs at runtime, following that project's build convention.

## Editor and Front End

- Make editor controls understandable and keyboard accessible; use labelled inputs and visible focus. Use WordPress block APIs and native controls where appropriate.
- Keep saved markup and rendered output stable. For dynamic blocks, validate attributes and escape output in the correct HTML context. For static blocks, verify that editing and saving do not create avoidable validation errors.
- Load only needed assets. Avoid duplicate libraries and global styles that affect unrelated blocks or admin screens. Follow the host site's styling conventions on the front end.
- Handle missing data, optional integrations and malformed attributes without breaking the editor or page rendering.

## Validation and Delivery

- Apply the [Codex testing standards](Codex_testing_standards.md). Check representative existing content, malformed or missing attributes, relevant access controls and regressions in the host editor or theme.
- Verify insertion, editing, saving, reopening, front-end rendering and responsive behaviour in the supported WordPress version. Test any dynamic render callback and changes to existing saved content.
- Run the relevant build, syntax and lint checks. Record the tested WordPress/PHP versions and any host-specific steps.
- Commit and push under the repository's established workflow. When the block ships as a plugin, follow that plugin's full version, package and release process. For a standalone source block, use its own established distribution process instead.

## WordPress References

- [Block registration](https://developer.wordpress.org/block-editor/getting-started/fundamentals/registration-of-a-block/)
- [`block.json` metadata](https://developer.wordpress.org/block-editor/reference-guides/block-api/block-metadata/)
