# ADR 0006: Checkpoints, tool journal and ledger for durability

Status: accepted, 2026-12-17

## Context

The pull-the-plug test requires resuming from the last saved step without redoing finished work. Omega takes a checkpoint after each superstep, but keeps them in memory unless saved, and its docs say a SIGKILL during a journaled tool call can leave an indeterminate step.

## Decision

Save every checkpoint atomically to disk; give the runtime a file tool journal per task; keep an append-only night ledger as the source of truth; make every step safe to repeat; reconcile outside state and resume under a new run id when the journal reports an indeterminate step.

## Consequences

Finished steps never run twice. The step that was cut off is redone from a clean state, and the log says so plainly.
