# Static web Archive of PhoenixRise blog
Static archive of https://archiv.phoenixrise.cz/

HTML pages are stored as `public/path.html`; the root page is `public/index.html`.
Workers' `assets.html_handling: "force-trailing-slash"` serves the existing public
URLs ending in `/` from these files. Deploy `public/` directly, without a build or
file-renaming step. This branch tests that original export layout on Workers.

`public/404.html` provides a Czech error message and a home-page link, using
Firebase-derived styling. Workers uses it with `assets.not_found_handling: "404-page"`.

Cloudflare Workers Static Assets is configured in `wrangler.jsonc`. To preview
locally, run `npx wrangler dev`; to deploy, run `npx wrangler deploy`. No site build
is required. This repository has no GitHub Actions deployment workflows; Git
integration is configured separately in Cloudflare. See
[deployment notes](docs/deployment.md) for setup and cutover instructions.
