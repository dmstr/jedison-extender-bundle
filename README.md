<!-- file generated with AI assistance: Claude Code - 2026-08-26 -->

# dmstr/jedison-extender-bundle

[![Packagist](https://img.shields.io/packagist/v/dmstr/jedison-extender-bundle)](https://packagist.org/packages/dmstr/jedison-extender-bundle) [![Tests](https://github.com/dmstr/jedison-extender-bundle/actions/workflows/tests.yml/badge.svg)](https://github.com/dmstr/jedison-extender-bundle/actions/workflows/tests.yml) [![License](https://img.shields.io/packagist/l/dmstr/jedison-extender-bundle)](LICENSE)

Serves [Jedison](https://github.com/germanbisurgi/jedison) form editors from a Symfony API, so every front end that renders the API's JSON Schemas uses the same widgets from one source instead of a copy per front end. The bundle publishes a catalogue and the editor modules under `/ui-extensions`: a type-ahead editor for IRI references to a Hydra collection, shared building blocks for your own editors, and opt-in vendored builds of the third-party libraries that Jedison's plugin editors need (flatpickr, IMask, Quill, Jodit, Ace, Raty, Choices.js, Tom Select).

## Installation

Requirements: PHP >= 8.4, Symfony 7 with FrameworkBundle, Routing and Yaml; in the front end Jedison 1.17 or newer (1.22.1 for the library extensions). No database. The collection-backed editors read Hydra collections, as API Platform serves them.

```bash
composer require dmstr/jedison-extender-bundle
```

Symfony Flex registers the bundle. Without Flex, add it to `config/bundles.php`:

```php
Dmstr\JedisonExtender\JedisonExtenderBundle::class => ['all' => true],
```

Import the routes. A standalone application does this itself:

```yaml
# config/routes/dmstr_jedison_extender.yaml
dmstr_jedison_extender:
    resource: '@JedisonExtenderBundle/config/routes.yaml'
```

A platform recipe may import them already; za7 applications, for example, get them from the hrzg/za7-core recipe.

## Configuration

Without configuration the catalogue lists `core` only. Switch on the libraries you need and add your application's own extension directories:

```yaml
# config/packages/dmstr_jedison_extender.yaml
dmstr_jedison_extender:
    paths:
        - '%kernel.project_dir%/jx'
    core:
        editors: [flatpickr, imask, quill]
        locales:
            flatpickr: [de]
```

Two things the application has to provide, because the bundle cannot:

- **Public access.** The routes are public and must stay outside any authenticating firewall or `access_control` rule: a dynamic `import()` cannot send an `Authorization` header.
- **CORS.** Front ends on another origin need `Access-Control-Allow-Origin` for `/ui-extensions`, or the browser refuses the modules.

There are no environment variables and no permissions. All keys, defaults and validation rules: [docs/configuration.md](docs/configuration.md).

## Usage

```js
const catalogue = await (await fetch(`${apiUrl}/ui-extensions`)).json()

for (const entry of catalogue.extensions) {
  if (!satisfies(jedisonVersion, entry.jedison)) continue // check before executing
  const register = (await import(entry.module)).default
  const { editors, constraints } = register(Jedison, { fetchCollection, resolveLink }, { labels })
  jedisonOptions.customEditors.push(...editors)
  Object.assign(jedisonOptions.constraints, constraints)
}
```

`Jedison` is the host's own instance and `fetchCollection` its authenticated HTTP client; [docs/host-integration.md](docs/host-integration.md) explains every argument.

| Entry point | Purpose |
|---|---|
| `GET /ui-extensions` (route `dmstr_ui_extensions_index`) | catalogue: name, version, Jedison range, description and module URL per extension |
| `GET /ui-extensions/{name}/{file}` (route `dmstr_ui_extensions_module`) | one `.js`, `.css` or `.png` file of an extension, with `ETag` |
| `/ui-extensions/_shared/collection-source.js`, `.../_shared/labels.js` | building blocks for your own editors, imported over HTTP |

## Features

- Catalogue with the supported Jedison range per extension, so a host checks compatibility before it imports code ([docs/host-integration.md](docs/host-integration.md))
- IRI reference editor (`format: iri-reference` + `x-collection`): type-ahead, label of the stored value, clear button, optional link to the record ([docs/custom-extensions.md](docs/custom-extensions.md#the-core-extension))
- Eight switchable library extensions; disabled ones are not listed and their files answer 404 ([docs/libraries.md](docs/libraries.md))
- flatpickr locales from the configuration, validated when the container is built ([docs/configuration.md](docs/configuration.md#corelocales))
- An existing library global of the host is reused, never loaded twice or reconfigured ([docs/libraries.md](docs/libraries.md#a-library-the-host-already-has))
- English defaults for every displayed string, replaceable by the host through `labels` ([docs/host-integration.md](docs/host-integration.md#wording))
- Application extensions from configured directories in the same catalogue, built on the shared modules ([docs/custom-extensions.md](docs/custom-extensions.md))
- File route with an allow-list of types, traversal checks and `ETag`/304 ([docs/host-integration.md](docs/host-integration.md#the-file-route))

## Documentation

Detailed documentation: [docs/README.md](docs/README.md). Changes per release: [CHANGELOG.md](CHANGELOG.md).

## License

MIT, see [LICENSE](LICENSE). The vendored libraries keep their own licenses, see [docs/libraries.md](docs/libraries.md).
