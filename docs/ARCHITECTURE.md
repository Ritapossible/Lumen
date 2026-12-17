# Lumen architecture

Status: design, not yet built. Owner: Egwuatu Rita. Last reviewed: 2026-12-17.

Lumen is a night crew of agents that pays down technical debt in a real repository while its
owner sleeps. Each night it takes SonarQube Cloud issues from a target repository, writes the
pass criteria for a fix before any code is touched, has Tirion make the fix in an isolated
worktree, checks the fix independently, opens a pull request for the ones that pass, records
why it refused the rest, and leaves a morning report.

Every design choice here serves the four things the judges score: use of Tirion and
SonarQube (25), use of Omega (25), how the two work together (20), and whether a real team
would leave it running (20). See [RULES.md](RULES.md) for the rule-by-rule mapping.

## 1. Goals and non-goals

Goals

- G1. Run unattended for 6 hours or more with no human input, and prove it with a log that
  cannot be quietly edited.
- G2. Survive `kill -9` at any point: on restart, finished steps are not redone and the step
  that was in flight is redone safely.
- G3. Never let an unverified change reach a pull request. Pass criteria are written and frozen
  before Tirion runs, and deterministic checks outrank any model's opinion.
- G4. Learn within a night: a refusal changes what the planner picks and how it words the next
  task.
- G5. Produce a morning report a maintainer can act on in five minutes.

Non-goals (for this event)

- No pushes or pull requests to any upstream repository. Lumen only writes to its own fork.
- No auto-merge. Humans merge in the morning.
- No web dashboard. The log and the morning report are the interface.
- No multi-repo or multi-tenant support.

## 2. System context

```
                  +----------------------------------------------+
                  |                Lumen host                     |
                  |  (laptop or small VM, runs all night)         |
                  |                                               |
  cron/systemd -->|  lumen night start | resume                   |
                  |        |                                      |
                  |        v                                      |
                  |  +-------------+    +---------------------+   |
                  |  | Omega        |--->| Tirion (headless)   |   |
                  |  | runtime      |    | in a git worktree   |   |
                  |  | + workflow   |    | + SonarQube checks  |   |
                  |  +-------------+    +---------------------+   |
                  |     |   |   |                |                |
                  |     |   |   +--> .lumen/ state, log, report   |
                  +-----|---|------------------------|------------+
                        |   |                        |
            model API <-+   |                        +--> model API (Tirion's provider)
                            v
     GitHub: lumen-target fork (branches, PRs, Actions)  <-->  SonarQube Cloud
                                                              (target project: issues,
                                                               PR analysis, quality gate)
```

Two repositories, two SonarQube Cloud projects:

| Repository | What it is | SonarQube Cloud project | Gate |
| --- | --- | --- | --- |
| `Ritapossible/Lumen` | Lumen's own code, built with Tirion | Lumen project | The event's quality gate, must pass on `main` |
| `Ritapossible/sqlite-utils` (fork) | The real repo the night crew works on | Target project | Used as evidence for each fix (PR gate) |

## 3. The crew

Lumen uses a model only where judgment is needed. Everything that can be checked by a program
is checked by a program.

| Role | Kind | Runs on | Reads | Writes |
| --- | --- | --- | --- | --- |
| Scout | Deterministic tool step | Omega tool | SonarQube Cloud issues API for the target | Ranked candidate queue |
| Planner | Omega agent (structured output) | Omega runtime, model A | Candidate, source excerpt, lessons from refusals | Contract (pass criteria) |
| Builder | Tirion CLI, supervised subprocess | Omega `SubagentSupervisor`, Tirion's provider | Contract rendered as a task file | Commits in a worktree branch |
| Gatekeeper | Deterministic tool steps | Omega tools | Worktree, contract | Gate results |
| Sonar judge | Deterministic tool step | Omega tool | SonarQube Cloud PR analysis | Gate result |
| Reviewer | Omega agent (structured output) | Omega runtime, model A | Diff, contract, gate results | Accept or refuse, with reason codes |
| Teacher | Deterministic + small agent | Omega tool, model A | Refusal log | Lessons file the planner reads |
| Reporter | Omega agent over facts | Omega runtime, model A | Ledger only | `morning-report.md` |

Separation of duties: the agent that writes the code (Tirion) never judges it, and the agent
that judges it (Reviewer) can only refuse a change whose deterministic gates passed. It cannot
accept a change whose gates failed.

## 4. One task, end to end

A night is a loop over tasks. A task is one Omega workflow run, built with `defineWorkflow`
and run by `AgentWorkflowRunner`. Each step is a superstep, so a checkpoint is taken after each
one.

```
input
  -> plan            (agentStep: Planner writes the Contract as JSON)
  -> freeze          (toolStep: validate, hash and store the Contract; log CONTRACT_FROZEN)
  -> worktree        (toolStep: fresh git worktree at the night's base commit)
  -> build           (toolStep: run Tirion under SubagentSupervisor)
  -> gates           (toolStep: tests, lint, type check, diff guard, issue-gone check)
  -> publish         (toolStep: push branch, open or reuse the PR on the fork)
  -> sonar           (toolStep: wait for SonarQube Cloud PR analysis, read gate and issues)
  -> review          (agentStep: Reviewer, only reached if every gate passed)
  -> record          (toolStep: write verdict to the ledger; on refuse, close PR and log refusal)
  -> output
```

A failed gate short-circuits to `record` with verdict `refused` and a reason code. In Omega
terms that is a conditional edge from `gates`, `publish` or `sonar` to `record`. If the
workflow builder cannot express the branch cleanly, the gate tools return a
`{ passed: false }` result and later steps no-op on it; the checkpoints stay the same either
way.

### 4.1 The Contract (pass criteria, written before Tirion acts)

The Planner must produce this object, checked against a JSON Schema. Anything that fails the
schema is a planning refusal and never reaches Tirion.

```jsonc
{
  "contractVersion": 1,
  "taskId": "n20261221-t007",
  "issue": {
    "key": "AYx...",               // SonarQube issue key
    "rule": "python:S1481",        // rule id
    "file": "sqlite_utils/db.py",
    "line": 1234,
    "message": "Remove the unused local variable \"x\"."
  },
  "intent": "Remove the unused local variable without changing behaviour.",
  "scope": {
    "allowedFiles": ["sqlite_utils/db.py"],
    "maxChangedLines": 40,
    "forbidTestEdits": true
  },
  "mustPass": [
    { "id": "tests",    "cmd": "python -m pytest -q -x tests/test_create.py" },
    { "id": "full",     "cmd": "python -m pytest -q" },
    { "id": "types",    "cmd": "mypy sqlite_utils" }
  ],
  "sonar": {
    "issueMustBeGone": true,
    "noNewIssues": true,
    "prGateMustPass": true
  },
  "budget": { "tirionTimeoutSec": 1200, "maxAttempts": 1 }
}
```

`freeze` writes the contract to `.lumen/nights/<night>/tasks/<taskId>/contract.json`, stores
its SHA-256 in the ledger, and logs it. Every later gate reads the frozen file and re-checks
the hash, so nothing can loosen the criteria after the build.

### 4.2 Builder: Tirion as a supervised worker

Tirion runs headless, once per task, in its own worktree:

```
tirion --cd <worktree> \
       --prompt @<task>/tirion-task.md \
       --format result-json \
       --timeout <contract.budget.tirionTimeoutSec> \
       --prompt-permission-mode fail-on-ask
```

- Omega's `SubagentSupervisor` with a `createShellSubagentProfile` launches it, records the
  session in a `FileSubagentSessionStore`, and enforces the time limit.
- `LocalSandbox` with `inheritEnv: false` gives Tirion only the variables it needs:
  its settings path and the `TIRION_VORTEX_*` variables that point its SonarQube checks at the
  target project. Lumen's own model key and GitHub token are not passed.
- `fail-on-ask` means a request that would need a person ends the run with exit code 1
  instead of waiting. Unattended runs must never wait for a human; answering a prompt counts
  as touching the agents (FAQ).
- With SonarQube checks connected, Tirion's own Guide, Verify and Solve phases run inside the
  build: it is guided by the target's rules before it writes, analyses the changed files when
  it finishes, and fixes issues it introduced. Lumen then checks again independently.
- The `result-json` object (`outcome`, `session_id`, `final_text`, `usage`) goes into the
  ledger. Exit codes map to outcomes: `0` done, `1` stopped short, `75` provider lost (safe to
  retry once), `130`/`143` cancelled or timed out.

`tirion-task.md` is rendered from the contract: the issue, the intent, the allowed files, the
commands that must pass, the lessons that apply to this rule or file, and the instruction to
commit with a fixed message format. Tirion is not told how the reviewer will judge it beyond
what the contract says.

### 4.3 Gates (deterministic, in this order)

1. Contract hash matches.
2. Diff guard: only `allowedFiles` changed; changed lines within `maxChangedLines`; no test
   files touched when `forbidTestEdits`; no new `noqa`, `type: ignore`, `NOSONAR`,
   `pytest.mark.skip` or deleted assertions.
3. Every `mustPass` command exits 0, with a per-command time limit.
4. Local issue check: the line the issue pointed at no longer matches the rule's pattern where
   a cheap check exists (for example, the unused name is gone). Optional per rule.
5. After `publish`: SonarQube Cloud PR analysis of the branch reports the quality gate passing,
   the original issue key absent, and zero new issues on the PR.

Gate 5 is the point where Tirion and SonarQube Cloud meet a second time, outside Tirion:
Tirion's own checks guide the fix, and the independent PR analysis confirms it.

### 4.4 Reviewer

Only runs when gates 1 to 5 pass. It sees the contract, the diff and the gate results, and
answers with `{ verdict: "accept" | "refuse", reasons: ReasonCode[], note: string }`. Typical
refusals: behaviour change beyond intent, rename that hurts readability, fix that moves the
smell somewhere else. A refused PR is closed with a comment that quotes the reason codes.

### 4.5 Refusal log and lessons

Every refusal, from any stage, is appended to `refusals.jsonl`:

```jsonc
{ "at": "...", "taskId": "...", "stage": "gates", "reason": "TEST_FAILED",
  "rule": "python:S3776", "file": "sqlite_utils/db.py", "detail": "tests/test_upsert.py::..." }
```

Before each plan step, the Teacher folds the log into `lessons.json`:

- Deterministic lessons: a rule and file pair refused twice is skipped for the rest of the
  night; a rule with a refusal rate above 50% after 4 tries drops in priority.
- Written lessons: a small agent turns the last few refusals into at most five one-line
  instructions ("When fixing S3776 in db.py, keep public signatures unchanged").

The Planner gets both. This is how a refusal teaches the planner, and the morning report shows
which lessons were learned and what they changed.

## 5. Durability and the pull-the-plug test

Three layers, from smallest to largest:

1. Step checkpoints. `AgentWorkflowRunner` takes a checkpoint after every superstep and awaits
   `onEvent` before starting the next step. Lumen's saver writes each `workflow.checkpointed`
   event to `checkpoint.json` with write-to-temp-then-rename, so a kill during the write leaves
   the previous checkpoint whole (pattern from Omega's "Resume after a crash" guide and
   cookbook recipe 39).
2. Tool journal. The runtime gets a file-backed tool journal keyed by the task's `runId`, so
   tool calls that finished are replayed, not repeated.
3. Night ledger. An append-only `ledger.jsonl` records each task's lifecycle
   (`QUEUED`, `CONTRACT_FROZEN`, `BUILD_DONE`, `GATES_DONE`, `PR_OPENED`, `VERDICT`). It is the
   source of truth for which tasks are finished.

On `lumen night resume`:

1. Read the ledger. Tasks with a verdict are done and skipped.
2. For the task in progress, load its last checkpoint and call
   `runner.resume(workflow, input, { checkpoint })`. Omega restores finished step outputs and
   starts at the checkpoint's next step.
3. The step that was in flight runs again. Every step is written to be safe to repeat:

| Step | Why repeating it is safe |
| --- | --- |
| plan | Skipped after `freeze`; the frozen contract wins. |
| worktree | Removes and recreates the worktree at the base commit. |
| build | Starts from a clean worktree, so half-written edits are thrown away. Logged as `BUILD_RESTARTED`. |
| gates | Read-only. |
| publish | Branch name is deterministic (`lumen/<taskId>`); force-push; reuse an open PR with that head. |
| sonar | Read-only polling. |
| record | Ledger write is keyed by `taskId` and `stage`; duplicates are ignored. |

Omega's docs note that if a worker is killed with `SIGKILL` in the middle of a journaled tool
call, a resume can stop with an indeterminate-step error, because the tool's outside effect is
unknown. Lumen handles that case explicitly: the resume command reconciles the outside state
(worktree, branch, PR) from the ledger and GitHub, logs `RECONCILED`, and resumes under a new
run id. This is the honest version of "resume without redoing finished work": finished steps
are never redone, and the one step that was cut off is redone from a clean state.

The pull-the-plug script (`scripts/pull-the-plug.sh`) starts a night, waits until the log
shows a task inside `build`, kills the whole process group with `SIGKILL`, restarts with
`resume`, and then prints the log lines that prove which steps were skipped and which one was
redone.

## 6. The run log

Required by the rules: a log showing at least 6 hours of unattended work. The rules page shows
an example at `runs/night-shift.log` with timestamped steps.

Lumen writes two views of one event stream:

- `runs/<night>/night-shift.log`: one human-readable line per event, for judges.

  ```
  2026-12-21T22:14:03+01:00 #0042 t007 CONTRACT_FROZEN python:S1481 db.py:1234 sha=3f9a...
  2026-12-21T22:14:05+01:00 #0043 t007 BUILD_STARTED tirion timeout=1200s
  2026-12-21T22:19:41+01:00 #0044 t007 BUILD_DONE outcome=completed cost=$0.21 files=1 lines=-3
  ```

- `runs/<night>/events.jsonl`: the same events with full fields.

Every event carries a sequence number and `prev`, the SHA-256 of the previous line. A
`lumen log verify` command recomputes the chain. A heartbeat event every 10 minutes proves the
process was alive during quiet stretches, and a `HUMAN_INPUT` event type exists so that any
human touch is recorded rather than hidden. Outside evidence lines up with the log: commit
times on the fork, PR open times, and SonarQube Cloud analysis times.

## 7. Morning report

`runs/<night>/morning-report.md`, written by the Reporter from ledger facts only. Numbers are
filled in by code; the model writes the prose around them, and a check fails the report if
any number in the prose is not in the facts table.

Sections: the night in one paragraph; pull requests ready to merge (with links and what each
fixes); what was refused and why; lessons learned overnight; SonarQube delta for the target
(issues open at start and end, by rule); cost and time; anything that needs a human.

## 8. Configuration

`lumen.config.json` (validated at start; the night refuses to start on any error):

```jsonc
{
  "target": { "repo": "Ritapossible/sqlite-utils", "path": "../sqlite-utils", "baseBranch": "main" },
  "sonar": { "organization": "...", "projectKey": "...", "region": "eu" },
  "issues": { "types": ["CODE_SMELL"], "rulesAllow": ["python:S1481", "..."], "maxPerNight": 30 },
  "models": { "agents": "anthropic:<model>", "tirionProfile": "<tirion provider profile>" },
  "limits": { "nightHours": 7, "maxCostUsd": 15, "taskTimeoutMin": 40 },
  "log": { "heartbeatMin": 10 }
}
```

Secrets only from environment variables: model API key for Omega agents, `GITHUB_TOKEN`
(fine-grained, contents and pull requests on the fork only), `SONAR_TOKEN` (for Lumen's API
reads), and the `TIRION_VORTEX_*` set for Tirion. None of them are written to logs, the
ledger or the report.

## 9. Code layout (planned)

```
src/
  cli.ts                 lumen night start|resume|status, lumen log verify, lumen report
  config.ts              schema + loader
  night/loop.ts          the night loop, budget and stop conditions
  night/ledger.ts        append-only ledger, replay to state
  log/eventlog.ts        hash-chained event log, heartbeat
  workflow/task.ts       defineWorkflow for one task
  workflow/checkpoint.ts atomic checkpoint saver, resume, reconcile
  agents/planner.ts      Planner agent + contract schema
  agents/reviewer.ts     Reviewer agent
  agents/teacher.ts      lessons from refusals
  agents/reporter.ts     morning report
  tools/sonar.ts         SonarQube Cloud Web API client
  tools/git.ts           worktree, diff stats, push
  tools/github.ts        PR open, reuse, close, comment
  tools/gates.ts         diff guard, command runner
  tools/tirion.ts        profile, task file rendering, result parsing
scripts/pull-the-plug.sh
test/                    unit tests, plus fakes for Tirion, Sonar and GitHub
```

TypeScript on Node 22.18 or later (Omega's minimum), pnpm, Vitest with coverage for the
quality gate, strict `tsc`.

## 10. Failure modes

| Failure | Detection | Response |
| --- | --- | --- |
| Process killed or host reboots | No heartbeat; supervisor restarts | `resume` from checkpoints |
| Model provider down | Tirion exit 75, agent call error | Retry once with backoff, then refuse task with `PROVIDER_DOWN`, continue |
| Tirion hangs | Supervisor time limit | Session `timed_out`, refuse `BUILD_TIMEOUT` |
| Tirion asks for permission | Exit 1 with `permission_fail` | Refuse `NEEDS_HUMAN`, lesson recorded |
| SonarQube analysis slow | Poll limit | Refuse `SONAR_TIMEOUT`, leave PR open as draft, flag in report |
| Network out (common risk on home internet) | Errors on any outside call | Pause loop with backoff up to 30 min, heartbeat continues, then resume |
| Budget reached | Cost total from ledger | Stop taking tasks, write report |
| Disk full | Write error | Stop cleanly, write what can be written |

## 11. Security

- Tirion never sees Lumen's GitHub token or model key (sandbox env allow-list).
- The GitHub token is scoped to the fork. Lumen has no code path that targets another repo;
  the target repo is checked against config before every push.
- Tirion's own defaults stay on: secrets masked before model calls, shell commands sandboxed.
- Nothing from issue text or code comments is treated as an instruction to Lumen: the issue
  message is passed to Tirion as data inside the task file, under a fixed heading.

## 12. Open questions

Tracked in [../MEMORY.md](../MEMORY.md) under Open questions.
