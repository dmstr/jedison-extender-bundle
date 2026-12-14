<!-- file generated with AI assistance: Claude Code - 2026-12-14 22:31:12 UTC -->

# Configuration

[Documentation index](README.md) · [Package README](../README.md)

The root key is `dmstr_jedison_extender`. Every key is optional; without configuration the catalogue lists the `core` extension only. The bundle reads no environment variables and prepends no configuration to other bundles.

## Full tree with defaults

```yaml
# config/packages/dmstr_jedison_extender.yaml
dmstr_jedison_extender:
    # Additional directories holding extensions; each subdirectory with a
    # manifest.json is one extension.
    paths: []
    core:
        # Libraries to activate, each delivered as its own extension.
        editors: []
        # Locale files to load per enabled library.
        locales: {}
```

`bin/console config:dump-reference dmstr_jedison_extender` prints the same tree with the info texts.

## `paths`

A list of directories. Each subdirectory holding a `manifest.json` is one extension; how to write one is in [custom-extensions.md](custom-extensions.md).

The bundle's own `jx/` directory is always searched first, then the configured paths in their order. On a name clash the first directory wins, so an application cannot shadow a shipped extension by accident. The one exception is a library extension that is not enabled: it is treated as absent, and an application extension of the same name from a later path is found. A configured directory that does not exist is skipped without an error.

## `core.editors`

The libraries to switch on, from the list in `Dmstr\JedisonExtender\Library::ALL`: `ace`, `choices`, `flatpickr`, `imask`, `jodit`, `quill`, `raty`, `tom-select`. Default: none. A library that is not enabled is missing from the catalogue and every file of it answers 404, so a host never downloads code nobody asked for. Listing a name twice is the same as listing it once.

Loading the configuration fails with an `InvalidConfigurationException` for:

- an unknown name ("Unknown library ... Available: ...");
- `awesomplete`, which is part of `core` and always on ("Awesomplete is part of core and always enabled; it must not be listed.").

What each library provides is in [libraries.md](libraries.md).

## `core.locales`

A map from library to a list of locales whose translation files the library's module loads, default empty. Today only flatpickr ships locale files (`jx/flatpickr/vendor/l10n/`).

```yaml
dmstr_jedison_extender:
    core:
        editors: [flatpickr]
        locales:
            flatpickr: [de, fr]
```

The catalogue entry of the library then carries the locales in its `module` URL, `/ui-extensions/flatpickr/index.js?locales=de,fr`; every other entry stays unchanged. A locale appears once however often it is listed, the order is kept, and an empty list is the same as no entry. The file route ignores the query, so content and `ETag` do not change.

The configuration is checked when the container is built. Rejected with an `InvalidConfigurationException` are:

- a library that does not exist in `Library::ALL`;
- a library that ships no locale files (no `vendor/l10n/` directory);
- locales for a library that is not enabled in `core.editors`;
- a locale name that does not match `^[a-z][a-z0-9_-]*$`;
- `index` (the collection file) and `default` (English, registers nothing);
- a locale without a file `vendor/l10n/<locale>.js`;
- a locale file that does not register under its own name. In flatpickr 4.6.13 these are `ar-dz`, `ga`, `ms`, `sr-cyr` and `zh-tw`, see [libraries.md](libraries.md#flatpickr).

The host has to import `entry.module` unchanged, with its query, because the module reads the locales from its own URL. A host that caches the catalogue sees a changed configuration only after it reloads it.

## Routes

The bundle registers no routes on its own; the application imports them:

```yaml
# config/routes/dmstr_jedison_extender.yaml
dmstr_jedison_extender:
    resource: '@JedisonExtenderBundle/config/routes.yaml'
```

A platform recipe may do this already (za7 applications, for example, get the import from the hrzg/za7-core recipe). Keep the routes without a prefix such as `/api`: front ends expect them at `/ui-extensions`, and an API firewall must not cover them.

| Route name | Path | Method |
|---|---|---|
| `dmstr_ui_extensions_index` | `/ui-extensions` | GET |
| `dmstr_ui_extensions_module` | `/ui-extensions/{name}/{file}` | GET |

Both routes are `stateless: true`. They usually fall outside a stateless API firewall and into a session-backed one; marked stateless, any use of the session in them is an error instead of a session started per request. Firewall, CORS and CSP requirements are described in [host-integration.md](host-integration.md#public-routes-and-the-firewall).

## Container parameters

| Parameter | Value |
|---|---|
| `dmstr_jedison_extender.paths` | the bundle's `jx/` followed by `paths` |
| `dmstr_jedison_extender.enabled_libraries` | `core.editors`, without duplicates |
| `dmstr_jedison_extender.library_locales` | `core.locales` without empty entries and duplicates |

## Services

The bundle wires its services itself; the application's `services.yaml` needs no entry. `Dmstr\JedisonExtender\Service\ExtensionLocator` finds extensions and resolves files, and `Dmstr\JedisonExtender\Controller\UiExtensionController` serves both routes. The locator can also be built by hand, `new ExtensionLocator()`, with no library enabled.

See also: [host-integration.md](host-integration.md), [libraries.md](libraries.md), [custom-extensions.md](custom-extensions.md).
