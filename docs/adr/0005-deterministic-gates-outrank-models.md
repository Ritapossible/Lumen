# ADR 0005: Deterministic gates outrank model judgment

Status: accepted, 2026-12-17

## Context

A model reviewer can be talked into approving a broken change. Tests, type checks, diff limits and SonarQube analysis cannot.

## Decision

Gates run first, in a fixed order. The Reviewer agent runs only when all gates pass and can only refuse, not override a failed gate.

## Consequences

Fewer false accepts. Some correct fixes will be refused by strict diff limits; the refusal log makes that visible.
