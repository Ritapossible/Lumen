# Risk register

Likelihood and impact: H, M, L. Reviewed 2026-12-17.

| # | Risk | L | I | Mitigation | Owner |
| --- | --- | --- | --- | --- | --- |
| R1 | Unclear which quality gate is "the event's" gate; Lumen's `main` fails it | M | H (disqualifies) | Ask on Discord on day 1. Build with coverage and CI analysis from T01 so a strict gate (coverage on new code) passes. Never edit the gate. | Rita |
| R2 | Judges decide Lumen was not "built with Tirion" | M | H | All code written in Tirion sessions; session log in `docs/tirion-sessions.md`; other AI tools listed in README, used for planning and review only. | Rita |
| R3 | Power cut or internet drop breaks the 6-hour window | H in Nigeria | H | Two planned nights plus a spare. Cloud VM option. Network backoff keeps the process alive through short drops. | Rita |
| R4 | SonarQube checks (Vortex) not offered on the free organization | M | M | Check `tirion vortex status` on day 1. Lumen's own Sonar gate 5 still makes the two tools work together. | Rita |
| R5 | Omega API in the installed version differs from the docs | M | M | Pin the version. Tickets say: follow the installed API. Keep Omega calls behind small adapters in `src/workflow/`. | Build |
| R6 | SIGKILL mid-tool gives an indeterminate step on resume | H | M | Designed for: reconcile step, idempotent tools, fresh run id (ARCHITECTURE.md section 5). | Build |
| R7 | Target has too few safe, fixable issues | M | M | Check issue counts by rule at M0; backups Express and axios. | Build |
| R8 | SonarQube Cloud PR analysis too slow for many tasks a night | M | M | Run builds for the next task while waiting (later); cap polling; `SONAR_TIMEOUT` keeps the PR as draft. | Build |
| R9 | Model cost over budget | M | M | `maxCostUsd` stop rule; small model for Omega agents; Tirion timeout per task. | Rita |
| R10 | Tirion asks for permission and the run waits | M | H | `--prompt-permission-mode fail-on-ask`; the task fails fast and is logged. | Build |
| R11 | Secrets leak into logs or commits | L | H | Env-only secrets, redaction in the event log, sandbox env allow-list, GitHub push protection. | Build |
| R12 | Accidental push or PR to upstream `simonw/sqlite-utils` | L | H | Fine-grained token scoped to the fork; git tool refuses any other remote. | Build |
| R13 | Log looks faked | L | H | Hash chain, heartbeats, outside timestamps (commits, PRs, analyses). | Build |
| R14 | Not enough build time for all tickets | M | M | Cut order in PLAN.md. Never cut contract, gates, durability, log. | Rita |
