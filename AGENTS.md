# AGENTS.md

This repo is a Claude Code job-application framework. The "runnable" pieces are:
Python tools (`salary_lookup.py`, `tools/*.py`), TypeScript job-portal CLIs under
`.agents/skills/*/cli` (run with Bun), and LaTeX documents (`cv/`, `cover_letters/`).
See `README.md`, `SETUP.md`, and `CONTRIBUTING.md` for the full workflow and standard commands.

## Cursor Cloud specific instructions

The startup update script refreshes dependencies (Python: `pyyaml`, `openpyxl`; and
`bun install` in each CLI dir). System toolchains (Bun, LaTeX, poppler) are baked into
the VM image, not the update script. Notes below are the non-obvious gotchas.

### LaTeX must be current TeX Live (not Ubuntu's apt `texlive`)
- The stock templates require a recent TeX Live. Ubuntu 24.04's apt `texlive` ships
  `moderncv 2.3.1` (2022), which fails these templates with `\firstnamestyle undefined`
  and a `hyperref` "Option clash". CI compiles against `texlive/texlive:latest`, so the
  templates are correct — the distro is just too old.
- This VM therefore uses **TinyTeX** (current TeX Live), with `lualatex`/`xelatex`/`tlmgr`
  symlinked into `/usr/local/bin` (and also on PATH via `~/bin`) so they take precedence
  over any apt `texlive`. Verify with `lualatex --version` (should say TeX Live 2026+).
- Compile (mirrors CI, produces gitignored PDFs):
  - CV: `cd cv && lualatex -interaction=nonstopmode main_example.tex` → must be **exactly 2 pages**, no `^!` errors in `main_example.log`.
  - Cover letter: `cd cover_letters && xelatex -interaction=nonstopmode cover_example.tex` → must be **exactly 1 page**.
- If a template needs a package TinyTeX lacks, add it with `tlmgr install <pkg>` (the
  template package set from `SETUP.md` is already installed).

### Python tests use `unittest`, not pytest
- Run: `python3 -m unittest discover -s tests`. There is no `pytest` and no
  `requirements.txt`; `pyyaml` (needed by lint) and `openpyxl` (Excel converter) are the
  only third-party deps and are installed by the update script.
- Lint/guards that CI runs: `python3 tools/lint_skills.py` and `python3 tools/security_guards.py`.
- `python` is not on PATH — use `python3`.

### Bun CLIs
- `bun` is installed (`~/.bun/bin`, symlinked to `/usr/local/bin`). Per-CLI: `bun run typecheck`,
  `bun test`, and run with `bun run src/cli.ts ...` from the CLI dir. Only
  `freehire-search`, `jobindex-search`, and `linkedin-search` ship `bun test` suites; the
  others are typecheck-only (matches CI).
- Live portal CLIs hit real job boards over the network. `freehire-search` uses a public,
  no-auth REST API and is the safest for smoke tests; `linkedin-search` is personal-use-only
  per its ToS (keep volume low, never automate in CI).
