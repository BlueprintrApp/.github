# Blueprintr

One CLI for every package manager. Search 16 package registries, from npm and PyPI to Maven Central and crates.io. Then add, update, audit or remove packages with the tool your project already uses.

```sh
npm install --global @blueprintr/cli
blueprintr search json --ecosystem all
blueprintr add zod
```

## Our packages

- [@blueprintr/cli](https://www.npmjs.com/package/@blueprintr/cli): the `blueprintr` command
- [@blueprintr/core](https://www.npmjs.com/package/@blueprintr/core): the shared package search, project detection and install plans

## Our repositories

- [blueprintr-web](https://github.com/BlueprintrApp/blueprintr-web): the website, where you search, compare and save packages
- [blueprintr-cli](https://github.com/BlueprintrApp/blueprintr-cli): the command line
- [blueprintr-core](https://github.com/BlueprintrApp/blueprintr-core): the logic both of them share

---

Questions or feedback? Open an issue in the repository it is about.

Blueprintr is not affiliated with npm, PyPI or any other registry.
