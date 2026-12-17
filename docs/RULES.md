# Nightshift rules: what Lumen must do to qualify

Read on 2026-12-17 from:

- Overview: https://www.wemakedevs.org/hackathons/nightshift
- Rules: https://www.wemakedevs.org/hackathons/nightshift/rules
- Resources: https://www.wemakedevs.org/hackathons/nightshift/resources

Quotes are short excerpts. Re-read the pages before submitting; organisers can change them.

## Dates

| Event | IST (official) | Lagos (WAT, UTC+1) | UTC |
| --- | --- | --- | --- |
| Hacking starts | Thu 17 Dec 2026, 12:01 AM | Wed 16 Dec, 7:31 PM | 16 Dec 18:31 |
| Submissions close | Wed 23 Dec 2026, 11:59 PM | Wed 23 Dec, 7:29 PM | 23 Dec 18:29 |

The Lumen repository was created on 17 Dec 2026 at 11:35 UTC, after the start.

## Disqualification risks (read these first)

| # | Rule | Source | How Lumen stays clear |
| --- | --- | --- | --- |
| D1 | "your code, agents and SonarQube project must be created during the hackathon" | Rules, Timing | Repo created 17 Dec. Both SonarQube Cloud projects (Lumen and the target fork) are created after the start. The fork is made after the start too. |
| D2 | "Your project must be built with Tirion and your agents must run on Omega." | Rules 3 | Lumen's code is written through Tirion (see [BUILD_TICKETS.md](BUILD_TICKETS.md)). Other AI tools are allowed but Tirion "must be the main one", and others must be listed in the README (Overview, Required tools). Agents are Omega agents and workflows. |
| D3 | Projects that use only one sponsor tool "can't win" | Overview, Required tools | Both are core to the design, not bolted on. |
| D4 | "Your repo must be public, with an open-source license, a README and no secrets committed." | Rules 4 | Public repo, Apache-2.0 LICENSE, README. `.gitignore` covers `.env` and `.lumen/`. Secret scanning on in GitHub settings. |
| D5 | "Your main branch must pass the event's SonarQube quality gate, and you can't change or weaken that gate." | Rules 5 | CI-based analysis with coverage from day one. Never edit the gate. Open question: which gate is "the event's" gate (see MEMORY.md). |
| D6 | "Your agents must run unattended for at least 6 hours during the hackathon, with a log to show it." | Rules 6 | Hash-chained log with heartbeats. Plan two full nights; one is a spare. |
| D7 | FAQ: answering a prompt from the agents "counts as touching them" | Overview, FAQ | Tirion runs with `--prompt-permission-mode fail-on-ask`; nothing in Lumen waits for input. Any human input is logged as `HUMAN_INPUT`. |
| D8 | Pull-the-plug: stop a job mid-run, restart, "resume from the last saved step without redoing finished work" | Overview, Qualification 3 | Omega checkpoints, tool journal, idempotent steps, reconcile on resume ([ARCHITECTURE.md](ARCHITECTURE.md) section 5). Judges may run this test themselves on finalists, so it must work from the README alone. |
| D9 | Demo video "3 minutes or less" showing Tirion, the agents running and the pull-the-plug test | Rules 7 | Script in [PLAN.md](PLAN.md). Aim for 2:45. |
| D10 | "Faked logs, staged demos or recycled projects mean disqualification." | Rules 9 | Log is generated, hash-chained and backed by outside timestamps (commits, PRs, SonarQube analyses). The demo shows a real run. No code from Aurly, Owambe or other earlier projects. |
| D11 | Don't use employer code, data or secrets | Rules 8 | Target is a public open-source fork. No Rialo code. |
| D12 | Feedback form on Tirion and Omega must be submitted with the entry | Rules 7, Submission 5 | On the submission checklist. |

## Submission checklist

From the Overview, Submission requirements:

1. Public GitHub repo started during the hackathon, README explaining what the agents do and
   how to run them.
2. SonarQube Cloud project link.
3. A run log showing at least 6 hours of unattended work during the hackathon.
4. Demo video: Tirion building with SonarQube checks, the agents working, the pull-the-plug test.
5. Short feedback form on Tirion and Omega.
6. Optional social prize: X and LinkedIn posts before the deadline, tagging Sonar, Future AGI and
   WeMakeDevs, saying it is for the Night Shift hackathon.

Also: every team member registers on WeMakeDevs (Overview, Eligibility). Star the Omega repo
for the Apple HomeView draw (Overview, Prizes).

## Judging (finalists, out of 100)

| Points | Criterion | Judged by | Where Lumen earns it |
| --- | --- | --- | --- |
| 25 | Use of Tirion and SonarQube | Sonar | Tirion headless with SonarQube checks on the target; Lumen itself built with Tirion; event gate green on main |
| 25 | Use of Omega: agent roles, saved progress, long unattended run, readable log | Future AGI | Planner, Builder, Gatekeeper, Reviewer, Teacher, Reporter; checkpoints and journal; 6 h+ run; hash-chained log |
| 20 | How well the two tools work together | Sonar and Future AGI | SonarQube issues drive the plan, frozen contract names Sonar conditions, Tirion fixes with Sonar checks, Omega's checker confirms with independent PR analysis |
| 20 | Whether a real team would leave it running | WeMakeDevs | Fork-only writes, no auto-merge, budget limits, refusals explained, morning report |
| 10 | Demo video | WeMakeDevs | Tight 3-minute script |

Bonus: "Best Morning Report" (AirPods 5 per team member), judged by WeMakeDevs. Lumen's
morning report is a first-class output, not an afterthought.

## Things the rules do not say

- Which SonarQube quality gate is "the event's" gate. Not named on the Rules page.
- A required log format. The Rules page only shows an example at `runs/night-shift.log`.
- Which models are allowed. FAQ says you pay for your own model use or use a local model
  through Ollama or LM Studio.
- What exactly counts as "built with Tirion". Lumen's plan is to do all code writing through
  Tirion sessions and keep their session ids in `docs/tirion-sessions.md` as evidence.

Ask these in the WeMakeDevs Discord before relying on a guess.
