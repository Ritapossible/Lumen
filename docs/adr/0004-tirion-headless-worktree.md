# ADR 0004: Tirion runs headless in a fresh worktree per task

Status: accepted, 2026-12-17

## Context

Tirion is the code-writing agent. Unattended runs must never wait for a person, and a killed build must not leave half-edits behind.

## Decision

Run `tirion --prompt @file --format result-json --timeout N --prompt-permission-mode fail-on-ask --cd <worktree>` under Omega's `SubagentSupervisor`, in a `LocalSandbox` with `inheritEnv: false`. Each task gets a worktree reset to the night's base commit.

## Consequences

Builds are isolated and repeatable, which makes the pull-the-plug test honest. Tirion never sees Lumen's GitHub token. A task that needs permission fails fast instead of hanging.
