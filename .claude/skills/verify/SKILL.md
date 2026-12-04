---
name: verify
description: Use before you commit a change in the cli-tools monorepo: install, build, test, lint, format and type-check from the repo root.
---

# Verify a change (repo root)

1. `pnpm install` (links the workspace).
2. `pnpm build` (`pnpm -r build`, order in rule `package-conventions`).
3. `pnpm test` (vitest run, all). Coverage: `pnpm test:coverage`.
4. `pnpm lint` (oxlint).
5. `pnpm format` (`oxfmt .`), always before a commit; `pnpm format:check` to only check.
6. `pnpm typecheck`.

One package only: `pnpm --filter @makibm/<pkg> build|typecheck` (and `test` on leaf tools; `cli-kit` has no `test` script, so use `pnpm test packages/<pkg>` for single-package Vitest; `lint` and `format` are root-only).
After gites test timeouts, clean stray sandboxes (rule `gites-tests`).
