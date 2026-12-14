<!-- file generated with AI assistance: Claude Code - 2026-12-14 22:31:12 UTC -->

# Upgrading

[Documentation index](README.md) · [Package README](../README.md)

Steps for the releases that need action. All other changes are listed in the [CHANGELOG](../CHANGELOG.md); 0.3.1 and 0.3.2 need none.

## 0.2.x to 0.3.0

- The IRI reference editor has a clear button. Its `title` and `aria-label` come from the new label key `clear` (default `Clear selection`); a host that translates the labels adds that entry.
- `core` loads Awesomplete itself, so a host no longer has to provide the `Awesomplete` global. A host that keeps providing it is reused as before.
- The libraries for Jedison's plugin editors are available as extensions. None is enabled by default; enable the ones you need in `core.editors`, see [configuration.md](configuration.md#coreeditors).

## 0.1.x to 0.2.0

- The IRI reference editor shows the label of a stored reference instead of the raw value.
- When the host passes `resolveLink(iri, schema)`, the editor links to the referenced record. The link's `title` and `aria-label` use the new label key `openReference` (default `Open referenced record`); a host that translates the labels adds that entry. Without the function no link is shown.

See also: [host-integration.md](host-integration.md), [configuration.md](configuration.md).
