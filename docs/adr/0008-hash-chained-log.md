# ADR 0008: Hash-chained run log

Status: accepted, 2026-12-17

## Context

The rules require a log of 6 hours of unattended work and disqualify faked logs.

## Decision

Every event has a sequence number and the SHA-256 of the previous line. Heartbeats every 10 minutes. `lumen log verify` checks the chain. A human-readable view and a JSONL view come from the same events.

## Consequences

Tampering is detectable, and outside timestamps (commits, PRs, SonarQube analyses) back the log up.
