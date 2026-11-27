# dabeliu-public

Public pages for the Dabeliu app. Published with GitHub Pages from the root of `main`:

| Page | Address |
|---|---|
| Privacy policy | https://samuele-vico.github.io/dabeliu-public/privacy |

## Do not edit the page by hand

`privacy/index.html` is generated from the app repository, where the same text is
rendered inside the app. Edit the policy there, then publish:

```sh
pnpm legal:build                                   # regenerate the in-app copy
node tools/legal/build-policy-page.mjs --out ../dabeliu-public/privacy
```

Commit and push this repository. Pages redeploys within a minute.

## Why it is public

The App Store listing needs a privacy policy URL that anyone can open without an
account or the app. The page is static HTML: no scripts, no cookies, no fonts, no
analytics.
