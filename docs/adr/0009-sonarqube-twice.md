# ADR 0009: SonarQube Cloud checks each fix twice, inside and outside Tirion

Status: accepted, 2026-12-17

## Context

20 points go to how well Tirion and SonarQube Cloud work together with Omega. Tirion's SonarQube checks guide and verify its own work, but a builder should not be the only one checking its work.

## Decision

Tirion runs with SonarQube checks pointed at the target project. Lumen then opens a PR on the fork and reads the independent SonarQube Cloud PR analysis: gate status, original issue gone, no new issues.

## Consequences

Two views of the same rules: one guides the fix, one confirms it. Costs a few minutes of waiting per task.
