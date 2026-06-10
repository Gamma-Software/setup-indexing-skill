# setup-indexing — a Claude Code / Agent skill

Install a **greppable code index** so coding agents locate files and symbols
without rescanning the whole project every session.

The skill generates an `index.sh` that emits, per repo (or per workspace
member), a single markdown file at `.claude/index/<member>.md` with three
sections:

- `## dirs` — directory tree
- `## files` — every tracked + untracked-but-not-ignored file
- `## symbols` — `path:line:definition` for every exported/public definition
  (TS/JS incl. routes, Rust, Go, shell, Python, shebang executables)

An agent answers *"where is X?"* with **one grep on one file** instead of
fanning Glob/Grep/Read across the tree.

> Measured on a real multi-repo workspace: same accuracy as free exploration,
> ~30% less context processed, ~40% less wall time, zero junk matches
> (worktree / vendored copies excluded by construction via `git ls-files`).

## What it does

1. **Surveys** the project — single repo vs. multi-member workspace, submodules,
   languages present, existing ctags/LSP tooling.
2. **Installs** `index.sh` (from [`assets/index.sh.template`](assets/index.sh.template)),
   wires `/.claude/index/` into `.gitignore`.
3. **Wires it up** — adds a `CLAUDE.md` section so every session knows to grep
   the index first, plus an optional `SessionStart` hook to auto-refresh.
4. **Validates with measurements** — syntax + full run, edge-case sandbox,
   a measured recall check (≥7/8 elements locatable via the index alone),
   staleness detection, optional A/B benchmark.

## Install the skill

Drop the folder into your skills directory:

```bash
git clone https://github.com/Gamma-Software/setup-indexing-skill.git \
  ~/.claude/skills/setup-indexing
```

Then in any project just ask your agent to *"set up code indexing"* — the skill
triggers on that, on complaints that the agent re-scans the project, or on
requests for a symbol index / code map / ctags-like setup.

## Design notes (why the template is the way it is)

- Targets stock **macOS bash 3.2 + BSD tools** under `set -euo pipefail`.
- `git ls-files` (not find/rg) — excludes worktrees, `node_modules`, build
  output by construction. This is where the quality win comes from.
- Index header carries HEAD **plus a working-tree fingerprint**, so `--check`
  catches uncommitted edits (which drift line numbers), not just commits.
- `./index.sh --check` is ~0.1s; regenerate runs in seconds.

See [`SKILL.md`](SKILL.md) for the full procedure and
[`references/validation.md`](references/validation.md) for the validation gates.

## License

MIT
