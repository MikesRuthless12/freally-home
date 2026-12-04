# Freally Home

The main site at **https://freallyproducts.com/**: Freally Products and all
ten apps, each linking to its own site at `/freally-<app>/` once it is published
(Handscore's and Takelight's cards link nowhere until then).

**Licence: [AGPL-3.0-only](LICENSE), dual-licensed.** Free for everyone, forever. A closed-source commercial
licence is available on request: freallyproducts@gmail.com.

It is built on the **Freally site kit**, the same one every product site uses,
so it looks and behaves like them: Dark Luxury in the Freally lime, dark only,
a language picker with all eighteen languages, and the turning
"Freally Products" title (the apps' SpinningWordmark, in pure CSS).

## What is here

- `site.json`: the site's data: its name, the Freally logo as its icon (the
  favicon links carry `?v=2`), the two navigation links, the hero's badge,
  buttons and chips, the price line, the footer's legal line and the English of
  those strings.
- `src/index.html`: the page's own words, written with the kit's components
  (`<kit-hero>` with `<kit-wordmark>`, `<kit-section>`, `<kit-icon>`,
  `<kit-art>`). English lives here, with a `data-i18n` key on every string.
- `i18n/<code>.json`: every key's translation, one file per language
  (17 languages beside English).
- `kit/`: the site kit, copied whole from `Freally Bugs/site-kit/kit`.
  ⛔ Never edit it here: the build refuses a kit that differs from its
  manifest. Change it in Freally Bugs and copy it again with
  `node "<Freally Bugs>/site-kit/sync-kit.mjs" "<this repo>"`.
- `favicon.ico`, `favicon-192.png`, `apple-touch-icon.png`, `freally-icon.png`:
  the Freally logo, copied from `Freally Bugs/site-kit/icons/freally`.

## Building

```sh
node kit/build.mjs           # writes index.html, i18n/en.json and i18n/<code>.js
node kit/build.mjs --check   # writes nothing; fails on drift or a missing translation
```

`index.html`, `i18n/en.json` and `i18n/<code>.js` are generated: never edit
them. After changing a string in `src/index.html` or `site.json`, run the
build, then give every new or changed key a real translation in all seventeen
`i18n/<code>.json` files; `--check` names each one that is missing.

## Publishing

Freally Bugs' `publish.py` publishes what this repo has pushed (its `main`
branch) to the root of `mikesruthless12.github.io`, around the product
folders, and puts the Freally logo's icons at the domain root.

The site rules are the same as every Freally site's: dark only, a language
picker, and no downloads before each app's 1.0. ⛔ Since 2026-11-30 the
promise is **free forever, with no ads, and open source** (the owner's word,
replacing the old "free today; future versions may be sold"). An app is
called open source only once its repository is public; downloads link to each
app's GitHub Releases.

## Licence

Copyright (C) 2026 Mike Weaver.

- **Everything here** is free software: you can redistribute it and/or modify
  it under the terms of the GNU Affero General Public License, version 3 only
  ([`LICENSE`](LICENSE)). It comes with no warranty.
- **Dual licensing.** Whoever shares a changed version, or lets people use one over a network, offers them its
  source under the same licence. For anyone who wants to use it in a closed-source product instead, a
  commercial licence is available on request from freallyproducts@gmail.com; it covers the author's own work
  only, never third-party parts or the Freally names and icons. Versions published before 2026-12-04 stay
  GPL-3.0-only. Code from others can't be merged until a contributor licence agreement exists
  ([`CONTRIBUTING.md`](CONTRIBUTING.md)).
- **The fonts** in `kit/fonts/` are under the SIL Open Font License 1.1, with
  their licence files beside them.
- **`.claude/skills/frontend-design/`** is a design skill under the Apache
  License 2.0 (its `LICENSE.txt` is beside it).
- **The Freally name, logo and icons** identify Freally and are not covered by
  the licence. See [`TRADEMARKS.md`](TRADEMARKS.md).
