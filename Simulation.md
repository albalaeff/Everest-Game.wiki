# Simulation

The heart of the game is a model of the body at altitude, linked to oxygen, weather, time and crowds. The player sees no exact numbers for their own condition. As in real life, they judge by symptoms, the pulse oximeter and what the guide says. The models are plausible simplifications, not a medical simulator. Their job is that decisions that are right in reality are right in the game, and dangerous ones are dangerous.

## Systems

| System | What it models | Key data |
| --- | --- | --- |
| Hypoxia | Blood oxygen (SpO2), pace, clarity of thinking | At the summit about a third of sea-level oxygen is available ([Arnette](https://www.alanarnette.com/blog/?p=16718)) |
| Acclimatization | Acclimatization by sleeping altitude; "climb high, sleep low" rotations | Above 3,000 m on the trek, no more than 500 m more sleeping altitude a day, and a rest day every 3–4 days ([WMS](https://wms.org/magazine/1463/2024-Altitude-Summary/default.aspx)) or an extra night for every 1,000 m ([CDC](https://www.cdc.gov/yellow-book/hcp/environmental-hazards-risks/high-altitude-travel-and-altitude-illness.html)); most teams do at least three rotations before the summit push ([Arnette](https://www.alanarnette.com/blog/?p=14555)) |
| Altitude illness | Acute mountain sickness (AMS), cerebral edema (HACE), pulmonary edema (HAPE), by the 2018 Lake Louise score | AMS is a headache and 3 or more points over four symptoms scored 0–3 (Lake Louise 2018). HACE needs immediate descent: without it, coma can come within 12–24 hours of the onset of ataxia (CDC). The main treatment is descent and oxygen. All from the [Medical library](Medical-Library) |
| Oxygen | Bottles, flow, regulator, mask, swapping a bottle on the move, failures, theft from caches | Usually 2–4 L/min; modern regulators give up to 8 L/min on short sections ([Explorersweb](https://explorersweb.com/2021/04/07/everest-technology-safety-or-something-else/)) |
| Energy | Fatigue, sleep, food, water, pace | Profound fatigue and a late summit are early signs associated with death on the descent ([BMJ 2008](https://pmc.ncbi.nlm.nih.gov/articles/PMC2602730)) |
| Cold | Body temperature, frostbite of fingers and face (from the [Medical library](Medical-Library)), wind chill, clothing | With wind above 48 km/h the felt temperature drops to roughly −45…−50 °C ([Arnette](https://www.alanarnette.com/2026/05/18/everest-2026-weather-alert-and-more-summits/)) |
| Weather | Jet stream, snowfall, May windows, forecasts with errors | Summit wind up to 48 km/h counts as safe; a summit push needs 4–7 such days in a row ([Arnette](https://www.alanarnette.com/2018/05/02/everest-2018-inside-the-mind-during-the-last-rotation/)) |
| Time | The mountain's clock, daylight, turnaround time | The mountain's time runs 12 times faster than play, an hour in five minutes ([the game's scale](Gameplay-and-Controls#the-games-scale)). Survivors reached the summit on average at 9:00–9:59, those who died at 13:00–13:59 (BMJ 2008) |
| Crowds | Other expeditions as AI agents, queues on the fixed ropes | 20 May 2026: 274 summits in one day; some climbers took about 12 hours from the South Col to the summit ([Arnette](https://www.alanarnette.com/blog/2026/06/02/everest-2026-season-summary-records-crowds-trash-winds/)) |
| Objective hazards | Seracs, avalanches, crevasses, cornices, more likely at some times of day and in some weather | They can't be "beaten", only avoided by spending less time under them |
| Gear | Crampons, ice axe, jumar, cowstails, boots, mittens, headlamp, batteries | Weight and failures: a broken crampon or a lost mitten matters as much as oxygen |
| Team | Sherpas and clients, with experience, fatigue, health, character | Sherpas tire and fall ill too; a client may refuse to descend |

The model's coefficients live in the [knowledge base](Realism-and-Sources), not in the code, so an expert can adjust them without a programmer.

## How the engine runs

- **Real time.** The core takes 20 steps a second, and the page and the room server keep calling it whether or not anyone acts. A slow phone and a fast PC take the same steps a second, even below ten frames a second, and a tab back from the background goes on where it paused.
- **In a room, the room is the clock.** The room server takes the steps, with every player's actions since the last one, and sends each step to every browser, which takes them in order and never steps on its own ([Co-op](Co-op)).
- **The mountain's clock.** Over the seconds of play runs the mountain's own time, 12 times faster, from the scenario's start date and hour. It jumps over what camp skips, a night or a rest day. It counts the core's steps, so it never drifts, and one clock serves the whole expedition, in co-op too.
- **Everyone moves at once.** One step takes every climber's actions together, so who goes first never depends on whose message reached the server first.
- **Same seed, same expedition.** The same seed and the same actions give the same result. That lets the room server run the expedition every player sees, and lets a balance runner play thousands of expeditions to check that dangerous strategies stay dangerous.

Source: [spec.md → Simulation systems](https://github.com/albalaeff/Everest-Game/blob/develop/spec.md#simulation-systems); the engine's rules: [docs/conventions/simulation-core.md](https://github.com/albalaeff/Everest-Game/blob/develop/docs/conventions/simulation-core.md).
