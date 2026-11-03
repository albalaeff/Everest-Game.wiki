# Technical architecture

The game is a static TypeScript website that runs in the browser on a PC and on a phone, published free on GitHub Pages or itch.io. Co-op adds a small room server on Cloudflare. The simulation is kept apart from the graphics, so it can be tested automatically, run on the server, and played thousands of times to check the balance.

## Modules

| Module | What it does | Technology | State on 3 Nov 2026 |
| --- | --- | --- | --- |
| Simulation core | Body, oxygen, weather, time, hazards; a fixed time step, the same result for the same seed | TypeScript, no dependencies | Built ([#17](https://github.com/albalaeff/Everest-Game/issues/17)), with the mountain's clock at 1:12 ([#116](https://github.com/albalaeff/Everest-Game/issues/116)); its systems come one by one, the body next ([#22](https://github.com/albalaeff/Everest-Game/issues/22)) |
| Slope physics | Movement over terrain, falls, ropes, ladders, the altimeter | Our own simple physics; the rope with Verlet integration | Built ([#20](https://github.com/albalaeff/Everest-Game/issues/20), [#21](https://github.com/albalaeff/Everest-Game/issues/21)); each section drawn at 1:12, with its real altitude ([#116](https://github.com/albalaeff/Everest-Game/issues/116)) |
| Input | Keys, mouse, touch and gamepad turned into the same game actions | Pointer Events, our own layer | Built ([#18](https://github.com/albalaeff/Everest-Game/issues/18)) |
| Rendering | Layers, gradients, particles, animation, hypoxia effects | PixiJS (WebGL) | Built: the slope in layers, the camera on the climber ([#19](https://github.com/albalaeff/Everest-Game/issues/19)); the final style next ([#86](https://github.com/albalaeff/Everest-Game/issues/86)) |
| Interface | Menus, camp, training cards, debrief; fits PC and phone screens | HTML and CSS over the canvas | The disclaimer and the beta mark built ([#30](https://github.com/albalaeff/Everest-Game/issues/30)); the on-screen gauges next ([#25](https://github.com/albalaeff/Everest-Game/issues/25)) |
| Content and knowledge base | Route, scenarios, events, facts with sources, RU/EN texts | JSON files | Built: the format ([#9](https://github.com/albalaeff/Everest-Game/issues/9)), altitude medicine ([#10](https://github.com/albalaeff/Everest-Game/issues/10)), the medical library ([#130](https://github.com/albalaeff/Everest-Game/issues/130)) and the questions for an expert ([#15](https://github.com/albalaeff/Everest-Game/issues/15)); the other areas' records being added ([#11](https://github.com/albalaeff/Everest-Game/issues/11)–[#14](https://github.com/albalaeff/Everest-Game/issues/14)) |
| Network and rooms | Room by code, the shared simulation on the server, chat, radio, rejoining | Cloudflare Workers and Durable Objects, WebSocket | Next ([#28](https://github.com/albalaeff/Everest-Game/issues/28)); the Cloudflare account is ready |
| Agent AI | Sherpas, clients, other expeditions, queues on the fixed ropes | TypeScript, simple finite-state machines | Planned ([#40](https://github.com/albalaeff/Everest-Game/issues/40), [#41](https://github.com/albalaeff/Everest-Game/issues/41)) |
| Installing and offline | Home-screen install on a phone, single-player without a network, updates | PWA: web app manifest and service worker | Planned ([#61](https://github.com/albalaeff/Everest-Game/issues/61)) |
| Sound | Wind, breathing, footsteps, regulator | Web Audio API | Planned ([#88](https://github.com/albalaeff/Everest-Game/issues/88)) |
| Saves | Progress, settings, expedition history; export to a file | IndexedDB | Planned ([#60](https://github.com/albalaeff/Everest-Game/issues/60)) |
| Tests | Models, balance, end-to-end stories, on PC and phone screens | Vitest, Playwright | Running in CI: on a PC, an Android phone and an iPhone |

**Targets:**
- 60 frames a second on an average laptop and 30 on a mid-range phone.
- A download under 20 MB.
- Chrome, Firefox, Edge and Safari on a PC; Chrome on Android and Safari on iPhone.

## The repository

| Path | What's there |
| --- | --- |
| `src/`: `simulation/`, `physics/`, `input/`, `rendering/`, `interface/`, `page/` | The game's code so far, each with its rules in `docs/conventions/` |
| `content/` | The knowledge base (`facts/`) and the medical library (`library.json`), a stand-in route section (`route/`), and the game's texts in Russian and English || `e2e/` | Playwright stories, run on a PC, an Android phone and an iPhone |
| `spec.md`, `todo.md` | The plan and the checklist |
| `docs/` | Conventions, the workflow, developer setup, production |
| `scripts/`, `.claude/`, `CLAUDE.md` | The workflow: GitHub from the command line, Claude's agents, the wiki agent (`scripts/wiki.py`) |

## Running it

You need Node 24 with npm, plus Python 3.14 and [uv](https://docs.astral.sh/uv/) for the workflow's scripts. Setting up a machine from scratch: [docs/developer-setup.md](https://github.com/albalaeff/Everest-Game/blob/develop/docs/developer-setup.md).

```
npm ci                                   # the game's dependencies
npx playwright install chromium webkit   # the test browsers, once per machine
npm run dev                              # http://localhost:5173, reloading as you edit
npm run dev -- --host                    # on your network too, to open it on a phone
npm test                                 # Vitest
npm run e2e                              # Playwright: PC, Android phone, iPhone
```

## Where it runs

- **The preview:** every merge into `develop` is published to [albalaeff.github.io/Everest-Game](https://albalaeff.github.io/Everest-Game/), to open on a PC or a phone.
- **A release** is a PR from a `release/…` branch into `master`. CI publishes it on trial; merging the PR keeps it, closing it rolls back. Nothing is published by hand.
- **The room server** will run on the Cloudflare account "Everest Cloudflare (albalaeff)", on the free plan, at `<worker>.alexalbalaeff.workers.dev`. Its token and account ID are in the repository's Actions secrets.

More: [README](https://github.com/albalaeff/Everest-Game/blob/develop/README.md), [docs/production.md](https://github.com/albalaeff/Everest-Game/blob/develop/docs/production.md), [spec.md → Technical architecture](https://github.com/albalaeff/Everest-Game/blob/develop/spec.md#technical-architecture).
