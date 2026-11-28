# Deployment

## Current state

The repository contains a ready-to-publish static archive in `public/`, with
HTML pages stored as `path.html`, a root `index.html` and a root `404.html`. No
site build is required. Workers maps public URLs to the corresponding HTML files.

Cloudflare Workers Static Assets is configured in `wrangler.jsonc`. The repository
contains no Firebase configuration or deployment workflows. Git integration,
custom domains, workflow enablement and credentials are managed separately in
Cloudflare and GitHub.

## Workers Static Assets

Cloudflare recommends Workers for new static sites. Use an assets-only Worker;
no JavaScript entry point, `main`, assets binding, framework or database is needed.
The root `wrangler.jsonc` contains:

```json
{
  "name": "archiv-phoenixrise-cz",
  "compatibility_date": "2026-11-28",
  "previews": {},
  "assets": {
    "directory": "./public",
    "html_handling": "force-trailing-slash",
    "not_found_handling": "404-page"
  }
}
```

The name must match the Worker selected for deployment. The
compatibility date pins runtime behavior; it is not a date to update on every
build. This is Workers configuration, not Pages `pages_build_output_dir`.

`force-trailing-slash` maps public URLs such as `/page/2/` to `public/page/2.html`
and redirects the corresponding noncanonical URLs to the trailing-slash form.
Validate this behavior on the branch preview before promoting it to production.
`not_found_handling: 404-page` serves the nearest `404.html` with HTTP 404 for
missing paths. Do not configure a single-page application fallback.

The deployed preview returns the custom HTML with HTTP 404 only when the request
has `Sec-Fetch-Mode: navigate`; `Accept: text/html` alone does not select it.
Plain curl and non-navigation requests return HTTP 404 with the 9-byte body
`Not found`. Test both cases instead of inferring browser behavior from curl.
This matches the open [Cloudflare preview issue #118](https://github.com/cloudflare/developer-platform/issues/118).
Wrangler 4.169.0's preview handler unconditionally builds an entry; its fallback
`templates/no-op-worker.js` returns that exact body. Navigation asset preference
bypasses the script and serves the custom 404. This is a preview limitation, not
an intended general contract for an assets-only production site. Verify production
separately using the same configuration; a preview test does not establish
production behavior.

## Git-connected Workers Builds

Use the Cloudflare Workers & Pages GitHub App, granting access to this repository.
App installation and repository access are controlled in GitHub; the Worker Git
connection and build triggers are configured in Cloudflare, outside Wrangler.

| Setting | Value |
| --- | --- |
| Production branch | `master` |
| Root directory | Repository root, not the local checkout name `archive` |
| Build command | Empty |
| Deploy command | `npx wrangler deploy` |
| Asset directory | `./public`, configured in Wrangler |

Preview branches must use the configured preview mechanism rather than the
production deploy command. The current Workers Builds documentation uses
`npx wrangler preview` by default. Pin Wrangler through a development dependency
and lockfile for reproducible tooling if adopting this workflow; Node tooling
uploads files, it does not build the archive.

`npx wrangler preview` uses the top-level `"previews": {}` block configured for
this assets-only site. No separate preview bindings are needed.
Assets and compatibility settings remain at the top level. A successful
`wrangler deploy --dry-run` does not validate the separate preview command.
Keep the production deploy command set to `npx wrangler deploy`; use preview
only for preview builds. See [Preview configuration](https://developers.cloudflare.com/workers/previews/configuration/).

## HTTP behavior and caching

Workers normalizes noncanonical HTML URLs with HTTP 307; Firebase used HTTP 301.
Both target the trailing-slash URL. Canonical links and the sitemap retain the
public hostname `archiv.phoenixrise.cz`. The custom Czech 404 intentionally differs
from Firebase's default hosting error page.

`public/_headers` sets browser cache lifetimes by URL path:

| URL pattern | Cache-Control | Lifetime |
| --- | --- | --- |
| `/*` (default, including HTML, sitemap, robots.txt and custom 404 pages) | `public, max-age=3600` | 1 hour |
| `/wp-content/*` | `public, max-age=86400` | 24 hours |
| `/wp-includes/*` | `public, max-age=86400` | 24 hours |
| `/static-archive-modifier.js` | `public, max-age=86400` | 24 hours |

Browsers may reuse these responses during the corresponding lifetime without a
freshness check. Cloudflare's own asset caching is separate. The policy does not
use `immutable`, because file contents can change at the same URL. Corrections
may take up to 1 hour or 24 hours respectively to appear for returning visitors;
CDN purges do not clear browser caches.

Overlapping `_headers` rules concatenate repeated headers. When overriding a
broad Cache-Control rule, detach it with `! Cache-Control` in the narrower rule
before setting the new value. See [Headers](https://developers.cloudflare.com/workers/static-assets/headers/).

Requests served as Static Assets are free and unlimited; Worker script invocations
are metered separately. Request analytics alone do not establish billable Worker
usage. This application has no `main` script or `run_worker_first` configuration.
See [asset billing](https://developers.cloudflare.com/workers/static-assets/billing-and-limitations/).

## Cutover

1. Disable both old Firebase workflows on GitHub before remote migration activity
   and cancel any queued/running deployments separately. Other branches may still
   contain the workflow YAML; local deletion does not disable remote workflows.
2. Keep Firebase Hosting serving traffic while preparing Workers.
3. Connect the repository to Workers Builds and verify a branch preview:
   sitemap URLs, trailing slashes, assets and 404.
4. Merge the Workers configuration to `master`, verify the production deployment, then
   configure the custom domain and DNS using Workers' domain setup.
5. Revoke unused Firebase deployment credentials after the rollback window.
   Removing the GitHub secret does not revoke its Google service-account key;
   check for shared usage before revoking credentials or retiring hosting.

## References

- [Cloudflare recommendation for new sites](https://developers.cloudflare.com/pages/)
- [Pages to Workers migration](https://developers.cloudflare.com/workers/static-assets/migration-guides/migrate-from-pages/)
- [HTML handling](https://developers.cloudflare.com/workers/static-assets/routing/advanced/html-handling/)
- [Custom 404 pages](https://developers.cloudflare.com/workers/static-assets/routing/static-site-generation/)
- [Workers Builds configuration](https://developers.cloudflare.com/workers/ci-cd/builds/configuration/)
