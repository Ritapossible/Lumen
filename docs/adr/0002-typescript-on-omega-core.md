# ADR 0002: TypeScript on Omega's core library

Status: accepted, 2026-12-17

## Context

Agents must run on Omega. Omega's agents, tools and workflows are defined in TypeScript (Node 22.18+); Python can only call a served agent through `omega-client`. The npm packages are `@future-agi/omega-core`, `@future-agi/omega-sdk`, `@future-agi/omega` (CLI); the event page warns against the `@omega` scope.

## Decision

Write Lumen in TypeScript and use `@future-agi/omega-core` directly: `defineWorkflow`, `AgentWorkflowRunner`, `SubagentSupervisor`, tools and agents. Keep Omega calls behind thin adapters in `src/workflow/` and `src/tools/tirion.ts`.

## Consequences

Full use of Omega's checkpoints, journal and supervisor. The target repo being Python does not matter: Lumen only runs its commands. Risk that docs and the installed version differ is contained in the adapters.
