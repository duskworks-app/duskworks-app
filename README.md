# duskworks.app

The Duskworks studio site, served by GitHub Pages at **https://duskworks.app**.

This repo is public **because it has to be** — GitHub Free for organizations only serves Pages
from public repositories. It therefore contains nothing but static marketing and legal pages.
Every app's source stays in its own private repo.

## Structure

```
index.html            duskworks.app/                     studio landing + app shelf
CNAME                 duskworks.app                      custom domain for Pages
auralis/
  index.html          duskworks.app/auralis/             product + support page
  privacy.html        duskworks.app/auralis/privacy.html privacy policy
```

Both of the Auralis URLs are referenced from the App Store and Play Console listings. **Do not
rename or move those two files** — the store listings point at them, and a 404 on a privacy
policy URL is grounds for takedown on both stores.

## Adding an app

1. Create `<appname>/index.html` and `<appname>/privacy.html`, copying the Auralis pages as a
   starting point — they already carry the palette and the "collects nothing" language.
2. Add an entry to the app shelf in `index.html`.
3. Push. Pages redeploys within a minute.

Do not create a *public* repo in this org whose name collides with a folder here (e.g. a public
`auralis` repo with Pages enabled). A project site of that name would claim `duskworks.app/auralis/`
and shadow this folder.

## Setup notes

- Repo: `duskworks-app/duskworks-app` (public). A project site serves at the root of its custom
  domain, so no rename to `<org>.github.io` is needed.
- Pages: **Settings → Pages → Deploy from a branch → `main` / `/ (root)`**, custom domain
  `duskworks.app`, **Enforce HTTPS** on.
- DNS lives at Cloudflare. The four apex `A` records point at GitHub Pages; `www` is a `CNAME`
  to `duskworks-app.github.io`. Keep both **DNS only (grey cloud)** — Cloudflare's proxy with
  SSL mode "Flexible" causes a redirect loop against Pages.
- `.app` is on the HSTS preload list, so HTTPS is mandatory; there is no http fallback.
- No build step, no dependencies. Plain HTML with inline CSS, matching the Auralis design tokens.
