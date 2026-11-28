# Static web Archive of PhoenixRise blog
Static archive of https://archiv.phoenixrise.cz/

HTML pages are stored as `public/path/index.html` to preserve public URLs ending
in `/` on static hosting. Deploy `public/` directly; no build is needed.

The one-time migration is versioned in `scripts/migrate-html-paths.py`:

```sh
python3 scripts/migrate-html-paths.py --dry-run
python3 scripts/migrate-html-paths.py
```

It moves HTML files in place, preserves existing `index.html` files and the root
`404.html`, and refuses target collisions. Running it again makes no changes.

`public/404.html` provides a Czech error message and a home-page link, using
Firebase-derived styling. Workers uses it with `assets.not_found_handling: "404-page"`.

Cloudflare Workers Static Assets is configured in `wrangler.jsonc`. To preview
locally, run `npx wrangler dev`; to deploy, run `npx wrangler deploy`. No site build
is required. This repository has no GitHub Actions deployment workflows; Git
integration is configured separately in Cloudflare. See
[deployment notes](docs/deployment.md) for setup and cutover instructions.
