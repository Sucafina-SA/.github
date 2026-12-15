# Contributing

Every research repository in this org follows one written standard, vendored
into each repo at **`docs/REPO_BUILD_GUIDE.md`** so you (or an agent) can read it
locally. Members: the full setup, the standard and the new-repo checklist are
linked from the member guide on the org page (visible when signed in).

## The short version

```powershell
uv sync
uv run pre-commit install
uv run python scripts/check.py     # THE gate. Green means green.
```

- **`uv` only.** No pip, no venv, no poetry, no conda. Mixing them is how
  lockfiles drift, and a drifted lockfile means "works on my machine" stops
  being evidence of anything.
- **Everything runs through `uv run`.** Bare `python` uses the system
  interpreter and produces a confusing `ModuleNotFoundError`.
- **`src/` is imported and tested, never run. `scripts/` is run, never
  imported.** Shared logic between two scripts belongs in `src/`.
- **Branch, pull request, review.** Nobody pushes to `main`; registered repos
  enforce it.
- **Never commit** `.env`, credentials, `*.duckdb`, `*.parquet`, `*.csv`. All
  are gitignored; do not `git add -f` around it. Put evidence in a markdown
  table or a JSON file.

## Starting a new repo

Repos are generated from the org's template with
[copier](https://copier.readthedocs.io), never scaffolded by hand or copied from
another repo: a generated repo can take later template fixes with
`uvx copier update`; a copy cannot. Members: follow the new-repo checklist
linked from the member guide.

## If you are an agent

Read `AGENTS.md` at the repo root first, then the vendored build guide. Report
the truth about the gate: a false green removes the human's ability to trust any
other report you make.
