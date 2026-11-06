# Technical architecture

The game is a static TypeScript website that runs in the browser on a PC and on a phone, published free on GitHub Pages or itch.io. Co-op adds a small room server on Cloudflare. The simulation is kept apart from the graphics, so it can be tested automatically, run on the server, and played thousands of times to check the balance.

## Modules

| Module | What it does | Technology | State on 6 Nov 2026 |
| --- | --- | --- | --- |
| Simulation core | Body, oxygen, weather, time, hazards; a fixed time step, the same result for the same seed | TypeScript, no dependencies | Built ([#17](https://github.com/albalaeff/Everest-Game/issues/17)), with the mountain's clock at 1:12 ([#116](https://github.com/albalaeff/Everest-Game/issues/116)), the body ([#22](https://github.com/albalaeff/Everest-Game/issues/22)), bottled oxygen ([#23](https://github.com/albalaeff/Everest-Game/issues/23)) and objective hazards ([#24](https://github.com/albalaeff/Everest-Game/issues/24)), run in that order before the physics in each step; the weather ([#39](https://github.com/albalaeff/Everest-Game/issues/39)) and the rest later ([Simulation](Simulation#built-so-far)) |
| Slope physics | Movement over terrain, falls, ropes, ladders, the altimeter | Our own simple physics; the rope with Verlet integration | Built ([#20](https://github.com/albalaeff/Everest-Game/issues/20), [#21](https://github.com/albalaeff/Everest-Game/issues/21)); each section drawn at 1:12, with its real altitude ([#116](https://github.com/albalaeff/Everest-Game/issues/116)); walking at the stride the body sets, and the ice axe's self-arrest ([#22](https://github.com/albalaeff/Everest-Game/issues/22), [#24](https://github.com/albalaeff/Everest-Game/issues/24)); its numbers from the knowledge base, and the first real ground, the Khumbu Icefall ([#26](https://github.com/albalaeff/Everest-Game/issues/26)); climbing a rope out of a crevasse later |
| Input | Keys, mouse, touch and gamepad turned into the same game actions | Pointer Events, our own layer | Built ([#18](https://github.com/albalaeff/Everest-Game/issues/18)), with the zoom's keys, wheel and buttons, which only the page hears ([#142](https://github.com/albalaeff/Everest-Game/issues/142)) |
| Rendering | Layers, gradients, particles, animation, hypoxia effects | PixiJS (WebGL) | Built: the slope in layers, the camera on the climber ([#19](https://github.com/albalaeff/Everest-Game/issues/19)), the zoom from 10 to 100 m ([#142](https://github.com/albalaeff/Everest-Game/issues/142)), the hazards' signs ([#24](https://github.com/albalaeff/Everest-Game/issues/24)) and the camps' tents ([#26](https://github.com/albalaeff/Everest-Game/issues/26)); the Khumbu's peaks in layers, lit by the mountain's clock from one palette and weathered by the hazards' weather, and a drawn climber whose pose and breath follow the physics and the body ([#149](https://github.com/albalaeff/Everest-Game/issues/149)), held to the design guidelines ([#132](https://github.com/albalaeff/Everest-Game/issues/132)); the sky's darkening with altitude, the lights of other groups ([#40](https://github.com/albalaeff/Everest-Game/issues/40)) and hypoxia's effects later |
| Interface | Menus, camp, training cards, debrief; fits PC and phone screens | HTML and CSS over the canvas | Built: the disclaimer and the beta mark ([#30](https://github.com/albalaeff/Everest-Game/issues/30)), the start (alone, a new room or a code) and the room's notices ([#28](https://github.com/albalaeff/Everest-Game/issues/28)), the clock, the altitude, the bottle's gauge and the self-check ([#25](https://github.com/albalaeff/Everest-Game/issues/25)), and the arrival at Camp 1 ([#26](https://github.com/albalaeff/Everest-Game/issues/26)), in glass panels over the slope ([#149](https://github.com/albalaeff/Everest-Game/issues/149)) |
| Content and knowledge base | Route, scenarios, events, facts with sources, RU/EN texts | JSON files | Built: the format ([#9](https://github.com/albalaeff/Everest-Game/issues/9)), altitude medicine ([#10](https://github.com/albalaeff/Everest-Game/issues/10)), the medical library ([#130](https://github.com/albalaeff/Everest-Game/issues/130)), the route ([#11](https://github.com/albalaeff/Everest-Game/issues/11)), oxygen, weather, cold, time and crowds ([#12](https://github.com/albalaeff/Everest-Game/issues/12)), tours, prices and rules ([#13](https://github.com/albalaeff/Everest-Game/issues/13)), the accident chronicle ([#14](https://github.com/albalaeff/Everest-Game/issues/14)), the questions for an expert ([#15](https://github.com/albalaeff/Everest-Game/issues/15)), the body's and the hazards' coefficients ([#22](https://github.com/albalaeff/Everest-Game/issues/22), [#24](https://github.com/albalaeff/Everest-Game/issues/24)), and the Icefall's section with the slope's numbers ([#26](https://github.com/albalaeff/Everest-Game/issues/26)); the page and the room server read the same records |
| Network and rooms | Room by code, the shared simulation on the server, chat, radio, rejoining | Cloudflare Workers and Durable Objects, WebSocket | Built ([#28](https://github.com/albalaeff/Everest-Game/issues/28)): a room by code or link, a Durable Object for each, stepping the expedition for every browser; the version checked at the door; a reload or a lost connection gets its climber back; a PC and a phone climb in one room together ([#29](https://github.com/albalaeff/Everest-Game/issues/29)). The climber taken to camp after a disconnection comes with the pair online for the summit push ([#45](https://github.com/albalaeff/Everest-Game/issues/45)); four players and chat ([#78](https://github.com/albalaeff/Everest-Game/issues/78)) and the radio ([#79](https://github.com/albalaeff/Everest-Game/issues/79)) later |
| Agent AI | Sherpas, clients, other expeditions, queues on the fixed ropes | TypeScript, simple finite-state machines | Planned ([#40](https://github.com/albalaeff/Everest-Game/issues/40), [#41](https://github.com/albalaeff/Everest-Game/issues/41)) |
| Installing and offline | Home-screen install on a phone, single-player without a network, updates | PWA: web app manifest and service worker | Planned ([#61](https://github.com/albalaeff/Everest-Game/issues/61)) |
| Sound | Wind, breathing, footsteps, regulator | Web Audio API | Planned ([#88](https://github.com/albalaeff/Everest-Game/issues/88)) |
| Saves | Progress, settings, expedition history; export to a file | IndexedDB; the room server for rooms | The climb alone on the device, and each room on the server, kept as they go ([#28](https://github.com/albalaeff/Everest-Game/issues/28)); saves in camps, the history, the settings and export later ([#60](https://github.com/albalaeff/Everest-Game/issues/60)) |
| Tests | Models, balance, end-to-end stories, on PC and phone screens | Vitest, Playwright | Running in CI: on a PC, an Android phone and an iPhone, with a local room server for the stories of rooms, and a PC and a phone climbing the Icefall's first ladder in one room ([#29](https://github.com/albalaeff/Everest-Game/issues/29)); a headless crossing of the Icefall holds the slope's numbers to the sources' hours ([#26](https://github.com/albalaeff/Everest-Game/issues/26)). CI's Chromium has no GPU and draws each frame in software, so the stories draw on graphics Low, but for the picture's own, and the rooms' on a 640×360 screen ([#154](https://github.com/albalaeff/Everest-Game/issues/154)) |

**Targets:**
- 60 frames a second on an average laptop and 30 on a mid-range phone.
- A download under 20 MB.
- Chrome, Firefox, Edge and Safari on a PC; Chrome on Android and Safari on iPhone.

## The repository

| Path | What's there |
| --- | --- |
| `src/`: `simulation/`, `physics/`, `input/`, `rendering/`, `interface/`, `page/`, `content/`, `saves/`, `room/` | The game's code so far, each with its rules in `docs/conventions/`; `room/` is the room server, deployed by `wrangler.jsonc` |
| `content/` | The knowledge base (`facts/`, the accident chronicle's deaths among them, refreshed from the Himalayan Database by `scripts/himalayan_deaths.py`) and the medical library (`library.json`), the route's sections (`route/`: the Khumbu Icefall, `icefall.json`), and the game's texts in Russian and English |
| `e2e/` | Playwright stories, run on a PC, an Android phone and an iPhone |
| `spec.md`, `todo.md` | The plan and the checklist |
| `docs/` | Conventions, the design guidelines (`guidelines.md` and `guidelines/`), the workflow, developer setup, production |
| `scripts/`, `.claude/`, `CLAUDE.md` | The workflow: GitHub from the command line, Claude's agents, the wiki agent (`scripts/wiki.py`) |

## Running it

You need Node 24 with npm, plus Python 3.14 and [uv](https://docs.astral.sh/uv/) for the workflow's scripts. Setting up a machine from scratch: [docs/developer-setup.md](https://github.com/albalaeff/Everest-Game/blob/develop/docs/developer-setup.md).

```
npm ci                                   # the game's dependencies
npx playwright install chromium webkit   # the test browsers, once per machine
npm run dev                              # http://localhost:5173, reloading as you edit
npm run dev -- --host                    # on your network too, to open it on a phone
npm run room                             # the room server, at http://localhost:8787, for [Together]
npm run room -- --ip 0.0.0.0             # on your network too, for a phone's
npm test                                 # Vitest
npm run e2e                              # Playwright: PC, Android phone, iPhone
```

A page served on the machine finds the room server on its own host; `npm run room` keeps its rooms in `.wrangler/state/`, and `npm run e2e` starts it by itself.

## Where it runs

- **The preview:** every merge into `develop` is published to [albalaeff.github.io/Everest-Game](https://albalaeff.github.io/Everest-Game/), to open on a PC or a phone.
- **A release** is a PR from a `release/…` branch into `master`. CI publishes it on trial; merging the PR keeps it, closing it rolls back. Nothing is published by hand.
- **The room server** is the Worker `everest-room`, at `everest-room.alexalbalaeff.workers.dev`, on the Cloudflare account "Everest Cloudflare (albalaeff)", on the free plan. Each room is a Durable Object stored in SQLite, the only kind the free plan runs. The preview's job deploys it before the page, with the commit as the game's version, so a page of the old build is asked to reload. Its token and account ID are in the repository's Actions secrets.
  - **No room is deleted:** a paused room waits with its climbers where they were.
  - **The free plan's daily limits** are 100,000 requests and 13,000 GB·s of Durable Objects, about 28 hours of rooms in play a day; albalaeff watches them on the Cloudflare dashboard.

More: [README](https://github.com/albalaeff/Everest-Game/blob/develop/README.md), [docs/production.md](https://github.com/albalaeff/Everest-Game/blob/develop/docs/production.md), [spec.md → Technical architecture](https://github.com/albalaeff/Everest-Game/blob/develop/spec.md#technical-architecture).
