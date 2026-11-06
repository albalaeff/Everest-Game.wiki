# Simulation

The heart of the game is a model of the body at altitude, linked to oxygen, weather, time and crowds. The player sees no exact numbers for their own condition. As in real life, they judge by symptoms, the pulse oximeter and what the guide says. The models are plausible simplifications, not a medical simulator. Their job is that decisions that are right in reality are right in the game, and dangerous ones are dangerous.

## Systems

| System | What it models | Key data |
| --- | --- | --- |
| Hypoxia | Blood oxygen (SpO2), pace, clarity of thinking | At the summit about a third of sea-level oxygen is available ([Arnette](https://www.alanarnette.com/blog/?p=16718)) |
| Acclimatization | Acclimatization by sleeping altitude; "climb high, sleep low" rotations | Above 3,000 m on the trek, no more than 500 m more sleeping altitude a day, and a rest day every 3–4 days ([WMS](https://wms.org/magazine/1463/2024-Altitude-Summary/default.aspx)) or an extra night for every 1,000 m ([CDC](https://www.cdc.gov/yellow-book/hcp/environmental-hazards-risks/high-altitude-travel-and-altitude-illness.html)); most teams do at least three rotations before the summit push ([Arnette](https://www.alanarnette.com/blog/?p=14555)) |
| Altitude illness | Acute mountain sickness (AMS), cerebral edema (HACE), pulmonary edema (HAPE), by the 2018 Lake Louise score | AMS is a headache and 3 or more points over four symptoms scored 0–3 (Lake Louise 2018). HACE needs immediate descent: without it, coma can come within 12–24 hours of the onset of ataxia (CDC). The main treatment is descent and oxygen. All from the [Medical library](Medical-Library) |
| Oxygen | Bottles, flow, regulator, mask, swapping a bottle on the move, failures, theft from caches | Usually 2–4 L/min; modern regulators give up to 8 L/min on short sections ([Explorersweb](https://explorersweb.com/2021/04/07/everest-technology-safety-or-something-else/)). A bottle holds 1,200 L at 300 bar, 6–10 hours by the flow |
| Energy | Fatigue, sleep, food, water, pace | Profound fatigue and a late summit are early signs associated with death on the descent ([BMJ 2008](https://pmc.ncbi.nlm.nih.gov/articles/PMC2602730)) |
| Cold | Body temperature, frostbite of fingers and face (from the [Medical library](Medical-Library)), wind chill, clothing | With wind above 48 km/h the felt temperature drops to roughly −46…−50 °C ([Arnette](https://www.alanarnette.com/2026/05/18/everest-2026-weather-alert-and-more-summits/)), where exposed skin can freeze in 2–5 minutes ([Environment Canada](https://www.canada.ca/en/services/environment/weather/severeweather/wind-chill-index.html)) |
| Weather | Jet stream, snowfall, May windows, forecasts with errors | Summit wind up to 48 km/h counts as safe; a summit push needs 4–7 such days in a row ([Arnette](https://www.alanarnette.com/2018/05/02/everest-2018-inside-the-mind-during-the-last-rotation/)) |
| Time | The mountain's clock, daylight, turnaround time | The mountain's time runs 12 times faster than play, an hour in five minutes ([the game's scale](Gameplay-and-Controls#the-games-scale)). Survivors reached the summit on average at 9:00–9:59, those who died at 13:00–13:59 (BMJ 2008) |
| Crowds | Other expeditions as AI agents, queues on the fixed ropes | 20 May 2026: 274 summits in one day; some climbers took about 12 hours from the South Col to the summit ([Arnette](https://www.alanarnette.com/blog/2026/06/02/everest-2026-season-summary-records-crowds-trash-winds/)) |
| Objective hazards | Seracs, avalanches, crevasses, cornices, more likely at some times of day and in some weather | They can't be "beaten", only avoided by spending less time under them: least likely before dawn, most in the afternoon sun |
| Gear | Crampons, ice axe, jumar, cowstails, boots, mittens, headlamp, batteries | Weight and failures: a broken crampon or a lost mitten matters as much as oxygen |
| Team | Sherpas and clients, with experience, fatigue, health, character | Sherpas tire and fall ill too; a client may refuse to descend |

The model's coefficients live in the [knowledge base](Realism-and-Sources), not in the code, so an expert can adjust them without a programmer. Since [#12](https://github.com/albalaeff/Everest-Game/issues/12) it holds the numbers behind oxygen, weather, cold, time and crowds, 87 records from 21 sources, with four questions for the guide where no source gives a number: the flow on each part of the climb, the bottles a summit push takes, today's turnaround times and where queues form.

## Built so far

Three systems run in the climb on the [latest build](https://albalaeff.github.io/Everest-Game/), on the Khumbu Icefall ([The route](The-Route#the-icefall-built-so-far)), alone and in a room. In each step of the core they come in this order: the clock, oxygen, the body, the hazards, then the slope physics.

- **The body** ([#22](https://github.com/albalaeff/Everest-Game/issues/22)).
  - SpO2 is read off the altitude the body feels: the real one, less what each litre a minute of oxygen buys, far more at rest than on the move.
  - Fatigue grows on the move by the pace's effort, faster for thirst, hunger and lost sleep, and falls at rest, but not in the death zone without oxygen. Tired, then profoundly tired, when the climber can only rest-step, then exhausted, when they stop until they've rested. It shows in how they move, not in a bar: they lean further the more tired they are, an exhausted climber is bent double, and they breathe faster ([Graphics, sound and interface](Graphics-Sound-Interface#built-so-far)).
  - The body sets how fast each climber goes: the pace's speed, times the capacity the altitude leaves, times their mass over their mass and their pack's. Shift is the faster pace, C the rest step. The speeds under it are the knowledge base's since [#26](https://github.com/albalaeff/Everest-Game/issues/26): 0.4 m/s on flat snow for a fresh climber at sea level, slower up and down steep ground and on ladders, so a climber at Base Camp with a 10 kg pack walks the flat at about 0.2 m/s, and a steady crossing of the Icefall takes 5.1 hours, the middle of the sources' 3–7.
  - Its numbers are `content/facts/body.json`'s: 20 facts from papers on PubMed Central, 15 coefficients each held by tests to the facts it's fitted to (the sections' hours, summit day's fatigue), and 7 questions for an expert.
  - Thirst, hunger and lost sleep only grow for now: drinking, eating and sleeping come with camp life ([#53](https://github.com/albalaeff/Everest-Game/issues/53)).
- **Oxygen** ([#23](https://github.com/albalaeff/Everest-Game/issues/23)).
  - Each climber starts with five bottles, the least a climb takes, each 1,200 L at 300 bar, on a regulator turned off.
  - + and − turn the flow a litre a minute at a time, up to 5 L/min, the middle of the regulators' 4 and 6 in the knowledge base. The bottle empties at that flow on the mountain's clock: at 4 L/min, five hours, or 25 minutes of play. An empty bottle is swapped for the next by itself, and after the last the flow stops.
  - The body breathes it, so SpO2 rises with the flow. The bottles are saved with the climb.
- **Objective hazards** ([#24](https://github.com/albalaeff/Everest-Game/issues/24)).
  - A serac, an avalanche slope, a hidden crevasse or a cornice is a stretch of the ground that may go only while someone is under it. The chance is lowest in the cold of the night. The day's warmth raises it from 06:00 to a peak at 14:00, gone by 20:00, less under cloud; snow and wind raise it too. Until the weather comes ([#39](https://github.com/albalaeff/Everest-Game/issues/39)), the scenario sets it.
  - A serac cracks 15 mountain seconds before it comes down, about 1.3 s of play, and an avalanche roars 30 s before; a snow bridge or a cornice gives no warning. Whoever gets clear is spared.
  - Each climber caught dies outright at the kind's odds, on a rope or off it: a serac 50% or 60%, an avalanche 30% or 40%, a snow bridge 0% or 50%, a cornice 5% or 90%. The rest are knocked down the slope at 3 m/s, and held by their rope if they're clipped. The dead lie where they come to rest; what follows a death is [#44](https://github.com/albalaeff/Everest-Game/issues/44)'s.
  - The ice axe stops a slide in its first second or so: a click or tap just above the climber, or the gamepad's right trigger, while they're still on the ground, within 1.5 m of it and no faster than 5 m/s.
  - The Icefall ([#26](https://github.com/albalaeff/Everest-Game/issues/26)) has hidden crevasses by the snow bridges each side of its first crevasse, seracs over the walls under the West Shoulder and under the hanging glacier near the top, at the heights of the 2014 and 2023 collapses, and a loaded slope before Camp 1. A crossing that sets off at 03:00 runs under half the risk of one from 10:00. The ridge's cornices come with [#35](https://github.com/albalaeff/Everest-Game/issues/35).
  - Its numbers are 33 coefficients in `content/facts/hazards.json`, fitted to the Icefall's and the ridge's facts, since no source read gives them. Three questions ask the guide how often each kind goes, what the weather changes, and what becomes of those caught.
- **The slope's numbers** ([#26](https://github.com/albalaeff/Everest-Game/issues/26)), in `content/facts/technique.json`, in place of the stand-in section's made-up ones.
  - Gravity and the snow's friction on a sliding climber are facts.
  - The speeds and the chance of a slip, by steepness on the ground and on a ladder, the cowstail's reach (0.8 m), the hazards' knock and the ice axe's self-arrest are 13 coefficients, fitted to the Icefall's hours, its ladders and the Lhotse Face: a slip comes on about one crossing in five, a scare on the rope for a climber clipped in, the 2012 fall for one who isn't. A headless crossing in the tests holds them to the sources' hours.
  - The guide's questions stand beside them: how fast climbers go and how often they slip by steepness, re-clipping, the ladders, the jumar and self-arrest.

## How the engine runs

- **Real time.** The core takes 20 steps a second, and the page and the room server keep calling it whether or not anyone acts. A slow phone and a fast PC take the same steps a second, even below ten frames a second, and a tab back from the background goes on where it paused.
- **In a room, the room is the clock.** The room server takes the steps, with every player's actions since the last one, and sends each step to every browser, which takes them in order and never steps on its own ([Co-op](Co-op)).
- **The mountain's clock.** Over the seconds of play runs the mountain's own time, 12 times faster, from the scenario's start date and hour. It jumps over what camp skips, a night or a rest day. It counts the core's steps, so it never drifts, and one clock serves the whole expedition, in co-op too.
- **Everyone moves at once.** One step takes every climber's actions together, so who goes first never depends on whose message reached the server first.
- **Same seed, same expedition.** The same seed and the same actions give the same result. That lets the room server run the expedition every player sees, and lets a balance runner play thousands of expeditions to check that dangerous strategies stay dangerous.

Source: [spec.md → Simulation systems](https://github.com/albalaeff/Everest-Game/blob/develop/spec.md#simulation-systems); the engine's rules: [docs/conventions/simulation-core.md](https://github.com/albalaeff/Everest-Game/blob/develop/docs/conventions/simulation-core.md).
