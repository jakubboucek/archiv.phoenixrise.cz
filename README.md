# Static web Archive of PhoenixRise blog
Static archive of https://archiv.phoenixrise.cz/

HTML pages are stored as `public/path/index.html` to preserve public URLs ending
in `/` on Cloudflare Pages. Deploy `public/` directly; no build is needed.

The one-time migration is versioned in `scripts/migrate-html-paths.py`:

```sh
python3 scripts/migrate-html-paths.py --dry-run
python3 scripts/migrate-html-paths.py
```

It moves HTML files in place, preserves existing `index.html` files and the root
`404.html`, and refuses target collisions. Running it again makes no changes.

`public/404.html` provides a Czech error message and a home-page link, using
Firebase-derived styling. Keeping it at the root disables Pages' SPA fallback.

This branch has no automatic deployment workflows. Firebase configuration remains
available for manual deployment. See [deployment notes](docs/deployment.md) for
the current setup and Cloudflare Pages deployment options.
