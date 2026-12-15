<!-- file generated with AI assistance: Claude Code - 2026-12-14 22:31:12 UTC -->

# Host integration

[Documentation index](README.md) · [Package README](../README.md)

What a front end (the host) does to load the editors, and what the application serving them has to allow.

## Why the API ships editor code

The form schemas live in the backend, and the widgets that render them belong with them. Without a common source, a shared editor is copied into every front end and the copies drift. A generic admin UI that serves several backends also needs no build per project: it loads the editors from whichever API is active.

## The catalogue

`GET /ui-extensions` answers with one entry per extension, sorted by name:

```json
{
  "extensions": [
    {
      "name": "core",
      "version": "1.1.0",
      "jedison": "^1.17",
      "description": "Editors every API can use: type-ahead reference to a collection member (format: iri-reference).",
      "module": "https://api.example.org/ui-extensions/core/index.js"
    }
  ]
}
```

| Field | Source |
|---|---|
| `name` | the name of the extension's directory |
| `version` | `version` of the manifest, the version of the JavaScript extension, not of the Composer package |
| `jedison` | `jedison` of the manifest, the supported Jedison range |
| `description` | `description` of the manifest |
| `module` | absolute URL of the entry module: `module` of the manifest (default `index.js`), plus `?locales=...` when [`core.locales`](configuration.md#corelocales) is set for it |

A missing manifest field is `null`. `module` is built from the scheme and host of the request, so behind a reverse proxy the application needs its trusted proxies configured, or the URL points to the internal host.

Check `jedison` against your Jedison version before you import a module: an incompatible extension otherwise shows up as a broken form, not as a message.

## The `register()` contract

Every entry module has a default export `register(Jedison, host, options)` that returns `{ editors, constraints }`:

```js
const catalogue = await (await fetch(`${apiUrl}/ui-extensions`)).json()

for (const entry of catalogue.extensions) {
  // Check compatibility BEFORE executing third-party code.
  if (!satisfies(myJedisonVersion, entry.jedison)) continue

  const register = (await import(entry.module)).default
  const { editors, constraints } = register(Jedison, { fetchCollection, resolveLink }, { labels })

  jedisonOptions.customEditors.push(...editors)
  Object.assign(jedisonOptions.constraints, constraints)
}
```

- **`Jedison` must be the host's instance**, the default export of the `jedison` package. A module importing the library itself would extend a second copy with a different `Editor` base class than the one the host's `ui-resolver` checks against, and none of its editors would resolve. `core` throws when the argument is missing.
- **`host.fetchCollection(url)`** returns a promise of the Hydra document and is the host's authenticated HTTP client. Editors read protected collections, which answer 401 without a token, and only the host has one. Without it the editors fall back to a plain `fetch()`, which is enough for public collections only.
- **`host.resolveLink(iri, schema)`** (optional) returns the address at which the host shows the record an IRI refers to, or `null`. The reference editor links to it next to its input, in edit and read-only mode. Without the function no link is shown.
- **`options.labels`** replaces displayed strings, see [Wording](#wording).
- **`constraints` is a map `{keyword: fn}`, not an array.** Jedison's own default spells it `[]`, but its validator spreads the value into an object, so an array registers nothing, silently ([jedison#69](https://github.com/germanbisurgi/jedison/issues/69), point 3).
- **Order matters in `customEditors`**: Jedison scans the array in order and the first match wins. The IRI editor of `core` is broad, it claims any string with `format: iri-reference` and an `x-collection`. Register narrower editors first; the catalogue is sorted by name and does not express this order.

The library extensions return no editors: they only put the library where Jedison's own plugin editors look for it, see [libraries.md](libraries.md). Import `entry.module` unchanged, including its query string.

## Wording

The editors render English defaults and take every displayed string from the host. Pass the entries you want to change; the rest stay English:

```js
register(Jedison, { fetchCollection }, {
  labels: {
    placeholder: '- select -',
    waitingFor: (fields) => `Select ${fields} first - nothing is loaded.`,
    nextPage: 'Next ›',
  },
})
```

The catalogue of keys is [`jx/_shared/labels.js`](../jx/_shared/labels.js). Entries are strings or functions of the values that vary, never templates the host has to reassemble, because word order differs between languages.

No module served from `/ui-extensions` carries a word of any language but English. A hardcoded string works in the application it was written for and only shows up as wrong when a second front end renders the same form, and then it takes a bundle release to remove it. The bundle's guard tests enforce this for its own modules (see [development.md](development.md)); an application can do the same for its extensions by asserting that they contain no non-ASCII letters (typography such as `—` or `›` is fine, umlauts and accents are not) and none of the ASCII transliterations a language falls back to.

## The file route

`GET /ui-extensions/{name}/{file}` serves one file of an extension, also from subdirectories such as `vendor/`.

- **Allowed types only**: `.js` as `text/javascript; charset=UTF-8`, `.css` as `text/css; charset=UTF-8`, `.png` as `image/png`. Every other file, `manifest.json` included, answers 404.
- **Names**: `{name}` matches `_?[a-z0-9][a-z0-9-]*`. Each segment of `{file}` starts with a letter or digit and contains only letters, digits, `.`, `_` and `-`, which rules out `..`, hidden files and empty segments. The controller checks the pattern again, and the locator only returns files whose real path lies inside the extension's directory, so a symlink pointing outside is not served either.
- **Disabled libraries** answer 404 for every file.
- **Caching**: every response carries an `ETag` (MD5 of the content) and answers `304 Not Modified` to a matching `If-None-Match`. The bundle sets no `Cache-Control`; add it in the application or the proxy if you want one.
- **Large files**: `.png` files and files above 1 MiB are streamed instead of read into memory.

A directory without a `manifest.json` (such as `_shared`) is served but not listed in the catalogue.

## Public routes and the firewall

Both routes are public and must stay outside any authenticating firewall or `access_control` rule. A front end loads a module with a dynamic `import()`, which cannot carry an `Authorization` header, so behind a JWT firewall the module would be unreachable. This is safe because a module holds no secret: it is UI code every client executes anyway. Nothing tenant- or user-dependent belongs in one; that stays behind the authenticated endpoints the editors call with the host's `fetchCollection`.

## CORS and Content Security Policy

Front ends usually run on another origin than the API. Module scripts, stylesheets and the fonts a cross-origin stylesheet refers to all need `Access-Control-Allow-Origin` for the front end's origin; without it the browser refuses the import. The bundle sets no CORS headers; configure them in the application (for example with nelmio/cors-bundle) or in the proxy.

A host with a Content Security Policy has to allow the API origin in `script-src` and `style-src`; add it to `font-src` when an enabled library loads fonts, and `worker-src blob:` if Ace workers are used (the bundle ships none).

See also: [configuration.md](configuration.md), [libraries.md](libraries.md), [custom-extensions.md](custom-extensions.md).
