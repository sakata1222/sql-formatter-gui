---
name: vup-actions
description: Bumps every GitHub Action referenced in .github/workflows/*.yml to its latest release, following this repo's pinning conventions, then validates the workflows with actionlint. Use this whenever the user says "vup actions", "update GitHub Actions", "bump actions", "update action definitions", or asks to bring the workflows' actions up to date.
---

# VUP GitHub Actions

"VUP" here means bumping every `uses:` reference in `.github/workflows/*.yml` to its latest release, all at once, matching past sweeps like `de458fe chore: update github actions`. It is the workflow counterpart of the `vup-oss` skill (which handles `package.json`). When run alone, deliver it as its own PR. When the user asks to update everything, the `vup-all` skill runs both, plus pnpm, in one PR with one commit per area.

## Pinning conventions (keep them)

- **Major-version tags** (`@v7`) for actions that publish moving major tags. That covers `actions/*`, `docker/*`, `github/codeql-action/*`, `pnpm/action-setup` and `peter-evans/create-pull-request`. Bump only when a new major exists.
- **`peaceiris/actions-gh-pages`** gets a write token from an individual maintainer, so pin it to the full commit SHA of its latest release tag with the version as a comment (`@<sha> # v4.1.0`), as GitHub's secure-use guide recommends. To bump, take the peeled commit (`refs/tags/vX.Y.Z^{}`) from `git ls-remote` and update both the SHA and the comment.
- **`aquasecurity/trivy-action`** has no major tags. Its master branch only bumps the default Trivy version, and its release tags lag behind. Pin it to the latest exact release tag (`@v0.x.y`), and keep `version: 'latest'` so the scan always uses the newest Trivy. Never pin it to `@master`.
- **Don't pin to branches** (`@master`, `@main`) for any action.
- **Not in scope:** `node-version: 'lts/*'` in `actions/setup-node`, and the Docker base images in the `Dockerfile` (`node:lts-alpine`, `nginx:alpine`). Those already follow the latest automatically.

## Steps

1. **List what's used.** `grep -rhoE 'uses: *[^ ]+' .github/workflows | sort | uniq -c`.

2. **Find the latest release of each action.** Use the tags, which work even when the GitHub API can't reach other repositories:
   ```bash
   git ls-remote --tags https://github.com/<owner>/<repo>.git | grep -oE 'refs/tags/v[0-9]+(\.[0-9]+){0,2}$' | sed 's#refs/tags/##' | sort -V | tail -3
   ```
   For a sub-path action (`github/codeql-action/upload-sarif`), query the repository (`github/codeql-action`).

3. **Check major bumps before applying them.** For each action jumping a major version, read its release notes or README for removed or renamed inputs, changed defaults, or a new minimum runner/Node version. Adjust the `with:` blocks if needed. A major bump with no input changes in this repo is just a version-number edit.

4. **Apply the bumps** in the workflow files. Keep each file's existing indentation style. Some files use 6-space job indentation.

5. **Validate statically.** Run `actionlint` on all workflows (download a release binary from `rhysd/actionlint` if it isn't installed) and fix anything it reports. Also read the logs of the last runs for deprecation warnings (`##[warning]`, "deprecated").

6. **Deliver as a PR to `master`** (the default branch), since cloud sessions don't keep uncommitted changes. In the PR body, list each bump (`old → new`), call out major bumps and any `with:` changes, and say how each workflow gets verified:
   - `gh_pages.yml` and `docker_hub_latest_puglish.yml` run on the PR itself, so check their results there.
   - `trivy_weekly_scan.yml` (schedule + dispatch) and `package_update.yml` (dispatch only) don't run on PRs. After merge, dispatch them on `master` (`gh api -X POST repos/<owner>/<repo>/actions/workflows/<file>/dispatches -f ref=master`) and confirm they succeed. `package_update.yml` opens an "Automated package update" PR as a side effect, so ask the user before dispatching it.
