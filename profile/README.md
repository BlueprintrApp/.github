# Blueprintr

**One place to find, compare and install packages in any major language.**

Blueprintr searches 16 package registries through their own APIs, shows what you need to choose well, and installs with the package manager your project already uses.

## What you can do

- **Search every registry at once.** Results are live, stay grouped by registry and are never mixed into one ranking.
- **Compare before you choose.** See versions, licenses and other package details from the original source.
- **Install with your own tools.** The command line finds your project's package manager and runs it. Try any change first with `--dry-run`.
- **Look after what you have.** List, update, remove and audit packages with the same few commands in every language.

## Get started

Requires Node.js 22 or newer.

```sh
npm install --global @blueprintr/cli
blueprintr search json --ecosystem all
blueprintr add zod --dry-run
```

## Supported registries

npm, JSR, PyPI, conda-forge, Maven Central, NuGet, crates.io, Go modules, Packagist, RubyGems, pub.dev, Hex, CRAN, CPAN, Clojars and Hackage.

## Our repositories

| Repository                                                          | What it is                                                                     | Published as                                                       |
| ------------------------------------------------------------------- | ------------------------------------------------------------------------------ | ------------------------------------------------------------------ |
| [blueprintr-web](https://github.com/BlueprintrApp/blueprintr-web)   | The website: search, compare and save packages with the reason for each choice |                                                                    |
| [blueprintr-cli](https://github.com/BlueprintrApp/blueprintr-cli)   | The `blueprintr` command                                                       | [@blueprintr/cli](https://www.npmjs.com/package/@blueprintr/cli)   |
| [blueprintr-core](https://github.com/BlueprintrApp/blueprintr-core) | The registries, project detection and install plans both of them share         | [@blueprintr/core](https://www.npmjs.com/package/@blueprintr/core) |

These repositories are private for now, so their links open only for members.

## Contact

Questions or feedback? [Open an issue](https://github.com/BlueprintrApp/.github/issues).

---

Blueprintr is not affiliated with npm, PyPI or any other registry.
