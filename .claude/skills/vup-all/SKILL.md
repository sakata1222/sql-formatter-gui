---
name: vup-all
description: Updates this project's whole toolchain in one sweep - pnpm itself, every OSS dependency (vup-oss), every GitHub Action (vup-actions), and a check that Node and the Docker base images still auto-follow their latest - then opens one PR. Use this whenever the user asks to update "everything", the OSS packages together with Node/pnpm/the ecosystem, or the toolchain in general.
---

# VUP everything

This is the umbrella sweep. It runs the narrower skills in order and delivers the result as **one PR to `master`, with one commit per area**, so each area can still be reviewed (or reverted) on its own. If the user asks for one area only, use that skill directly instead.

## Where each version lives (one place each)

| What | Single source | How it gets updated |
| --- | --- | --- |
| pnpm | `package.json` `packageManager` | `pnpm self-update` (step 1). The Dockerfile and `pnpm/action-setup` both read this field, so never write the pnpm version anywhere else. |
| OSS packages | `package.json` + `pnpm-lock.yaml` | `vup-oss` skill (step 2) |
| GitHub Actions | `uses:` in `.github/workflows/*.yml` | `vup-actions` skill (step 3) |
| Node.js | `node-version: 'lts/*'` (setup-node), `node:lts-alpine` (Dockerfile) | Auto-follows the active LTS. Only verify (step 4). |
| nginx | `nginx:alpine` (Dockerfile) | Auto-follows. Only verify (step 4). |

The user wants tools to follow their latest versions automatically and each version to be managed in exactly one place. Don't add pins such as `.nvmrc`, `engines.node`, a pnpm `version:` input in workflows, or a fixed Docker tag unless the user asks.

## Steps

1. **pnpm.** Run `pnpm self-update` in the repo root. In a project with a `packageManager` field it rewrites that field to the latest pnpm and installs it (see https://pnpm.io/cli/self-update). Then run `pnpm install` so `pnpm-lock.yaml` records the new pnpm (pnpm 12+ pins itself in the lockfile). Read the pnpm release notes between the old and new versions for breaking changes to settings used in `pnpm-workspace.yaml`. Commit as `chore: bump pnpm to <version>`.

2. **OSS dependencies.** Follow the `vup-oss` skill (outdated → `pnpm update --latest` → lint/unit → e2e → test-gap review). Commit as `chore: vup dependencies`. If nothing is outdated, skip the commit and say so.

3. **GitHub Actions.** Follow the `vup-actions` skill (latest tags, pinning conventions, actionlint, check recent run logs for deprecation warnings). Commit as `chore: update github actions`. If every action is already current, skip the commit and say so.

4. **Node and Docker base images (verify only).**
   - Confirm the current Node LTS from https://nodejs.org/dist/index.json (first entry whose `lts` is not `false`) and that `lts/*` / `node:lts-alpine` still resolve to it. Nothing to edit unless a pin crept in.
   - Check that the Dockerfile still installs pnpm from `packageManager` with `npm install -g` (Node 25+ ships without corepack) and keeps the manifests-first layer order so the `type=gha` cache can skip `pnpm install`.
   - Never answer "is X still the latest/recommended?" from memory: check the official docs or release pages each time.

5. **Deliver one PR to `master`.** Cloud sessions are ephemeral, so commit, push the session branch and open the PR (ask the user with a decision card if auto mode blocks the commit). In the body, have one section per area listing each bump `old → new`, call out major-version jumps, test results (lint, unit, e2e), and areas that needed no change. Explain how the workflows get verified, as in `vup-actions` step 6.
