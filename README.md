# InkCore site (inkcore.app)

Static website for **InkCore**, a pen-first music notation app: a home page, a privacy policy, terms of use and a support page.
Plain HTML and one CSS file. No JavaScript, no trackers, no external fonts, scripts or CDNs. All links are relative.

Served by GitHub Pages at **https://inkcore.app/** (the `CNAME` file in this repository). The pages also answer without the `.html`
extension, which is what the store listings use: `https://inkcore.app/privacy`, `/terms`, `/support`.

## Contents

| File | What it is |
|---|---|
| `index.html` | Home page |
| `privacy.html` | Plain-English privacy policy (Google Play, the App Store, Microsoft Store and the Snap listing link to it) |
| `terms.html` | Terms of use, including the points Apple requires for App Store apps (AI draft, Massachusetts law; lawyer review pending, see the comment at the top) |
| `support.html` | How to get help and how to report a bug |
| `style.css` | The only stylesheet (system fonts, light and dark through `prefers-color-scheme`) |
| `assets/images/` | Icons and images |
| `CNAME` | The custom domain, `inkcore.app`. Do not delete it: GitHub drops the domain when it is missing |
| `.nojekyll` | Serve the files as they are, with no Jekyll processing |

## Preview locally

```sh
python3 -m http.server 8765 --bind 127.0.0.1
# then browse to http://127.0.0.1:8765/ and stop it with Ctrl+C
```

## Publish

Push to `main`. GitHub Pages (Settings > Pages > Deploy from a branch, `main` / root) republishes within a few minutes.
The custom domain and HTTPS are set under Settings > Pages; DNS is at the registrar (Spaceship): four `A` records for `@`
(185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153) and a `www` CNAME to `mezzrricki.github.io`.

## History

Until December 2026 these pages lived in the `inkcore/` folder of `mezzrricki/mezzrricki.github.io` and `inkcore.app` only forwarded
there. That repository now holds small redirect pages in `inkcore/` so older links to
`https://mezzrricki.github.io/inkcore/...` still reach the pages here.

## Editing the legal pages

Changes to `privacy.html` and `terms.html` follow the app's release notes in the InkCore app repository
(`docs/release/privacy-site-changes.md`). Update the "Effective date" line when you publish a change.
