# Deployment

## Current state

The repository contains a ready-to-publish static archive in `public/`, with
HTML pages stored as `path.html`, a root `index.html` and a root `404.html`. No
site build or path conversion is required. This branch tests the original export
layout using Workers URL handling.

Cloudflare Workers Static Assets is configured in `wrangler.jsonc`. This branch
contains no Firebase configuration or deployment workflows. Remote hosting,
Git integration, workflow enablement and credentials have not been inspected.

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
separately after deployment of the same configuration; the previously inspected
production URL served different routing and is not a controlled comparison.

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

## Cutover

1. Disable both old Firebase workflows on GitHub before remote migration activity
   and cancel any queued/running deployments separately. Other branches may still
   contain the workflow YAML; local deletion does not disable remote workflows.
2. Keep Firebase Hosting serving traffic while preparing Workers.
3. Connect the repository to Workers Builds and verify a
   preview of the migrated branch: sitemap URLs, trailing slashes, assets and 404.
4. Merge the migration to `master`, verify the Worker production deployment, then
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
