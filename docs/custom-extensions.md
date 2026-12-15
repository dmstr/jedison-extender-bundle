<!-- file generated with AI assistance: Claude Code - 2026-12-14 22:31:12 UTC -->

# Custom extensions

[Documentation index](README.md) · [Package README](../README.md)

The editors the bundle ships, and how an application adds its own to the same catalogue.

## Layout

```
jx/
  core/       one extension: editors any API can use (always on)
  <library>/  one extension per shipped library, switched on in the configuration
  _shared/    what editors are built from; served, but not an extension
```

## The core extension

| Schema | Editor |
|---|---|
| `format: iri-reference` + `x-collection` | type-ahead single reference |

- `core` loads Awesomplete itself, and the module only resolves once it is there, like Jedison's own plugin editors. A host's own `Awesomplete` global is reused.
- A stored value is shown by its label: an IRI is fetched as an item, a bare id is tried as `<collection path>/<id>` and else searched through `x-search-property`. Until then, and when nothing is found, the raw value is shown. Labels are cached per `x-collection` and value; the stored value is the tooltip of the shown label.
- Focusing or clicking a field that has a value lists all options, not only the one shown, and selects the text so typing replaces it. Text that is typed but not picked is dropped on blur and the stored value is shown again.
- A button next to the input clears the value (label key `clear`); it is hidden while the form is disabled.
- When the host passes `resolveLink(iri, schema)`, a link to the referenced record sits next to the input, also in a disabled form (label key `openReference`).

## Adding an application extension

Editors shaped by one domain do not belong in the bundle. They belong in the application that owns the schemas, as its own extension: a directory with a `manifest.json` under a configured [`paths`](configuration.md#paths) entry. It appears in the same catalogue, and a front end loading both cannot tell which repository either came from.

```
jx/
  my-editors/
    manifest.json
    index.js
```

```json
{
    "version": "1.0.0",
    "jedison": "^1.22.1",
    "module": "index.js",
    "description": "Editors for our own schemas."
}
```

| Manifest field | Meaning |
|---|---|
| `version` | version of the extension, listed in the catalogue; independent of the Composer package version |
| `jedison` | supported Jedison range; hosts check it before they import the module |
| `module` | entry module relative to the directory, default `index.js` |
| `description` | one line for the catalogue |
| `libraries` | optional list of shipped third-party code (`name`, `version`, `license`); not listed in the catalogue |
| `name` | optional and not read: the catalogue name is always the directory name |

A directory whose manifest is not valid JSON is skipped. The manifest is the single source of the version and the Jedison range: the module must not export `name`, `version` or `jedison`, or the two would drift. The bundle's guard tests check this for its own extensions.

The directory name must match `_?[a-z0-9][a-z0-9-]*` (lowercase letters, digits and `-`). The catalogue lists any directory with a manifest, but the file route only serves names of this form, so a module of a directory such as `My_Editors` would be advertised and answer 404.

The entry module exports `register(Jedison, host, options)` as its default and returns `{ editors, constraints }`, as described in [host-integration.md](host-integration.md#the-register-contract). It must not import Jedison itself, and it must hold nothing tenant- or user-dependent, because the route is public. Only `.js`, `.css` and `.png` files are served.

## `jx/_shared`: building blocks over HTTP

`jx/_shared` is public API, not internals:

| Module | What it gives you |
|---|---|
| `collection-source.js` | `CollectionSource`: loads options from `x-collection`, follows `hydra:view`, resolves `{{ alias.value }}` placeholders against sibling fields and reloads on `x-watch` changes. Plus `compileCollectionUrl` and `resolveInstancePath` for editors that need only the URL. |
| `labels.js` | `defaultLabels`, `resolveLabels(overrides)` and `collectionHint(labels, meta, shown)`: the wording catalogue and the hint line every collection-backed editor shows. |

`load-library.js` (`ensureGlobal`, `loadScript`, `loadStylesheet`) is served from the same directory and used by the library extensions.

An application's editor imports them over HTTP, relative to its own module URL:

```js
import { CollectionSource } from '../_shared/collection-source.js'
```

The browser resolves that against `/ui-extensions/<your-extension>/`, so the request that reaches the server is `/ui-extensions/_shared/collection-source.js`; no `../` travels over the wire. Two consequences: on the file system there is no `_shared` next to your extension, so a bundler or any tool that resolves imports on disk fails on that import; and renaming anything in `_shared` breaks consumers that never name this bundle in their own code.

## Schema keywords

The collection-backed editors read these keywords from the node that carries `x-collection` (for an array field, `items`):

| Keyword | Meaning |
|---|---|
| `x-collection` | collection URL, may contain `{{ alias.value }}` placeholders |
| `x-watch` | `{alias: target}`, the fields the placeholders refer to |
| `x-label-property` | member property shown to the user, dot path allowed, default `name` |
| `x-value-property` | member property stored as the value, default the member's `@id` |
| `x-search-property` | `core` IRI editor: property the type-ahead searches, default `x-label-property` |
| `x-collection-page-size` | page size, default 200 |
| `x-collection-max-pages` | maximum pages followed, default 5 |

## Writing your own editor: three things Jedison decides for you

Each of these produced a working-looking widget with a wrong behaviour, and none of them raised an error.

**You do not own `disabled` on your own controls.** `refreshDisabledState()` walks every `button, input, select, textarea` in the editor's container and removes `disabled` unless the field itself is disabled or read-only. A plain `button.disabled = true` survives only until the next refresh, and refreshes happen on every value change. The documented opt-out is the `always-disabled` attribute: set and remove that, and set the property alongside only so the change takes effect before the next refresh. Without it a pager's buttons sat enabled on a single-page result and did nothing when clicked.

**After `setValue()` the focus is on `BODY`**, not on the control the user just operated, whether or not the element survives the re-render. A keyboard handler bound to your own subtree (an Escape that closes a panel, say) never sees the key, so it belongs on `document`; and unless you restore the focus yourself, every interaction sends Tab back to the start of the document, which makes a multi-select unusable by keyboard.

**Render from the value, never from the option cache.** In a cascade the options change underneath an existing selection. Chips, ticks and counters read from the instance value, so a chosen entry stays visible even while it is absent from the freshly loaded page.

## Two rules that fail silently when broken

**`x-watch` targets should be relative** (`otherField`, `../otherField`). The same schema is rendered in two shapes: standalone, its fields sit at the document root; a host that wraps form fields in an envelope, for example under `variables`, moves them to `#/variables/otherField`. A relative target is resolved against the editor's own position and works in both; an absolute one (`#/...`) is used as written and is wrong in one of them. Watching a path that does not exist never fires, so the dependent list never reloads.

**Every alias referenced in a template is implicitly required.** If one is blank, no request is made at all. Without that guard an empty selection compiles to `?filter=`, which under the usual "empty means unfiltered" semantics returns the entire collection as a plausible-looking list. Servers should close the same hole from their end by treating a present but empty multi-value filter as "nothing selected". Placeholders are written dotted (`{{ alias.value }}`), which also keeps them out of reach of server-side template substitution that matches bare identifiers.

See also: [host-integration.md](host-integration.md), [configuration.md](configuration.md), [libraries.md](libraries.md).
