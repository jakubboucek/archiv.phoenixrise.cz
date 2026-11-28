# Deployment

## Current configuration

The repository contains a ready-to-publish static site in `public/`. No dependency
installation or build step is required. The HTML path migration script is not
part of deployment.

This branch contains no Firebase deployment workflows. `firebase.json` and
`.firebaserc` remain available for manual deployment. Cloudflare Pages deployment
is not configured in this repository. Remote workflow enablement, running jobs,
credentials and hosting state cannot be inferred from these local files.

Other branches may still contain `firebase-hosting-merge.yml` (production pushes
to `master`) and `firebase-hosting-pull-request.yml` (same-repository PR previews),
using the `FIREBASE_SERVICE_ACCOUNT_PHOENIXRISE_CZ` secret. Local removal does not
disable these remote workflows or cancel already running jobs.

## Cloudflare Pages options

### Native Git integration

Cloudflare checks out the connected repository and publishes the configured
output directory. For this standalone archive repository, use:

| Setting | Value |
| --- | --- |
| Framework preset | None |
| Production branch | `master` |
| Root directory | Repository root (leave blank) |
| Build command | Leave blank |
| Build output directory | `public` |

Do not set the root directory to `archive`: that is the local checkout name,
not a directory inside this Git repository. No Firebase secrets or migration
command are needed by Pages. Preview deployments are branch-based; they are not
limited to branches with open PRs. Production auto-deploy and preview branch
selection can be configured separately in Cloudflare.

This is the simplest option for this static archive. Connecting Cloudflare does
not disable GitHub Actions. The Cloudflare Workers & Pages GitHub App installation
controls repository access in GitHub Settings > Applications > Installed GitHub
Apps > Configure. Prefer access to selected repositories. User authorization is
separate from the installation. The Pages project in Cloudflare controls which
repository and branches deploy; no GitHub Actions YAML is required.

Build output and supported runtime settings can be versioned in `wrangler.jsonc`
(for example `pages_build_output_dir`). App installation, repository connection
and automatic branch deployment controls remain outside that file.

### GitHub Actions with Direct Upload

To retain deployment control in versioned workflow YAML, use
`cloudflare/wrangler-action` to run:

```sh
wrangler pages deploy public --project-name=<pages-project> --branch=<branch>
```

Create the Pages project with production branch `master`. The action needs
`CLOUDFLARE_ACCOUNT_ID` and `CLOUDFLARE_API_TOKEN`, with the token granted
Account / Cloudflare Pages / Edit for the intended account. GitHub deployment
reporting additionally uses `GITHUB_TOKEN` with `contents: read` and
`deployments: write`.

A replacement workflow can preserve the current triggers: `push` on `master`
for production and same-repository `pull_request` for previews. Explicitly pass
the PR head branch and head commit to Wrangler for preview metadata instead of
relying on GitHub's synthetic merge ref. Do not deploy untrusted PR code using
`pull_request_target` and privileged credentials. Start with manual dispatch if
automatic deployments should remain disabled during setup.

Choose the project integration mode at creation: Cloudflare does not support
switching project type in place. A Git-integrated project can nevertheless have
automatic builds disabled and accept Wrangler uploads. Avoid enabling two
deployment mechanisms for the same change.

## Cutover prerequisites

- Before pushing or opening a PR, disable both Firebase workflows in GitHub's
  Actions UI and cancel any queued or running deployments. This prevents versions
  on other branches from deploying while the removal is being merged. This is
  a remote administrative step, not accomplished by deleting local YAML files.
- Keep the current Firebase Hosting site and custom domain serving traffic while
  Pages is prepared. Disabling CI deployment does not require deleting hosting.
- Grant the Cloudflare GitHub App access to this repository, create the Pages
  project, and set production branch `master`. Verify which branch is being
  deployed; the migrated files initially live on `migrate-cf-pages`.
- Verify a Pages preview: sitemap URLs, trailing slashes, assets, and HTTP 404
  for nonexistent paths. Keep `public/404.html` at the root.
- After preview verification, merge the migrated content to `master`, verify the
  Pages production deployment, and add `archiv.phoenixrise.cz` as a Pages custom
  domain before changing its DNS. For a zone managed in Cloudflare, confirming
  the custom-domain DNS record can perform the DNS cutover itself.
- Remove Firebase configuration and unused credentials once Firebase deployment
  and rollback are no longer needed. Removing the GitHub secret does not revoke
  the underlying Google service-account key. Revoke only the deployment key after
  checking whether it is shared; do not delete an entire Firebase project or
  service account merely to disconnect this repository.

## Official references

- [Build configuration](https://developers.cloudflare.com/pages/configuration/build-configuration/)
- [Git integration](https://developers.cloudflare.com/pages/get-started/git-integration/)
- [Branch deployment controls](https://developers.cloudflare.com/pages/configuration/branch-build-controls/)
- [Direct Upload with CI](https://developers.cloudflare.com/pages/how-to/use-direct-upload-with-continuous-integration/)
- [GitHub App access](https://developers.cloudflare.com/pages/configuration/git-integration/github-integration/)
- [Wrangler configuration](https://developers.cloudflare.com/pages/functions/wrangler-configuration/)
- [Firebase GitHub integration](https://firebase.google.com/docs/hosting/github-integration)
- [Disable GitHub workflows](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/disable-and-enable-workflows)
- [Pages custom domains](https://developers.cloudflare.com/pages/configuration/custom-domains/)
