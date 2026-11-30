# Intent

## What it is

Playfactory is a thin software factory for 3D browser games. A person describes a feature for a game, agents plan and build it in that game's own repository, the game's checks and a headless browser verify it, and a person plays the result before deciding. It runs as a local Kubernetes cluster of small services where pinned agent definitions turn inputs into artifacts through configurable workflows. Every handover is a blob with a creator and a trace ID. People decide at gates. The factory UI is the single operator surface.

Models come from Hugging Face and run locally, behind the LLM gateway. Hugging Face datasets feed evaluations where their licences allow it.

## Which games

Each game is a profile: its repository, how to install it, its check command, its dev server, what an agent may change, and what it must never touch. Adding a game means adding a profile, not changing the factory. The first three:

| Game | Repository | What it is | Checks |
|---|---|---|---|
| Bear Country | `mmncit/bear-country` | First-person hike at Lake Louise with a bear and bear spray. three.js on WebGPU, falling back to WebGL2, with the world from the `jungle` submodule in Git LFS | `make check`; `make sim` plays scripted encounters |
| Mohalla | `mmncit/mohalla` | Walk any real place on Earth, built in blocks from OpenStreetMap, on the Cubit voxel engine from private GitHub Packages | `make check`: unit tests, types, build and Playwright browser tests |
| Qarya | `mmncit/qarya-photoreal` | The cave episode of Qarya (Al-Kahf 18:9 to 26) as a photoreal first-person game on the `jungle` engine, which needs WebGPU | `pnpm check`: types and tests |

Any future 3D game joins the same way, provided it builds and tests without a person at the keyboard. A game that can't be checked headless gets that first.

## Who uses it

One engineer, the author, running personal and noncommercial experiments on a workstation: writing feature requests, designing workflows, editing agents and policies as versioned prompts, approving or rejecting at gates, playing what a run built, and reading what every run produced. Sessions are long, focused, and local; the browser is the control room.

## Core jobs, in order of frequency

1. Ask for a feature in a game and watch the run finish.
2. Inspect what a run produced: the plan, the diff, the check results, screenshots and clips of the game running, every artifact in order.
3. Play the candidate build, then decide at the gate.
4. Edit a workflow graph; pick agents per step.
5. Edit an agent or policy as a new version.
6. Add a game profile.
7. Check the cluster and read a pod's logs.

## Principles

1. The factory is an educational tool. It doesn't need production hardening.
2. Everything configured, such as an agent, a skill or a game profile, is immutable. A change creates a new version.
3. Old workflows can be rerun with the agents, skills and profiles they had. Without that capability the factory is not able to improve agents, skills, workflows and itself.
4. The factory and its components must always fail fast to surface any issues right away, so the underlying issue can be fixed.
5. There are no fallbacks. A run that needs WebGPU and has none fails and says so; it is not verified on another renderer instead.
6. The factory doesn't adapt to a model. If a model can't handle something, that is the model's problem.
7. The workflow is the source of truth. An agent gets its configuration when it is started and can't change it.
8. Every workflow leaves a trace that logs all activities, including the steps the agent takes, and references artifacts from storage, so the entire run can be analyzed. Without this we will not be able to do error analysis and drive meaningful evals.
9. A feature is done when the game's own checks pass and a person has played it. Passing checks alone is not enough for a game.
10. The factory works on a branch and stops at review. It never merges, deploys, or runs a game's release, payment, analytics or infrastructure commands, such as Bear Country's `make deploy` and Stripe setup.
11. Every model, dataset and generated asset keeps its licence on record, and nothing goes into a game that its licence does not allow.
12. Things are kept simple.
13. All services must be thread safe, deadlock free, and race condition free.

## Licence

Playfactory is based on Open Software Factory under the PolyForm Noncommercial License 1.0.0, so it may only be used for noncommercial purposes. Bear Country sells bear spray in its shop and has builds for visitor centres. Working on any part of a game that earns money is likely a commercial purpose, so Bear Country stays out of Playfactory until the upstream author grants permission. Mohalla and Qarya need the same check if either starts to earn money.
