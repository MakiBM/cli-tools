---
paths:
  - "**/packages/**"
---

# Package conventions (all tools)

Each leaf tool depends on `"@makibm/cli-kit": "workspace:^"`.

- ESM only (`"type": "module"`, NodeNext). Relative imports end in `.js` (`./y.js`); Node builtins use the `node:` prefix.
- Visuals and prompts come from cli-kit (`renderLogo`, `palette`/`accent`/`dim`/`bold`, `formatHelp`, `menu`/`checkbox`/`input`/`confirm`/`search`, `Spinner`); avoid re-implementing banners or ANSI escapes. Existing exceptions: `gites` prints a plain `HELP` string and uses `picocolors`/`@inquirer/*` directly; `hideai` uses `picocolors`.
- Standard tool UX: `--help` = logo + `formatHelp`; no-arg run = interactive menu from cli-kit prompts.
- Formatter style is double quotes (`pnpm format`, `oxfmt`).
- Deep-module shape (twixer, layt): pure core plus one seam function that returns a result with no console or exit. Tests go through the seam; CLI and TUI only render the result.
- Build: each package runs `tsc -p tsconfig.build.json`, which includes only `bin/` and `src/` (cli-kit: `src/`), so tests are not built. `tsconfig.json` extends `../../tsconfig.base.json` and includes `tests/`. `declaration: true` only in cli-kit. `pnpm build` builds cli-kit first, because the others import it.
