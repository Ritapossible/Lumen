# Setup: accounts, keys and tools

Everything here needs Rita's own accounts or money, so it is done by hand, once. Keep all
tokens out of the repo: put them in a local `.env` (ignored by git) or your shell profile.

## 1. Registration

- [ ] Register for Night Shift on wemakedevs.org with your WeMakeDevs account.
- [ ] Star `future-agi/omega` on GitHub (Apple HomeView draw, optional).

## 2. Tirion

- [ ] Install from the official link on the Resources page (macOS/Linux script from
      `tirioncode/tirion`). Read the script before running it.
- [ ] Run setup: choose a model provider. Options from Tirion's docs: an API key, a ChatGPT,
      Claude or GitHub Copilot plan, or a local server such as Ollama. This is the model that
      writes code at night, so pick one you can pay for over two nights.
- [ ] Connect SonarQube checks: `/config vortex` in the terminal app, choose SonarQube Cloud,
      sign in, pick the organization and the Lumen project for this workspace.
- [ ] Check: `tirion vortex status` exits 0 in the Lumen folder.
- [ ] For night runs, Lumen passes Tirion `TIRION_VORTEX_TOKEN`, `TIRION_VORTEX_CLOUD`,
      `TIRION_VORTEX_ORGANIZATION`, `TIRION_VORTEX_PROJECT` (target project). Headless runs also
      need the provider profile in Tirion's user settings file
      (`$TIRION_HOME/config/user-settings.toml` or `TIRION_SETTINGS_PATH`).

Note: Tirion's docs say SonarQube checks depend on your organization offering Vortex. If
`tirion vortex status` says it is not ready, tell me before we build around it.

## 3. SonarQube Cloud

- [ ] Sign up (free for public projects) with GitHub; install the SonarQube Cloud app on your
      GitHub account.
- [ ] Import `Ritapossible/Lumen` as a project. Switch it to CI-based analysis (we upload
      coverage from GitHub Actions). Do not edit its quality gate.
- [ ] Find out which quality gate is "the event's" gate and make sure the Lumen project uses
      it. Ask in the WeMakeDevs Discord if it is not obvious.
- [ ] Fork `simonw/sqlite-utils` (after the start, which has passed), import the fork as a
      second project.
- [ ] Create one token for Lumen's API reads (`SONAR_TOKEN`) and add it as a GitHub Actions
      secret on both repos.

## 4. GitHub

- [ ] Fine-grained token for Lumen at night: only the `sqlite-utils` fork, Contents read/write
      and Pull requests read/write. Save as `GITHUB_TOKEN` in `.env`.
- [ ] Turn on secret scanning and push protection on the Lumen repo.

## 5. Omega and the agents' model

- [ ] Node.js 22.18 or later, pnpm 10.
- [ ] Omega's CLI: `npm i -g @future-agi/omega`. Only use packages from the `@future-agi`
      scope; the event page warns against anything from `@omega`.
- [ ] A model key for the Omega agents (Planner, Reviewer, Teacher, Reporter). A small, cheap
      model is enough. Set the vendor's variable (for example `ANTHROPIC_API_KEY` or
      `OPENAI_API_KEY`), or point at a local Ollama.

## 6. The night host

Lumen needs a machine that stays on, awake and online for 7 hours. Choose one:

| Option | Cost | Risk |
| --- | --- | --- |
| Your laptop, plugged in, sleep disabled | Free | Power cuts and internet drops end the run. A UPS or a full battery and mobile data backup help. |
| A small cloud VM (Linux, 2 vCPU, 4 GB) | A few dollars for the week | Needs Tirion, Node and Python installed there; Tirion sign-in on a headless box. |

Decide before Sat 19 Dec so M2 can be tested on the same machine.

## 7. Budget

Two nights at a cap of about 30 tasks each. Set `limits.maxCostUsd` in `lumen.config.json` to
what you are willing to spend per night; Lumen stops taking tasks when it reaches it.
