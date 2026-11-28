# Deployment

## Current configuration

The repository contains a ready-to-publish static site in `public/`. No dependency
installation or build step is required. The HTML path migration script is not
part of deployment.

Two GitHub Actions workflows currently deploy to Firebase:

- `firebase-hosting-merge.yml`: pushes to `master` deploy the live channel.
- `firebase-hosting-pull-request.yml`: pull request events deploy a preview when
  the source branch belongs to this repository; fork PRs are skipped.

Both use `FirebaseExtended/action-hosting-deploy@v0` and the
`FIREBASE_SERVICE_ACCOUNT_PHOENIXRISE_CZ` secret. Neither builds the site.
Cloudflare Pages deployment is not configured in this repository.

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

This is the simplest option for this static archive. Remove the Firebase
workflows when switching; connecting Cloudflare does not disable GitHub Actions.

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

- Disable or remove both Firebase workflows before triggering remote migration
  activity, if Firebase deployments must not run. Do not assume that adding a
  Cloudflare workflow disables them.
- Verify a Pages preview: sitemap URLs, trailing slashes, assets, and HTTP 404
  for nonexistent paths. Keep `public/404.html` at the root.
- Add `archiv.phoenixrise.cz` as a Pages custom domain before changing its DNS.
- Remove Firebase configuration and unused credentials once Firebase deployment
  and rollback are no longer needed.

## Official references

- [Build configuration](https://developers.cloudflare.com/pages/configuration/build-configuration/)
- [Git integration](https://developers.cloudflare.com/pages/get-started/git-integration/)
- [Branch deployment controls](https://developers.cloudflare.com/pages/configuration/branch-build-controls/)
- [Direct Upload with CI](https://developers.cloudflare.com/pages/how-to/use-direct-upload-with-continuous-integration/)
