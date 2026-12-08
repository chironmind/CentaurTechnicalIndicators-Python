# CLAUDE.md

Claude Code operating notes for this repo. **[`AGENTS.md`](AGENTS.md) is
canonical** for every standing convention — pre-PR gates, branch/commit format,
PR shape, scope discipline, stop-and-report, changelog coupling, and worktree
isolation. This file adds only the Claude-Code-facing bits; it does not repeat
`AGENTS.md`.

## Effort
If your task comes as a brief with an `Effort:` line (`low` / `medium` / `high`), set the session effort from it with `/effort <level>`.

## Plan before auto-editing
For non-trivial work, plan before editing — use plan mode before auto-applying changes. Honor the stop-and-report rule in `AGENTS.md`: when a gate fails unexpectedly or a test value shifts, stop and report rather than working around it.

## Running the gates
Inside the worktree's `.venv`: `maturin develop` → `python -m pytest` (pass signal `N passed`) → `cargo fmt --all -- --check`. Full gate definitions and the CI-divergence note live in `AGENTS.md`.
