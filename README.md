# Freally Home

The main site at **https://freallyproducts.com/**: Freally Products and all
eight apps, each linking to its own site at `/freally-<app>/`.

- `index.html`: the page. English lives in the HTML, with a `data-i18n` key on
  every string.
- `home/styles.css`: Flipcopy's design, dark only, with the turning
  "Freally Products" title (a pure-CSS port of the apps' SpinningWordmark).
- `home/site.js`: the language picker, with all eighteen languages.
- `home/i18n/en.json`: every key's English, a copy of the page's; translations
  are made from it. Each language is `home/i18n/<code>.json`.
- `scripts/build-i18n.mjs`: checks every catalogue against `en.json`, and
  `en.json` against `index.html`, then writes the `home/i18n/<code>.js` the
  page loads. Run `node scripts/build-i18n.mjs` after changing any string;
  `--check` only checks.

Published by Freally Bugs' `publish.py`: this repo's `index.html` and `home/`
go to the root of `mikesruthless12.github.io`, around the product folders.

The site rules are the same as every Freally site's: dark only, a language
picker, no downloads before each app's 1.0, and "free today; future versions
may be sold", never "free forever".

© 2026 Mike Weaver. All Rights Reserved.
