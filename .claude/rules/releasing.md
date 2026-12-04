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
- Never hand-bump `version` fields or edit changelogs: `changeset version` does it in the `"chore: version packages"` PR.
- `.github/workflows/release.yml` on push to `main`: opens or updates the `"chore: version packages"` PR; merging it publishes to npm.
- `@makibm` is a free npm organization, not a personal scope. CI publishes via npm Trusted Publishing (OIDC, `id-token: write`, npm 11.5.1 on the runner; no `NPM_TOKEN`). Repo: `MakiBM/cli-tools`. Maintainer steps: `RELEASE.md`.
