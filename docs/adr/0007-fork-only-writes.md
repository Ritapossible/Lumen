# ADR 0007: Lumen only writes to its own fork

Status: accepted, 2026-12-17

## Context

A night crew that can push to someone else's repository is not something a real team would leave running.

## Decision

Target is a fork (`Ritapossible/sqlite-utils`). The GitHub token is scoped to it. The git tool refuses any other remote. No auto-merge.

## Consequences

Safe to leave running. Accepted fixes wait for a human in the morning.
