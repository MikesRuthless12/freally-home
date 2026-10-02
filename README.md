# Freally Home

The main site at **https://freallyproducts.com/**: Freally Products and all
eight apps, each linking to its own site at `/freally-<app>/`.

- `index.html`: the page. English lives in the HTML, with a `data-i18n` key on
  every string.
- `home/styles.css`: Flipcopy's design, dark only, with the turning
  "Freally Products" title (a pure-CSS port of the apps' SpinningWordmark).
- `home/site.js`: the language picker. It lists only the languages that have a
  catalogue.
- `home/i18n/en.json`: every key's English, which is what translations are made
  from. Each translation is `home/i18n/<code>.js`, setting
  `window.FREALLY_HOME_I18N["<code>"]`; add the code to `AVAILABLE` in
  `home/site.js` when it lands.

Published by Freally Bugs' `publish.py`: this repo's `index.html` and `home/`
go to the root of `mikesruthless12.github.io`, around the product folders.

The site rules are the same as every Freally site's: dark only, a language
picker, no downloads before each app's 1.0, and "free today; future versions
may be sold", never "free forever".

© 2026 Mike Weaver. All Rights Reserved.
