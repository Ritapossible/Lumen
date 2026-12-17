# AGENTS.md

Instructions for any coding agent working in this repository, Tirion first. Read `MEMORY.md`
and `docs/ARCHITECTURE.md` before starting a task.

## Rules that protect the hackathon entry

- Tirion is the main tool for writing code here. Other AI tools may help plan or review; list
  them in the README.
- Never commit secrets, `.env` files, tokens or anything under `.lumen/`.
- Never change the SonarQube quality gate or add `NOSONAR`, `sonar.exclusions` or coverage
  exclusions to make it pass. Fix the code instead.
- Never write code that pushes to, or opens pull requests on, any repository other than the
  configured target fork.
- Do not copy code from other projects of the author (Aurly, Owambe and others). Everything
  is written during the event.

## Stack

- TypeScript, `strict: true`, ES modules, Node 22.18 or later, pnpm.
- Omega from npm as `@future-agi/omega-core` (and `@future-agi/omega` for the CLI). Never
  install anything from the `@omega` npm scope.
- Vitest with v8 coverage (`coverage/lcov.info`), ESLint.
- `pnpm check` runs typecheck, lint and tests. It must pass before you finish.

## Code conventions

- Small modules with one job, matching the layout in `docs/ARCHITECTURE.md` section 9.
- Outside systems (Tirion, git, GitHub, SonarQube Cloud, models) sit behind interfaces so tests
  use fakes. No network in unit tests.
- Every tool step must be safe to run twice. Say in a comment why, when it is not obvious.
- Errors carry a reason code from the fixed enum; no bare `throw new Error("failed")`.
- No `any`. Validate every outside input (config, model output, API responses) with a schema.
- Secrets come from environment variables only and never reach logs.
- Keep new code covered: the quality gate checks coverage on new code.

## Commits and pull requests

- Small PRs, one ticket each, title `T<nn>: <what>`.
- Commit messages in the imperative, first line under 72 characters.
- After a Tirion session, add its session id to `docs/tirion-sessions.md`.

## When unsure

Follow the design docs. If the installed version of a library differs from what the docs
describe, follow the installed version and note it in `MEMORY.md`.
