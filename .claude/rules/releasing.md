---
paths:
  - "**/.changeset/**"
  - "**/.github/workflows/**"
  - "**/package.json"
  - "**/CHANGELOG.md"
  - "**/RELEASE.md"
---

# Releasing (Changesets)

- Every shippable change carries a changeset, committed with the work (skill `release-change`).
- Never hand-bump `version` fields or edit changelogs: `changeset version` does it in the "Version Packages" PR.
- `.github/workflows/release.yml` on push to `main`: opens or updates the "Version Packages" PR; merging it publishes to npm.
- `@makibm` is a free npm organization, not a personal scope. CI publishes through npm Trusted Publishing (OIDC, `id-token: write`, npm 11.5.1 on the runner). The `NPM_TOKEN` secret is obsolete since 2026-07-15 (commit df9b2b5). Repo: `MakiBM/cli-tools`. Maintainer steps: `RELEASE.md`.
