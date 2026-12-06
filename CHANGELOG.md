# Changelog

## [Unreleased]

- Workflows default to read-only and pin actions by SHA, here and in the template. Dependabot
  bumps the pins after a week.
- `uv.toml` skips PyPI releases under a week old. A robot's skips the same except `hhart`, which
  its CI pins.
- A robot's CI uses `--frozen-lockfile` once it has a `pnpm-lock.yaml`.

## [0.1.1] - 2026-11-08

- vite 8, vitest 5 and @vitejs/plugin-react 6 in `ui/` and the template's apps. Fixes 29
  Dependabot alerts in vite, vitest, esbuild and tinypool.
- Release workflow pushes the mirrors with `MIRROR_TOKEN` (the v0.1.0 mirror push failed).
  Mirroring is now its own workflow, `mirror.yml`, and can be rerun for a tag from the
  Actions tab.
- GitHub Actions on their Node 24 versions.
- `hhart new` and the template point to the README's Run section (was Use).

## [0.1.0] - 2026-11-08

First release.
