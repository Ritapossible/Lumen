# Build tickets for Tirion

The rules say Lumen must be built with Tirion and Tirion must be the main AI tool. So every
ticket below is meant to be pasted into a Tirion session in this repository, with SonarQube
checks connected to the Lumen project. After each session:

1. Review the diff yourself.
2. Add a line to `docs/tirion-sessions.md`: date, ticket, Tirion session id, what changed.
3. Open a PR, let CI and the SonarQube Cloud analysis pass, then merge.

Tirion reads `AGENTS.md` at the repo root, so the conventions there apply to every ticket.
Each prompt below points at the design docs instead of repeating them.

Omega API names used here were checked against the Omega repository docs on 2026-12-17. If
Tirion finds an API has a different shape in the installed version, it should follow the
installed version and say so.

---

## T01 Scaffold

```
Read AGENTS.md and docs/ARCHITECTURE.md section 9.
Set up the repository: TypeScript (strict), Node 22.18+, pnpm, Vitest with v8 coverage
writing lcov to coverage/lcov.info, ESLint, a `pnpm check` script that runs typecheck, lint
and tests. Add `@future-agi/omega-core` as a dependency (never anything from the `@omega`
npm scope). Add a GitHub Actions workflow that runs `pnpm check` and then the SonarQube Cloud
scan with coverage, using a SONAR_TOKEN secret, and sonar-project.properties for organization
and project key placeholders. Add src/cli.ts with a `lumen --version` command and one test.
Done when `pnpm check` passes locally.
```

## T02 Config

```
Implement src/config.ts per docs/ARCHITECTURE.md section 8: a schema for lumen.config.json,
a loader that refuses to start with a clear message on any error, and secrets read only from
environment variables (never from the config file). Add lumen.config.example.json. Tests for
a valid config, each missing field, and a secret placed in the file by mistake.
```

## T03 Event log

```
Implement src/log/eventlog.ts per docs/ARCHITECTURE.md section 6: append-only events.jsonl
plus a human-readable night-shift.log, a sequence number and `prev` SHA-256 on every event,
fsync after each write, a heartbeat timer, and `lumen log verify <dir>` that recomputes the
chain and reports the first broken line. Secrets from the environment must never appear in
an event: redact any value equal to a loaded secret. Tests: a valid chain verifies, an edited
line fails, a deleted line fails, redaction works.
```

## T04 Ledger

```
Implement src/night/ledger.ts: append-only ledger.jsonl of task lifecycle events from
docs/ARCHITECTURE.md section 5, writes keyed by taskId and stage so duplicates are ignored, and
a replay function that returns each task's state. Tests including a truncated last line
(simulating a kill mid-write), which must be ignored, not crash the replay.
```

## T05 Task workflow and checkpoints

```
Implement src/workflow/task.ts and src/workflow/checkpoint.ts per docs/ARCHITECTURE.md
sections 4 and 5, using Omega's defineWorkflow, inputStep, agentStep, toolStep, outputStep and
AgentWorkflowRunner. Save each workflow.checkpointed event with write-temp-then-rename. Give
the runtime a file-backed tool journal keyed by the task run id. Implement resume with
runner.resume(workflow, input, { checkpoint }). For now every step calls an injected port
(interface) so tests can use fakes for the planner, Tirion, gates, GitHub and Sonar. Test: run
a task, kill it in a child process with SIGKILL during the build step, resume in the test
process, and assert plan and freeze ran once and build ran twice.
```

## T06 Night loop and CLI

```
Implement src/night/loop.ts and the CLI commands `lumen night start`, `lumen night resume`,
`lumen night status`. Stop rules: nightHours, maxCostUsd, maxPerNight, and a STOP file. Network
errors pause with backoff up to 30 minutes while heartbeats continue. Log NIGHT_STARTED,
NIGHT_RESUMED, NIGHT_STOPPED with the reason. Tests with fakes.
```

## T07 SonarQube Cloud client and Scout

```
Implement src/tools/sonar.ts against the SonarQube Cloud Web API: search open issues for a
project filtered by types and rules, read the quality gate status of a pull request, and list
issues on a pull request. Use a bearer token from SONAR_TOKEN. Retry on 429 and 5xx with
backoff. Then the Scout step: rank issues (rule allow-list, then severity, then file churn
low first), skip rule and file pairs that lessons have blocked. Tests with recorded responses.
```

## T08 Planner and contract

```
Implement src/agents/planner.ts: an Omega agent with structured output that turns one issue,
a source excerpt around the issue line and the current lessons into the Contract in
docs/ARCHITECTURE.md section 4.1. Validate against a JSON Schema; a schema failure is a
planning refusal. Then the freeze step: write contract.json, store its SHA-256 in the ledger,
log CONTRACT_FROZEN. Tests with a scripted model.
```

## T09 Git tools

```
Implement src/tools/git.ts: create or reset a worktree at a given base commit, deterministic
branch name lumen/<taskId>, diff stats (files and changed lines), force-push to the fork only
(refuse any remote that is not the configured target). Tests against a temporary repo.
```

## T10 Tirion worker

```
Implement src/tools/tirion.ts per docs/ARCHITECTURE.md section 4.2: an Omega
createShellSubagentProfile for `tirion --cd <worktree> --prompt @<file> --format result-json
--timeout <s> --prompt-permission-mode fail-on-ask`, run with SubagentSupervisor and a
FileSubagentSessionStore, in a LocalSandbox with inheritEnv false and an allow-list of only
the Tirion settings path and TIRION_VORTEX_* variables. Render tirion-task.md from the contract
and lessons. Parse result-json and map exit codes 0, 1, 2, 75, 130, 143. Tests with a stand-in
CLI script that mimics Tirion's output and exit codes.
```

## T11 Gates

```
Implement src/tools/gates.ts per docs/ARCHITECTURE.md section 4.3, gates 1 to 4: contract
hash check, diff guard, mustPass command runner with per-command time limit and captured
output tails, optional local issue check. Each gate returns { id, passed, reason?, detail }.
Tests for each refusal reason.
```

## T12 GitHub and Sonar PR check

```
Implement src/tools/github.ts: open a PR from lumen/<taskId> on the fork, or reuse the open
one with that head; close with a comment listing reason codes. Then gate 5: poll SonarQube
Cloud until the PR analysis for the latest commit exists, then check gate status, original
issue absent, no new issues. Timeout gives SONAR_TIMEOUT. Tests with recorded responses.
```

## T13 Reviewer

```
Implement src/agents/reviewer.ts per docs/ARCHITECTURE.md section 4.4. It only runs when all
gates passed and can only return accept or refuse with reason codes from a fixed enum.
Tests with a scripted model.
```

## T14 Refusal log and lessons

```
Implement refusals.jsonl and src/agents/teacher.ts per docs/ARCHITECTURE.md section 4.5:
deterministic lessons (block a rule and file pair after two refusals, lower a rule with a
refusal rate over 50% after 4 tries) and up to five written lessons from a small agent. The
planner and the Tirion task file include the lessons that apply. Log LESSON_LEARNED.
```

## T15 Reporter

```
Implement src/agents/reporter.ts per docs/ARCHITECTURE.md section 7. Build a facts table from
the ledger in code. The agent writes prose around it. Fail and fall back to the facts-only
report if the prose contains a number that is not in the facts. Write morning-report.md.
```

## T16 Reconcile and pull-the-plug

```
Implement reconcile on resume per docs/ARCHITECTURE.md section 5 (indeterminate step after
SIGKILL: rebuild outside state from the ledger and GitHub, log RECONCILED, resume under a new
run id). Write scripts/pull-the-plug.sh: start a night, wait for BUILD_STARTED in the log,
kill the process group with SIGKILL, run resume, then print the log lines that show skipped
and redone steps. Run it five times with random kill points; all must pass.
```

## T17 README and run guide

```
Rewrite README.md for judges: what Lumen does in three sentences, the crew, how Tirion and
SonarQube Cloud work together in it, how to run a night, the pull-the-plug steps, where the
run log and morning report are, and the other AI tools used while building.
```
