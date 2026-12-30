# Unity Claude Agents — showcase

A curated slice of my personal agent library for [Claude Code](https://claude.com/claude-code),
built for day-to-day Unity development. The full library is private: 48 agents, 45 skills,
47 knowledge bases and 62 reusable game mechanics. This repository contains six of the agents and
skills with the knowledge they read, plus clips of what the library can add to a game.

The agents do not chat about Unity. They work inside the Unity Editor through
[MCP for Unity](https://github.com/CoplayDev/unity-mcp): they create and edit scenes, prefabs and
ScriptableObjects, read the console, run checks and stop for approval at fixed gates.

> Agent prompts and knowledge bases are written in Russian, my working language.
> Everything a reviewer needs to understand the design is in this README.

## Mechanics the agents can add

12 of the 62 mechanics in the library. The scenes are built from simple shapes, and the mechanic's own
code runs in each one. An agent copies a mechanic into the project, connects it to the saves, UI and
economy that are already there, and checks it in Play Mode.

<table>
<tr>
<td width="33%" valign="top"><img src="assets/mechanics/orbital-weapons.webp" alt="Orbital weapons" width="100%"><br><b>Orbital weapons</b><br>Guns circle the hero and fire on their own. A new gun joins the ring.</td>
<td width="33%" valign="top"><img src="assets/mechanics/roguelite-draft.webp" alt="Upgrade draft" width="100%"><br><b>Upgrade draft</b><br>Three upgrades to choose from. The pick lasts until the end of the run.</td>
<td width="33%" valign="top"><img src="assets/mechanics/draw-path-wall.webp" alt="Draw a wall" width="100%"><br><b>Draw a wall</b><br>Swipe across the ground and a wall grows there. Draw a circle to get a trap.</td>
</tr>
<tr>
<td width="33%" valign="top"><img src="assets/mechanics/node-capture-battle.webp" alt="Tower capture" width="100%"><br><b>Tower capture</b><br>Send troops from your tower. Bring a garrison to zero and the tower is yours.</td>
<td width="33%" valign="top"><img src="assets/mechanics/merge-grid.webp" alt="Merge grid" width="100%"><br><b>Merge grid</b><br>Drag an item onto its twin and get one item of the next level.</td>
<td width="33%" valign="top"><img src="assets/mechanics/adjacent-stack-flow.webp" alt="Stack sorting" width="100%"><br><b>Stack sorting</b><br>Same-colour chips flow to neighbouring stacks. A full stack disappears.</td>
</tr>
<tr>
<td width="33%" valign="top"><img src="assets/mechanics/gear-chain.webp" alt="Gear chain" width="100%"><br><b>Gear chain</b><br>Place gears from the motor to the machine. Once it spins, goods come out.</td>
<td width="33%" valign="top"><img src="assets/mechanics/carry-stack.webp" alt="Carry stack" width="100%"><br><b>Carry stack</b><br>The hero carries a stack of goods and hands over only what each place needs.</td>
<td width="33%" valign="top"><img src="assets/mechanics/stand-to-pay-zone.webp" alt="Stand to pay" width="100%"><br><b>Stand to pay</b><br>Stand on the pad, coins pour in, and a building goes up.</td>
</tr>
<tr>
<td width="33%" valign="top"><img src="assets/mechanics/cash-pile.webp" alt="Cash pile" width="100%"><br><b>Cash pile</b><br>Customers leave money by the till. Walk up and it flies to your wallet.</td>
<td width="33%" valign="top"><img src="assets/mechanics/daily-lottery.webp" alt="Daily wheel" width="100%"><br><b>Daily wheel</b><br>One free spin, more for tickets. The multiplier grows with each spin.</td>
<td width="33%" valign="top"><img src="assets/mechanics/stat-upgrade.webp" alt="Stat upgrade" width="100%"><br><b>Stat upgrade</b><br>Pay to grow stronger. A reset gives the coins back.</td>
</tr>
</table>

The clips are here, the mechanic code stays in the private library.

## Results on real work

- Playable-ad production cycle: from **~7 working days** (rebuilt from art alone) down to
  **1–2 days** per reference copy or strip-down; routine variations ship at 1–2 builds a day.
- 40+ playable builds for 10 mobile titles went to production, five reached CTR above 50%.
- New mobile project foundation (DI, boot pipeline, save system, UI stack, platform facade)
  assembled by one agent run instead of several days of boilerplate.

## Design principles

1. **Procedure in the agent, facts in the knowledge base.** An agent file says *what to do and in
   which order*. Versions, API details, traps and checklists live in `Database/` and are read
   only through an explicit pointer. Updating a fact never means rewriting a prompt.
2. **One item, one job.** If a description needs "and also", it becomes two items.
3. **Gates, not autonomy.** Agents propose a plan, wait for approval, then act. Builds, deletions
   and anything hard to undo are the owner's call.
4. **Verify, don't claim.** "Done" means compiled, console clean, Play Mode checked, screenshot of
   the Game view — not "the code looks right".
5. **Code graph before grep.** Agents navigate code through a symbol graph
   ([CodeGraph](Database/codegraph/CODEGRAPH.md)) instead of chains of text search.
6. **Generated code answers to the same review as hand-written code.** If I cannot defend it,
   it does not ship.

## What is inside this repository

| Item | Type | What it does |
| --- | --- | --- |
| [`unity-foundation`](agents/Unity%20Foundation/unity-foundation.md) | agent | Builds the architectural foundation of a new mobile Unity project: Zenject installers, boot scene with an async loading pipeline, enum-based scene loader, UI pages with stack and layers, sectioned saves, platform SDK facade, R3 / MessagePipe / UniTask / DOTween. Ships with C# templates in [`Database/unity-foundation/TEMPLATES`](Database/unity-foundation/TEMPLATES) |
| [`unity-architecture-recon`](skills/unity-architecture-recon/SKILL.md) | skill | Detects the architecture of an unfamiliar project (DI container, saves, UI, tick and input, event bus, ECS or OOP), matches it to a profile from [`Database/unity-architectures`](Database/unity-architectures) and records the result in the project's `CLAUDE.md`, so every later agent knows where code belongs |
| [`architecture-review`](agents/Architecture%20Review/architecture-review.md) | agent | Critique-only architecture review in the spirit of Udi Dahan and Particular Software: real business modules, data ownership, coupling, UI-centric vs Composite UI, rules / orchestration / infrastructure / presentation inside a module. Backed by 19 principles and 27 Unity-specific smells |
| [`leoecs-review`](agents/Unity%20ECS/leoecs-review.md) | agent | Review of LeoEcs Lite + Zenject code for silent bugs: a forgotten `ref`, `Get` outside a filter, `GetRawEntities().Length`, stale entities, broken stage pipeline, leaking entities |
| [`gd-economy`](agents/Game%20Design%20Economy/gd-economy.md) | agent | Game economy and balance: currencies, sources and sinks, cost and reward curves, progression gates, offline income, difficulty by attempt rate. Models in CSV and simulates per player persona instead of eyeballing ([`simulate.py`](Database/gamedesign/TEMPLATES/simulate.py)) |
| [`gauntlet-loop`](skills/gauntlet-loop/SKILL.md) | skill | Iterative polish toward a reference by blind A/B: frozen rubric, one gap per round, verdict written to disk before the key is revealed, all state in `.gauntlet/` so it survives context resets and can run overnight |

Knowledge bases included: `unity-foundation` (architecture, boot, saves, UI, platform SDK, code
style), `unity-architectures`, `architecture-review`, `leoecs-lite`, `unity-dots`, `gamedesign`,
`gamecraft` (game feel: feedback, motion, graphics, UX, polish), `codegraph`, `unity-plugins`,
`unity-cli`. Two always-on rules: `codegraph` and `project-claude-md`.

## The whole toolbox

What the full library covers. Only the six items from the table above are published here.

| I want to | Tools | What they do |
| --- | --- | --- |
| **Start a project** | `unity-foundation`, `unity-architecture-recon`, `unity-plugin-install` | sets up DI, boot, saves and UI, or works out how an existing project is built |
| **Add a mechanic** | `unity-mechanic-integrator`, `leoecs-mechanic-integrator`, `unity-mechanic-auditor`, `unity-gameplay-library`, `unity-mechanic-library` | takes a ready mechanic from the library and fits it to the project, or saves a good one for next time |
| **Try an idea fast** | `threejs-prototyper`, `proto-scaffold`, `proto-smoke`, `game-week` | builds a playable browser prototype with tuning sliders |
| **Design the game** | `gd-concept`, `gd-economy`, `gd-market`, `gd-teardown`, `gd-review`, `game-producer` | writes the concept, calculates the balance, studies competitors, helps decide whether to continue |
| **Make art and effects** | `comfyui-artist`, `blender-artist`, `vfx-shader-artist`, `look-upgrader`, `art-director`, `spine-character-rigger`, `meshy-3d-handoff`, `gemini-art-handoff` | makes sprites, 3D models, shaders and Spine rigs, then checks that they look like one game |
| **Add sound and video** | `game-audio`, `game-video-producer`, `game-video-capture`, `game-video-edit` | makes sounds and music, records gameplay and cuts trailers |
| **Add multiplayer** | `multiplayer-integrator`, `cheetah-setup`, `photon-setup`, `colyseus-setup`, `multiplayer-smoke` | picks the networking stack, adds rooms by link and tests with several real clients |
| **Check quality** | `architecture-review`, `leoecs-review`, `dots-review`, `unity-test-writer`, `game-qa`, `unity-perf-doctor`, `slop-audit`, `gauntlet-loop` | reviews code, writes tests, walks through every screen and finds what drops the frame rate |
| **Make playable ads** | `playworks-playable-foundation`, `playworks-playable-mechanics`, `playable-replica`, `playable-reference-capture` | builds a playable from scratch or from a reference |
| **Port to a platform** | `poki-port`, `crazygames-port`, `yandex-port`, `vk-port`, `gamepush-port`, `rustore-port`, `galaxy-port` | swaps the SDK, ads, saves and purchases for the ones the platform needs |
| **Release** | `crazygames-release`, `itch-publish`, `store-publisher`, `store-preflight`, `unity-ci-pipeline`, `ci-release`, `webgl-build-variants` | sets up builds, checks store requirements and fills in the game page |
| **Run a live game** | `analytics-integrator`, `game-metrics-review`, `ab-test-plan`, `liveops-planner` | adds events, reads the metrics and plans tests and in-game events |

## How the pieces connect

```
gd-concept ─▶ gd-economy ─▶ unity-foundation ─▶ unity-mechanic-integrator
                                   │
unity-architecture-recon ─▶ architecture-review ─▶ integrators / owner
                                   │
                      leoecs-mechanic-integrator ─▶ leoecs-review
```

Items not in this repository (platform porting agents, playable-ad pipeline, art generation in
ComfyUI and Blender, the code of the mechanics library) are referenced by name in "neighbours"
sections; their files stay private. Some pointers inside the included files therefore lead to
paths that are not here.

## Using it

The layout mirrors `~/.claude/`. Copy the folders you want into your own `~/.claude/`:

```
agents/<Folder>/<agent>.md      subagents, auto-discovered
skills/<skill>/SKILL.md         skills, auto-discovered
rules/<rule>/<rule>.md          rules, loaded every session
Database/<topic>/<DOC>.md       knowledge bases, read only via pointers
```

Tools the agents expect: Claude Code, MCP for Unity, CodeGraph, Unity 6 / 2022.3+.

## License

[CC BY-NC 4.0](LICENSE): read it, learn from it, adapt it for yourself with attribution.
Commercial use requires my permission.

## Author

Ivan Koniashov — Unity Developer, Yerevan (UTC+4).
GitHub [@Velsimir](https://github.com/Velsimir) · Telegram @KoniashovIvan
