<!-- file generated with AI assistance: Claude Code - 2026-12-14 22:31:12 UTC -->

# Development

[Documentation index](README.md) · [Package README](../README.md)

## Tests

The suite needs PHP 8.4 or newer and no database or browser:

```bash
composer install
vendor/bin/phpunit
```

Without PHP on the host, run it in the Composer image (PHP 8.5):

```bash
docker run --rm -v "$PWD":/app -w /app composer:2 \
  sh -c 'composer install && vendor/bin/phpunit'
```

The tests boot a minimal Symfony kernel (`tests/Support/TestKernel.php`: FrameworkBundle plus this bundle, configurable per test) and check the catalogue, the file route, the configuration, the shipped modules and every library extension against the real `jx/` directory. GitHub Actions (`.github/workflows/tests.yml`) runs `composer validate --strict` and the suite on PHP 8.4 and 8.5 for pushes to `main`, `master` and `feature/**` and for pull requests.

Guard tests discover what they check instead of listing it, so a new module is covered the day it is added:

- `Bundle/ModuleSourceGuardTest.php`: the modules under `jx/*/*.js` and `jx/_shared/*.js` contain no non-ASCII letters, no German transliterations and no names of consuming applications; every directory with a `manifest.json` default-exports `register()` and exports no `name`, `version` or `jedison`; the discovered extensions are exactly `core` plus `Library::ALL`. Third-party code in `vendor/` is out of reach of the glob.
- `Bundle/LibraryExtensionTest.php`: for every entry of `Library::ALL`, listing and manifest, every relative URL in its `index.js` resolves through the file route with the right content type, every servable file in `vendor/` is served, a disabled library is invisible, and the `jx/` library directories match `Library::ALL`.

Layout under `tests/`: `Support/TestKernel.php` and `Support/KernelTestCase.php` (builds browsers against the kernel), `Fixtures/` with stand-in extension directories, and `Bundle/`, `Controller/` and `Service/` mirroring what they test. Use fixtures only for what the real `jx/` cannot show.

Locale tests: `Bundle/ConfigurationTest.php` (every rejection and normalisation rule), `Controller/LocaleCatalogueTest.php` (catalogue, delivery, `ETag`, and that a changed configuration does not reuse a stale kernel cache) and `Bundle/FlatpickrLocaleModuleTest.php` (source patterns of the module, since there is no browser). `TestKernel` takes the locales as its 4th argument; `KernelTestCase::kernel(..., array $locales = [])` and `realClient(array $editors = [], array $locales = [])` pass them on. Every constructor argument of `TestKernel` is part of its fingerprint (cache directory and container class); a new one must be added there, otherwise two tests with different configurations share one compiled container.

## Updating a vendored library

The vendored files in `jx/<lib>/vendor/` are written only by `bin/fetch-libraries` and never edited by hand.

1. Change the pinned `VERSION` and `INTEGRITY` (the npm `dist.integrity` value) in the recipe `bin/libraries/<lib>.sh`.
2. Run `bin/fetch-libraries <lib>` (without an argument it refreshes all). The script verifies the tarball against the integrity value before it writes anything.
3. Update the version in the extension's `manifest.json` (`libraries`) and in the table in [libraries.md](libraries.md), and commit everything together.

For flatpickr, re-check which locale files register under their own name; the list of rejected locales in [configuration.md](configuration.md#corelocales) depends on the version.

A new library needs its entry in `Dmstr\JedisonExtender\Library::ALL`, a recipe in `bin/libraries/`, and the extension directory with `manifest.json` and `index.js`. The guard tests then cover it without further changes.

See also: [libraries.md](libraries.md), [custom-extensions.md](custom-extensions.md).
