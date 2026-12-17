# Lumen delivery plan

Deadline: Wed 23 Dec 2026, 7:29 PM Lagos (11:59 PM IST). Internal deadline: Wed 23 Dec,
12:00 noon Lagos, so there are seven hours of slack for upload problems.

All times below are Lagos time (WAT, UTC+1).

## Definition of done

The entry is done when every box is ticked:

- [ ] `main` of `Ritapossible/Lumen` passes the event's SonarQube quality gate.
- [ ] Lumen's code was written through Tirion sessions, listed in `docs/tirion-sessions.md`.
- [ ] One night run of 6 hours or more with no human input, log committed under `runs/`,
      `lumen log verify` passes on it.
- [ ] Pull-the-plug test passes from a clean clone by following the README alone.
- [ ] At least three accepted pull requests on the fork, each with a passing SonarQube Cloud
      PR analysis, and at least one refusal that produced a lesson the planner used.
- [ ] Morning report for that night committed.
- [ ] Demo video, 3:00 or less, uploaded.
- [ ] README: what the agents do, how to run them, the pull-the-plug steps, other AI tools used.
- [ ] Submission form, SonarQube Cloud project link, feedback form sent.

## Milestones

| # | When | Milestone | Exit check |
| --- | --- | --- | --- |
| M0 | Thu 17 Dec | Plan and accounts | This plan merged. Accounts and keys in [SETUP.md](SETUP.md) done. Fork created. Both SonarQube Cloud projects exist. Event gate question asked on Discord. |
| M1 | Fri 18 Dec | Walking skeleton | `lumen night start` runs a task workflow with fake Planner, fake Tirion and fake Sonar, end to end, with checkpoints and the hash-chained log. CI green, quality gate green on `main`. |
| M2 | Sat 19 Dec | Real Tirion, real Sonar | Scout reads the real target issues. One real task: Planner contract, Tirion fix in a worktree, gates, PR on the fork, SonarQube PR analysis read back. |
| M3 | Sun 20 Dec | Durable and honest | Pull-the-plug script passes 5 times in a row at random kill points. Reviewer, refusal log, lessons, morning report working. |
| M4 | Sun 20 Dec night | Rehearsal night | First full unattended run, 7 hours planned. If it passes the checks, it is already a valid run log. |
| M5 | Mon 21 Dec | Fix what the night showed | Bugs from the rehearsal fixed. README written. |
| M6 | Mon 21 Dec night | Record night | The run we submit. Start by 10 PM, stop by 6 AM. |
| M7 | Tue 22 Dec | Video | Record and edit. Spare night available Tue 22 Dec if M6 failed. |
| M8 | Wed 23 Dec, by noon | Submit | Everything on the definition of done. |

Two full nights before the last day is deliberate: a power cut, a provider outage or a laptop
going to sleep can each spoil a night, and the rules give no second chance after the deadline.

## Work breakdown

Each line is one Tirion session (see [BUILD_TICKETS.md](BUILD_TICKETS.md) for the prompts).
Estimates are working hours.

| Ticket | Milestone | Work | Est. |
| --- | --- | --- | --- |
| T01 | M1 | Repo scaffold: TypeScript, pnpm, Vitest with coverage, ESLint, tsc strict, GitHub Actions CI with SonarQube Cloud scan | 2 |
| T02 | M1 | Config loader and schema, secret loading from env | 1 |
| T03 | M1 | Hash-chained event log, heartbeat, `lumen log verify` | 2 |
| T04 | M1 | Ledger (append-only JSONL, replay to state) | 1.5 |
| T05 | M1 | Task workflow with Omega (`defineWorkflow`, `AgentWorkflowRunner`), checkpoint saver, resume | 3 |
| T06 | M1 | Night loop and CLI (`start`, `resume`, `status`), budget and stop rules | 2 |
| T07 | M2 | SonarQube Cloud client (issues search, PR quality gate status, PR issues) and Scout ranking | 2 |
| T08 | M2 | Planner agent and contract schema, freeze step | 2 |
| T09 | M2 | Git tools: worktree reset, diff stats, deterministic branch, push | 1.5 |
| T10 | M2 | Tirion worker: profile, sandbox env allow-list, task file, result parsing, exit codes | 3 |
| T11 | M2 | Gates: diff guard, command runner with limits, contract hash check | 2 |
| T12 | M2 | GitHub tools: open or reuse PR, close with comment, wait for SonarQube PR analysis | 2 |
| T13 | M3 | Reviewer agent | 1.5 |
| T14 | M3 | Refusal log, Teacher, lessons into Planner prompt | 2 |
| T15 | M3 | Reporter and fact check of numbers | 2 |
| T16 | M3 | Reconcile on resume, `scripts/pull-the-plug.sh` | 2.5 |
| T17 | M5 | README, run guide, demo seed | 2 |

About 34 working hours over five days. If time runs short, cut in this order: written lessons
(keep deterministic ones), the Reviewer agent (keep gates), the fact check on the report. Never
cut: frozen contract, gates, durability, the log.

## Target repository setup (M0)

1. Fork `simonw/sqlite-utils` to `Ritapossible/sqlite-utils` after the start (it is Apache-2.0;
   the FAQ allows forks).
2. Import the fork into SonarQube Cloud as the target project.
3. Add a SonarQube scan to the fork's GitHub Actions so every pull request gets analysed, and
   check on a test PR that the PR analysis and gate status show up through the API.
4. Note the open issue count by rule. Pick the starting `rulesAllow` list from rules that are
   common in the fork and low-risk to fix (unused variables, redundant code, simple naming,
   merge-able `if` statements). Leave cognitive complexity for later in the week.
5. Turn off the fork's heavy test matrix for Lumen's PRs (one Python version, Linux only) so
   checks finish fast. This change is on the fork only.

Backups if sqlite-utils turns out to have too few suitable issues: `expressjs/express`, then
`axios/axios`.

## Night run procedure

See [RUNBOOK.md](RUNBOOK.md).

## Demo video script (target 2:45)

| Time | Shot |
| --- | --- |
| 0:00–0:15 | Problem in one line, then the morning report on screen: "While I slept, Lumen fixed N SonarQube issues and refused M, with reasons." |
| 0:15–0:45 | Tirion building Lumen: a real session with SonarQube checks rows visible, then the green quality gate on `main` in SonarQube Cloud. |
| 0:45–1:25 | One task, sped up: Scout picks an issue, the frozen contract, Tirion in the worktree with SonarQube checks, gates passing, the PR on the fork with its SonarQube PR analysis. |
| 1:25–2:10 | Pull-the-plug, real time: log shows `BUILD_STARTED`, `kill -9`, `lumen night resume`, log shows finished steps skipped and the build redone from a clean worktree. |
| 2:10–2:35 | The 6-hour log: first and last lines, heartbeats, `lumen log verify` passing; a refusal and the lesson it taught. |
| 2:35–2:45 | Close: repo link and SonarQube project link. |

## Communication

Questions for organisers go to the WeMakeDevs Discord. Tirion questions to Tirion GitHub
Discussions, Sonar to the Sonar Community, Omega to its GitHub issues (Resources page).
