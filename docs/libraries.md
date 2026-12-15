<!-- file generated with AI assistance: Claude Code - 2026-12-14 22:31:12 UTC -->

# Library extensions

[Documentation index](README.md) · [Package README](../README.md)

Jedison ships editor classes for several third-party libraries (date picker, input masks, rich text, code editor, ...) but not the libraries themselves; such an editor only resolves when its library exists as a browser global. The bundle ships the libraries, each as an extension of its own under `jx/<name>/`. The editor classes come from Jedison, the bundle only provides the library, so a schema with the matching `x-format` renders with that editor as soon as the extension is loaded.

Enable the libraries in [`core.editors`](configuration.md#coreeditors). A library that is not enabled is not listed in the catalogue and its files answer 404.

## Formats, versions and licenses

| `x-format` | Schema type | Extension | Library (global) | Version | License |
|---|---|---|---|---|---|
| `flatpickr` | string | `flatpickr` | flatpickr (`window.flatpickr`) | 4.6.13 | MIT |
| `imask` | string, number | `imask` | IMask (`window.IMask`) | 6.6.3 | MIT |
| `awesomplete` | string | `core` (always on) | Awesomplete (`window.Awesomplete`) | 1.1.7 | MIT |
| `quill` | string | `quill` | Quill (`window.Quill`) | 2.0.3 | BSD-3-Clause |
| `jodit` | string | `jodit` | Jodit (`window.Jodit`) | 4.2.50 | MIT |
| `ace` | string | `ace` | Ace (`window.ace`) | 1.32.9 | BSD-3-Clause |
| `raty` | number | `raty` | Raty (global class binding `Raty`) | 4.3.0 | MIT |
| `choices` | array | `choices` | Choices.js (`window.Choices`) | 11.2.4 | MIT |
| `tom-select` | array | `tom-select` | Tom Select (`window.TomSelect`) | 2.7.0 | Apache-2.0 |

The `x-format` values were checked against Jedison 1.31.1; the library extensions declare `^1.22.1`, `core` declares `^1.17`. Options go in the matching `x-<format>` keyword (`x-flatpickr`, `x-quill`, ...), see the Jedison documentation of the editor. The two array editors (`choices`, `tom-select`) also require `uniqueItems: true` and an `items` type of string, number or integer.

Every extension lists what it ships in its manifest (`libraries`: name, version, license), and the license files sit next to the code in `vendor/`.

## A library the host already has

An existing global is reused, never loaded twice and never reconfigured: a host that brings its own flatpickr keeps its instance, and the extension adds nothing. Where the bundle would tune a library after loading it (Ace's base path and workers, Jodit's source view), it does so only when it loaded the library itself.

- **Raty** declares `class Raty` at the top level of a classic script, which creates a global binding but no property of `globalThis`. Its module therefore checks `typeof Raty`, as Jedison does.
- **AMD loaders.** On a page with an AMD loader (`define.amd` is set, for example by RequireJS), UMD files register with the loader and do not set the global. The extension then throws an error that names the script and the loader, instead of leaving an editor that silently never resolves.

## Notes per library

### flatpickr

Ships its locale files under `vendor/l10n/`; none is loaded by default. Configure them with [`core.locales`](configuration.md#corelocales): the module loads the configured files after the library is in place, skips a locale that is already registered in `flatpickr.l10ns` (so a host's own flatpickr and its locales are left alone), and throws if a file did not register. Set `locale` in `x-flatpickr` as usual. Loading `/ui-extensions/flatpickr/vendor/l10n/<locale>.js` yourself, after the extension, also works.

Not accepted are `ar-dz` (registers `ar`), `ga` (registers `hr` and would overwrite Croatian), `ms` (registers nothing), `sr-cyr` (registers `sr`) and `zh-tw` (registers `zh_tw`): in 4.6.13 these files do not register under their own name. Locale files are UMD and read `window.flatpickr`; with an AMD loader on the page they register with the loader instead, as described above.

`index.js` and `index.js?locales=de` are two module instances in the browser. That is harmless, because loading is idempotent.

### ace

Ships the modes text, json, javascript, html, css, markdown, xml, yaml and sql, and the themes chrome (the default), github, github_dark, monokai and tomorrow. Any other mode or theme answers 404 and Ace falls back to plain text. Workers (syntax checks) are off, because none are shipped.

### jodit

The fat build: languages, icons and plugins are in two files. Jodit's "source" button would fetch Ace and a beautifier from a public CDN by default; when the bundle loads Jodit it switches the source view to a plain textarea (`sourceEditor: 'area'`, `beautifyHTML: false`).

### quill

Ships the snow theme; the schema has to ask for it with `"x-quill": {"theme": "snow"}`.

### raty

Supports the image mode only (`starType: 'img'`, the default). The star images are served from `vendor/images/`, and a schema's `x-raty.path` still wins. The font mode (`starType: 'i'`) is not supported.

## Maintenance status

Pinned versions say nothing about a library's health. As checked for 0.3.0 (2026-11): flatpickr has had no release since 2022-04 and is unmaintained, Awesomplete had its last release in 2024-07 and raty-js in 2024-04. They are shipped because Jedison's editors target them; check the upstream issue trackers before relying on them for new work. How a library is updated is described in [development.md](development.md#updating-a-vendored-library).

See also: [configuration.md](configuration.md), [host-integration.md](host-integration.md), [custom-extensions.md](custom-extensions.md).
