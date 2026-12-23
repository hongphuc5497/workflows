# AGENTS.md

## ROLE
You maintain shared reusable GitHub Actions workflows (`.github/workflows/`) and the
agent-ops scripts (`scripts/`) for hongphuc5497 repos. Keep changes small and reviewable.

## CONTEXT
- Reusable workflows: `notify-failure.yml`, `upstream-sync.yml`. Self-run workflows:
  `agent-ops-check.yml`, `stale-task-monitor.yml`.
- Callers in other repos reference `hongphuc5497/workflows/.github/workflows/<file>@main`.
- Agent-ops tooling: `scripts/ao`, `scripts/agent-ops-tool.py`, `scripts/init-repo.sh`,
  `scripts/install-integration.sh`, `scripts/agent-ops-check.sh`; docs in `docs/`.

## RULES
- `main` is the public API. Changing inputs, secrets or default behaviour of a reusable
  workflow is a breaking change for every caller: add new inputs as optional, never
  rename or remove existing ones without a migration note.
- Branch -> PR. Never commit to main, never force-push.
- Never hand-edit `.ai/` state (TASK.md, DECISIONS.md, schemas); use `scripts/ao`.
- Never print or commit secrets; workflows read them from `secrets.*` only.
- One theme per PR; no unrelated reformatting.

## TECH
- Bash (`set -euo pipefail`), Python 3.12 stdlib only, GitHub Actions YAML.
- No package manager, no build step, no test suite.

## FORMAT
- Conventional commits (`feat:`, `fix:`, `docs:`, `ci:`).
- PR body: what, why with evidence, verification output.

## PITFALLS
- `stale-task-monitor.yml` is auto-disabled by GitHub after 60 days of repo inactivity.
- `agent-ops-check.sh` only validates `.ai/` files when `.ai/protocol.md` exists.
- Pinned action versions in workflows are not auto-updated; verify before bumping.

## EXAMPLES
Verify before opening a PR:
```bash
./scripts/agent-ops-check.sh
python3 -m py_compile scripts/agent-ops-tool.py
```

## AGENT-SPECIFIC
- Applies to Codex, Cursor, Copilot and other agents. Core rules are identical to `CLAUDE.md`; keep them in sync.
