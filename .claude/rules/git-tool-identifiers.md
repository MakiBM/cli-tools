---
paths:
  - "**/packages/gites/**"
  - "**/packages/hideai/**"
---

# Runtime identifiers of the git tools (do not mix them)

- gites: git config `gites.*` (work prefix in `gites.workprefix`, default `gites-`), per-branch lock `branch.<name>.giteslocked`, work branches `gites-<name>`, env `GITES_VERBOSE` and `GITES_SKILL_DIR`, hook markers `# gites pre-push hook` and `# gites pre-commit hook`, backup `.pre-gites`. Legacy `gitpace.branch`, `remote.gitpace.url` and `branch.*.gitpacebase` are detected and migrated to `gites.branch` and `branch.*.gitesbase`. The `gitpace-` prefix and the `gitpace` remote are not renamed: they become the values of `gites.workprefix` and `gites.remote`.
- hideai: git config `hideai.block` (CSV), hook marker `hideai commit-msg hook`, backup `.pre-hideai`.
