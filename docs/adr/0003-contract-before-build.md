# ADR 0003: Pass criteria are frozen before Tirion runs

Status: accepted, 2026-12-17

## Context

An agent that writes code and then decides what success means will tend to grade itself kindly. The idea for Lumen is that pass criteria are written before Tirion acts.

## Decision

The Planner writes a Contract (schema in ARCHITECTURE.md 4.1). The freeze step validates it, stores it with its SHA-256, and logs it. Every gate re-checks the hash.

## Consequences

Clear, auditable reason for every accept or refuse. Slightly less flexible: a fix that needs a second file is refused rather than allowed to grow, which is the right default for unattended work.
