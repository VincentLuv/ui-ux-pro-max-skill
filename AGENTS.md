# AGENTS.md

See `CLAUDE.md` for the full project overview, search command reference, architecture, and sync rules.

## Cursor Cloud specific instructions

This repo is **not a long-running service**. It is a design-intelligence skill with two dev surfaces:

1. **Python search engine** (`src/ui-ux-pro-max/scripts/search.py`) — stdlib only, no pip deps. Run it directly (see `CLAUDE.md` for query/domain/stack flags). This is the core product behavior; there is no server to start.
2. **`uipro-cli` TypeScript CLI** (`cli/`) — built with **Bun**, runs on Node.

### Environment notes (non-obvious)

- **Bun** is required for the CLI and is installed at `~/.bun/bin/bun`. It is added to PATH via `~/.bashrc`, so interactive shells have `bun` directly; non-interactive scripts should use the full path `~/.bun/bin/bun`.
- `flake8` and `pytest` are installed via `pip --user` into `~/.local/bin`, which is **not** on PATH. Invoke them as `python3 -m flake8` / `python3 -m pytest`.
- `bun install` rewrites `cli/bun.lock` ("Saved lockfile") even with no dependency changes; revert with `git checkout cli/bun.lock` to keep the working tree clean.
- The committed CI workflow `.github/workflows/python-package-conda.yml` references an `environment.yml` that does not exist in the repo; ignore the conda step. The lint/test intent (flake8 + pytest) still applies.

### Build / lint / test / run commands

- **Run core search:** `python3 src/ui-ux-pro-max/scripts/search.py "<query>" --domain <domain>`
- **Build CLI:** from `cli/`, `bun run build` (outputs `cli/dist/index.js`); dev mode `bun run dev`.
- **Test CLI install E2E (offline):** `node cli/dist/index.js init --ai cursor --offline --force` (run inside a throwaway dir; do not run at repo root, it writes a skill folder).
- **Lint (matches CI):** `python3 -m flake8 src/ --count --select=E9,F63,F7,F82 --show-source --statistics`
- **Tests:** the only automated suite lives in the `ui-styling` skill — from `.claude/skills/ui-styling/scripts/` run `python3 -m pytest`.
