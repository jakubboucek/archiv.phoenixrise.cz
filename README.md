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

`public/404.html` preserves the default Firebase error page. Keeping this file at
the root also disables Pages' SPA fallback.

The repository still deploys to Firebase through GitHub Actions. See
[deployment notes](docs/deployment.md) for the current setup and Cloudflare Pages
deployment options.
