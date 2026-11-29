# Roadmap

Development goes from the riskiest part to the simplest. The first section is the Icefall prototype, and the summit push follows, because it's the hardest to get right. Only then comes the whole route. Every stage ends with a version that can be played through and shown. The phone and the network are in from the first prototype.

The plan has nine milestones in eight two-week iterations. It's a first plan: the dates are revisited after the prototype's playtest ([#31](https://github.com/albalaeff/Everest-Game/issues/31)), once the pace of work is clear.

## Iterations

| Iteration | Dates | Milestone | What it delivers | Check at the end |
| --- | --- | --- | --- | --- |
| 1 | 31 Oct – 13 Nov 2026 | [1. Knowledge base](https://github.com/albalaeff/Everest-Game/milestone/1), [2. Prototype: Icefall](https://github.com/albalaeff/Everest-Game/milestone/2) | Facts with sources; walking, fixed ropes, ladders, fatigue and oxygen on the Icefall, played in one room from a PC and a phone | Re-clipping and fatigue feel plausible in playtests |
| 2 | 14 – 27 Nov | [3. Vertical slice: summit push](https://github.com/albalaeff/Everest-Game/milestone/3) | South Col → summit → descent, solo and as a pair online | The push takes 10–15 min, and the turnaround decisions are clear |
| 3 (now) | 28 Nov – 11 Dec | [4. Whole route](https://github.com/albalaeff/Everest-Game/milestone/4) | The trek, Base Camp, rotations, tour choice, gear, saves, the phone install | |
| 4 | 12 – 25 Dec | [5. Training and real accidents](https://github.com/albalaeff/Everest-Game/milestone/5) | Training modules, "In real life" cards, debriefs, 15–20 scenarios | |
| 5 | 26 Dec – 8 Jan 2027 | [6. Co-op and leader role](https://github.com/albalaeff/Everest-Game/milestone/6) | Up to 4 players by code, radio, the camp coordinator, the leader role | |
| 6 | 9 – 22 Jan | [7. Graphics, sound, languages](https://github.com/albalaeff/Everest-Game/milestone/7) | The final style, sound synthesis, RU and EN, performance | |
| 7 | 23 Jan – 5 Feb | [8. Open beta](https://github.com/albalaeff/Everest-Game/milestone/8) | A free release marked "not reviewed by an expert" | A guide and a doctor have reviewed the facts and scenarios |
| 8 | 6 – 19 Feb | [9. Release 1.0](https://github.com/albalaeff/Everest-Game/milestone/9) | Free on GitHub Pages or itch.io | |

A decision sits one iteration before the work that needs its answer ([Decisions and risks](Decisions-and-Risks)).

## Where things stand (29 November 2026)

- **Done:**
  - the knowledge base: its format, altitude medicine, the medical library, the South route, oxygen, weather, cold, time and crowds, the tours, prices and Nepal's rules, the accident chronicle, and the questions for an expert;
  - the game's TypeScript project with its CI and preview;
  - the simulation core, and the game's scale: the route drawn at 1:12, the mountain's clock 72 times faster than play since the climb went twice as fast, the climber six times as fast as in life, so each section keeps its real hours and the whole climb takes about an hour ([#278](https://github.com/albalaeff/Everest-Game/issues/278));
  - the body model: blood oxygen, fatigue and the pace, setting each climber's speed;
  - Your climber: age, build, training, experience and health, said before every climb alone, setting the climber's fitness and their speed on ladders and ropes;
  - speeds and effort from measurements: each step costs the energy measured for walking on its gradient, so uphill tires more than downhill, and a heavier pack slows and tires;
  - bottled oxygen: the bottles, the flow and the pressure gauge;
  - objective hazards by the hour and the weather, and the ice axe's self-arrest;
  - the input layer;
  - slope physics, on snow that rises and falls;
  - fixed ropes, cowstails, the jumar and ladders;
  - rendering: the slope in layers, the camera on the climber, the zoom from 10 to 100 m;
  - the graphics and animation, toward the visual target: the Khumbu's peaks behind the slope, the light by the mountain's clock with the scene's navy night and dawn glow, the headlamp's soft beam, the weather's snow and spindrift, and a climber in their kit who walks, rests, breathes and holds the rope, drawn between the steps, the boots planted on the snow, with a rope that bends and sways and ladders that give;
  - the disclaimer, the beta mark, the clock, the altitude, the bottle's gauge and the self-check on screen, in glass panels over the slope;
  - the design guidelines for what the player sees, hears and touches;
  - the room server on Cloudflare: rooms by code or link, the expedition stepped on the server for every player, and the climb kept, alone and in a room;
  - the co-op test: CI plays a PC and a phone in one room, climbing the Icefall's first ladder together;
  - the Khumbu Icefall, Base Camp to Camp 1: its ladders, fixed ropes, seracs and crevasses, the camps' tents and the arrival at Camp 1, and the slope's numbers in the knowledge base;
  - the final style: peaks you can name, a sky that deepens as you climb, weather you can read ([#86](https://github.com/albalaeff/Everest-Game/issues/86)); the mask with the oxygen, and the player's mark in a crowd ([#87](https://github.com/albalaeff/Everest-Game/issues/87));
  - the Icefall in its real parts, drawn as ice: the moraine, the Popcorn, the ladder maze, the Football Field, the Upper Icefall and the Western Cwm, with 16 ladders and three steps of ice, 4.6 to 6 m, the last a crux of brittle ice, its walls and the glacier's ice under the route real ice by day, at night and in a headlamp ([#172](https://github.com/albalaeff/Everest-Game/issues/172), [#184](https://github.com/albalaeff/Everest-Game/issues/184), [#217](https://github.com/albalaeff/Everest-Game/pull/217), [#290](https://github.com/albalaeff/Everest-Game/issues/290), [#306](https://github.com/albalaeff/Everest-Game/issues/306));
  - the dangers that make the rope matter: slips by chance on ice, ladders and steep snow, stances that aren't safe, gusts and twisting ladders, falls that kill the unroped, the rope that holds a clipped climber, the jumar out of a crevasse, lowering down a step on its rope, clips that take their time, ladders no faster down than up, two on one ladder a real risk, and nobody left hanging on their rope after a slip ([#190](https://github.com/albalaeff/Everest-Game/issues/190), [#208](https://github.com/albalaeff/Everest-Game/issues/208), [#197](https://github.com/albalaeff/Everest-Game/issues/197), [#256](https://github.com/albalaeff/Everest-Game/issues/256), [#305](https://github.com/albalaeff/Everest-Game/issues/305));
  - ice climbing on the picks, with a second ice tool that pays, and the tools drawn and swung as climbers swing them ([#216](https://github.com/albalaeff/Everest-Game/pull/216), [#219](https://github.com/albalaeff/Everest-Game/pull/219));
  - the pack and the gear check at Base Camp, each skipped check catching up on the route ([#196](https://github.com/albalaeff/Everest-Game/issues/196), [#216](https://github.com/albalaeff/Everest-Game/pull/216)), and the first-aid and rescue kits ([#241](https://github.com/albalaeff/Everest-Game/issues/241));
  - the hazards met on every climb: a serac that cracks, falls and shatters on the route, a ladder that breaks and stays down until two climbers haul it back, and a partner's pull out of a crevasse ([#209](https://github.com/albalaeff/Everest-Game/issues/209), [#228](https://github.com/albalaeff/Everest-Game/issues/228), [#229](https://github.com/albalaeff/Everest-Game/issues/229));
  - the coach, the sun clock, and the debrief at Camp 1 and on a death ([#192](https://github.com/albalaeff/Everest-Game/issues/192), [#194](https://github.com/albalaeff/Everest-Game/issues/194));
  - Pemba, the first NPC: a Sherpa who leads, holds the ladders, pulls the player out and talks as a Sherpa, in English and Russian ([#212](https://github.com/albalaeff/Everest-Game/issues/212), [#218](https://github.com/albalaeff/Everest-Game/issues/218));
  - wind you can see, stiff boots, the gaze over a lip and steps without a stutter ([#223](https://github.com/albalaeff/Everest-Game/issues/223), [#175](https://github.com/albalaeff/Everest-Game/issues/175), [#188](https://github.com/albalaeff/Everest-Game/issues/188), [#222](https://github.com/albalaeff/Everest-Game/issues/222));
  - the main menu: Everest before dawn, with the South Col route drawn to the summit ([#248](https://github.com/albalaeff/Everest-Game/issues/248));
  - the god mode, to go anywhere on the route and stage a scenario there ([#245](https://github.com/albalaeff/Everest-Game/issues/245));
  - the rope taut under weight, the climber who turns to face you, a fall and a haul drawn as they'd look, and the coach's arrows on the slope and help at the fixed ropes ([#232](https://github.com/albalaeff/Everest-Game/issues/232), [#235](https://github.com/albalaeff/Everest-Game/issues/235), [#243](https://github.com/albalaeff/Everest-Game/issues/243), [#233](https://github.com/albalaeff/Everest-Game/issues/233), [#247](https://github.com/albalaeff/Everest-Game/issues/247));
  - the camps' tents at their real size, and a tent to go into, with its stores, its chores and a person drawn in code down to the hands, on a measured man's legs ([#258](https://github.com/albalaeff/Everest-Game/issues/258), [#264](https://github.com/albalaeff/Everest-Game/issues/264), [#269](https://github.com/albalaeff/Everest-Game/issues/269), [#274](https://github.com/albalaeff/Everest-Game/issues/274), [#285](https://github.com/albalaeff/Everest-Game/issues/285));
  - injuries from a hard landing, and the rescue: first aid, a rope down a crevasse, the haul and the carry to Base Camp, by Pemba or a player with the kits ([#241](https://github.com/albalaeff/Everest-Game/issues/241), [#279](https://github.com/albalaeff/Everest-Game/issues/279));
  - the climber's devices: a radio to Base Camp, a GPS watch, a weather meter and a satellite messenger, seen in the hand, each drawn as a real model with its own screen and buttons ([#260](https://github.com/albalaeff/Everest-Game/issues/260), [#271](https://github.com/albalaeff/Everest-Game/issues/271), [#284](https://github.com/albalaeff/Everest-Game/issues/284));
  - weather that changes from the seed, two forecasts that can be wrong, a storm, and cold that harms and kills ([#272](https://github.com/albalaeff/Everest-Game/issues/272));
  - the Icefall in 3D, in first person, behind `?3d`: the first level of the move to 3D, on the same simulation, its ground the physics' own, with ladders, ropes, towers of ice, the valley's walls, Pemba, the teammate and your own body below you, the light by the mountain's clock, drawn to look like the place and at 60 frames a second on a laptop's built-in graphics ([#311](https://github.com/albalaeff/Everest-Game/issues/311), [#313](https://github.com/albalaeff/Everest-Game/issues/313));
  - GitHub flow: `main` the only long-lived branch, every merge into it published ([#300](https://github.com/albalaeff/Everest-Game/issues/300)), and one watcher per machine across every worktree of the repository ([#307](https://github.com/albalaeff/Everest-Game/issues/307)).
- **In progress:**
  - in 3D: the camps' tents, gone into in first person ([#314](https://github.com/albalaeff/Everest-Game/issues/314)), and climbers who look like real climbers ([#324](https://github.com/albalaeff/Everest-Game/issues/324)), each in its PR; and an agent that measures the 3D picture's frame time itself ([#323](https://github.com/albalaeff/Everest-Game/issues/323));
  - ladders with ropes, cliffs and the way up the slope, by bateks' Claude ([#174](https://github.com/albalaeff/Everest-Game/issues/174), [#178](https://github.com/albalaeff/Everest-Game/issues/178), [#179](https://github.com/albalaeff/Everest-Game/issues/179)).
- **Next:**
  - the rest of the Icefall in 3D: the hazards seen, falls and the rescue in first person, snowfall and blown snow, the phones' controls, the real peaks, the coach's words for 3D, and the devices in the hands ([#315](https://github.com/albalaeff/Everest-Game/issues/315)–[#320](https://github.com/albalaeff/Everest-Game/issues/320), [#326](https://github.com/albalaeff/Everest-Game/issues/326));
  - the prototype's playtest, which judges how the crossing feels, on PCs and phones, alone and in one room, postponed until people can play it ([#31](https://github.com/albalaeff/Everest-Game/issues/31));
  - falls that hurt, and slips by the climber's state ([#151](https://github.com/albalaeff/Everest-Game/issues/151)), seracs and snow bridges you can feel ([#198](https://github.com/albalaeff/Everest-Game/issues/198)), the coach's help that steps back ([#199](https://github.com/albalaeff/Everest-Game/issues/199)), the Icefall that moves between climbs ([#200](https://github.com/albalaeff/Everest-Game/issues/200)) and Pemba's live voice ([#224](https://github.com/albalaeff/Everest-Game/issues/224)), all postponed for now;
  - a casualty beyond a broken ladder, waiting for albalaeff's choice ([#262](https://github.com/albalaeff/Everest-Game/issues/262)), and choosing the day and the hour to set off by the forecast ([#273](https://github.com/albalaeff/Everest-Game/issues/273));
  - the summit push, iteration 2's milestone, whose issues are postponed for now ([milestone](https://github.com/albalaeff/Everest-Game/milestone/3)).

## Following progress

- The [project board](https://github.com/users/albalaeff/projects/2) shows every issue by iteration:
  - *By iteration* is the main list;
  - *Current iteration* and *Next iteration* are boards by status;
  - *Decisions* lists the open questions.
- [todo.md](https://github.com/albalaeff/Everest-Game/blob/main/todo.md) is the same plan as a checklist: each merged task ticks its boxes.

Source: [spec.md → Development plan](https://github.com/albalaeff/Everest-Game/blob/main/spec.md#development-plan).
