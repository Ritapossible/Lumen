# Lumen

A night crew of AI agents that pays down technical debt while you sleep.

Lumen takes SonarQube Cloud issues from a real repository, writes the pass criteria for each fix
before any code is touched, has [Tirion](https://www.tirioncode.com/docs/) make the fix in an
isolated worktree with SonarQube checks, verifies it with tests and an independent SonarQube
Cloud pull-request analysis, and opens a pull request only when everything passes. What it
refuses, it explains, and the refusals teach the planner for the rest of the night. In the
morning you get a report.

The crew runs on [Omega](https://github.com/future-agi/omega), with saved checkpoints so it
survives being killed mid-run.

Built for the [WeMakeDevs Night Shift hackathon](https://www.wemakedevs.org/hackathons/nightshift)
(17–23 Dec 2026).

> Status: design stage. The code is being built during the event. See the plan below.

## The crew

| Role | Job |
| --- | --- |
| Scout | Picks fixable issues from SonarQube Cloud |
| Planner | Writes and freezes the pass criteria (the contract) |
| Builder | Tirion, headless, in a fresh worktree, with SonarQube checks |
| Gatekeeper | Tests, type checks, diff limits, contract hash |
| Sonar judge | Reads the SonarQube Cloud analysis of the pull request |
| Reviewer | Refuses fixes that pass the gates but miss the intent |
| Teacher | Turns refusals into lessons for the Planner |
| Reporter | Writes the morning report from the night's facts |

## Docs

- [Architecture](docs/ARCHITECTURE.md)
- [Delivery plan](docs/PLAN.md) and [build tickets for Tirion](docs/BUILD_TICKETS.md)
- [Rules compliance](docs/RULES.md)
- [Setup](docs/SETUP.md), [runbook](docs/RUNBOOK.md), [risks](docs/RISKS.md)
- [Architecture decision records](docs/adr/README.md)
- [Project memory](MEMORY.md) and [agent instructions](AGENTS.md)

## AI tools used to build Lumen

- Tirion (main tool, all code).
- Claude: research and the planning documents in `docs/`.

## License

Apache-2.0. See [LICENSE](LICENSE).
