# MEMORY.md

The project's working memory: current state, decisions, verified facts and open questions.
Every agent or person working on Lumen reads this first and updates it when something changes.
Keep it short; detail lives in `docs/`. Newest entries first in each section.

## Current state

- 2026-12-17: Planning docs written (this file, `docs/`). No code yet. Next: M0 setup in
  `docs/SETUP.md`, then ticket T01 in Tirion.

## What Lumen is

A night crew of agents for Nightshift (WeMakeDevs, 17–23 Dec 2026): it takes SonarQube Cloud
issues from a fork of `simonw/sqlite-utils`, freezes pass criteria, has Tirion fix each issue in
a worktree, checks the fix with deterministic gates and SonarQube Cloud PR analysis, opens PRs
on the fork, logs refusals that teach the planner, and writes a morning report.

## Decisions (see docs/adr)

- ADR 0002: TypeScript on `@future-agi/omega-core`.
- ADR 0003: Contract frozen before Tirion runs.
- ADR 0004: Tirion headless, `fail-on-ask`, fresh worktree per task.
- ADR 0005: Deterministic gates outrank the Reviewer agent.
- ADR 0006: Checkpoints + tool journal + ledger; reconcile on indeterminate steps.
- ADR 0007: Writes only to the fork, no auto-merge.
- ADR 0008: Hash-chained log with heartbeats.
- ADR 0009: SonarQube Cloud checks each fix inside Tirion and again on the PR.

## Verified facts (with source and date)

- Hacking 17 Dec 12:01 AM IST to 23 Dec 11:59 PM IST = 16 Dec 7:31 PM to 23 Dec 7:29 PM Lagos.
  Source: event Overview and Rules pages, read 2026-12-17.
- Code, agents and SonarQube project must be created during the event. Rules page.
- Repo `Ritapossible/Lumen` created 2026-12-17 11:35 UTC (GitHub API).
- Main branch must pass "the event's SonarQube quality gate"; the gate may not be changed or
  weakened. Rules page.
- 6 h unattended with a log; answering an agent's prompt counts as touching. Rules and FAQ.
- Repo must be public, open-source licensed, README, no secrets. Rules page.
- Tirion headless: `--prompt`, `--format result-json|jsonl`, `--timeout`,
  `--prompt-permission-mode fail-on-ask`, `--resume <session_id>`, exit codes 0/1/2/3/75/130/143.
  Source: tirioncode.com/docs/automation, read 2026-12-17.
- Tirion SonarQube checks (Vortex): Guide, Verify, Solve; headless via `TIRION_VORTEX_TOKEN`,
  `_CLOUD`, `_ORGANIZATION`, `_PROJECT`; `tirion vortex status` exits 1 when not ready; depends
  on the organization offering Vortex. Source: tirioncode.com/docs/vortex, read 2026-12-17.
- Omega: TypeScript, Node >= 22.18; npm packages `@future-agi/omega*` (`@omega/*` are
  workspace-only names). Checkpoint after every superstep; save them yourself to resume after a
  kill; step in flight reruns; SIGKILL during a journaled tool call can give an indeterminate
  step. Source: future-agi/omega docs (installation, resume-after-a-crash,
  runtime-and-context-options), read 2026-12-17.
- sqlite-utils: Python >= 3.11, Apache-2.0, about 13k lines in `sqlite_utils/`, pytest.
  Source: repository, read 2026-12-17.

## Open questions

- Q1. Which quality gate is "the event's" gate, and how is it applied to our project?
  Ask in the WeMakeDevs Discord. (Owner: Rita)
- Q2. Does our SonarQube Cloud organization offer Vortex for Tirion's SonarQube checks?
  Check with `tirion vortex status`. (Owner: Rita)
- Q3. Night host: laptop or small cloud VM? (Owner: Rita, by Sat 19 Dec)
- Q4. Which model and budget for Tirion and for the Omega agents? (Owner: Rita)
- Q5. Commit author for this repo: Rita's GitHub identity only, or with co-author lines?
  (Owner: Rita)

## Conventions

See `AGENTS.md`.
