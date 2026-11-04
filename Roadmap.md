# Roadmap

Development goes from the riskiest part to the simplest. The first section is the Icefall prototype, and the summit push follows, because it's the hardest to get right. Only then comes the whole route. Every stage ends with a version that can be played through and shown. The phone and the network are in from the first prototype.

The plan has nine milestones in eight two-week iterations. It's a first plan: the dates are revisited after the prototype's playtest ([#31](https://github.com/albalaeff/Everest-Game/issues/31)), once the pace of work is clear.

## Iterations

| Iteration | Dates | Milestone | What it delivers | Check at the end |
| --- | --- | --- | --- | --- |
| 1 (now) | 31 Oct – 13 Nov 2026 | [1. Knowledge base](https://github.com/albalaeff/Everest-Game/milestone/1), [2. Prototype: Icefall](https://github.com/albalaeff/Everest-Game/milestone/2) | Facts with sources; walking, fixed ropes, ladders, fatigue and oxygen on the Icefall, played in one room from a PC and a phone | Re-clipping and fatigue feel plausible in playtests |
| 2 | 14 – 27 Nov | [3. Vertical slice: summit push](https://github.com/albalaeff/Everest-Game/milestone/3) | South Col → summit → descent, solo and as a pair online | The push takes 60–90 min, and the turnaround decisions are clear |
| 3 | 28 Nov – 11 Dec | [4. Whole route](https://github.com/albalaeff/Everest-Game/milestone/4) | The trek, Base Camp, rotations, tour choice, gear, saves, the phone install | |
| 4 | 12 – 25 Dec | [5. Training and real accidents](https://github.com/albalaeff/Everest-Game/milestone/5) | Training modules, "In real life" cards, debriefs, 15–20 scenarios | |
| 5 | 26 Dec – 8 Jan 2027 | [6. Co-op and leader role](https://github.com/albalaeff/Everest-Game/milestone/6) | Up to 4 players by code, radio, the camp coordinator, the leader role | |
| 6 | 9 – 22 Jan | [7. Graphics, sound, languages](https://github.com/albalaeff/Everest-Game/milestone/7) | The final style, sound synthesis, RU and EN, performance | |
| 7 | 23 Jan – 5 Feb | [8. Open beta](https://github.com/albalaeff/Everest-Game/milestone/8) | A free release marked "not reviewed by an expert" | A guide and a doctor have reviewed the facts and scenarios |
| 8 | 6 – 19 Feb | [9. Release 1.0](https://github.com/albalaeff/Everest-Game/milestone/9) | Free on GitHub Pages or itch.io | |

A decision sits one iteration before the work that needs its answer ([Decisions and risks](Decisions-and-Risks)).

## Where things stand (4 November 2026)

- **Done:**
  - the knowledge base's format, its altitude medicine, the medical library, the South route, the tours, prices and Nepal's rules, and the questions for an expert;
  - the game's TypeScript project with its CI and preview;
  - the simulation core, and the game's scale: one ratio, 1:12, for the mountain's clock and the route;
  - the input layer;
  - slope physics;
  - fixed ropes, cowstails, the jumar and ladders;
  - rendering: the slope in layers, the camera on the climber;
  - the disclaimer and the beta mark;
  - the room server on Cloudflare: rooms by code or link, the expedition stepped on the server for every player, and the climb kept, alone and in a room.
- **In progress:** the knowledge base's other records: oxygen, weather, cold, time and crowds, and the accident chronicle.
- **Next in this iteration:**
  - the body model, oxygen, objective hazards and the on-screen gauges;
  - then the Icefall itself and the co-op test from a PC and a phone.

## Following progress

- The [project board](https://github.com/users/albalaeff/projects/2) shows every issue by iteration:
  - *By iteration* is the main list;
  - *Current iteration* and *Next iteration* are boards by status;
  - *Decisions* lists the open questions.
- [todo.md](https://github.com/albalaeff/Everest-Game/blob/develop/todo.md) is the same plan as a checklist: each merged task ticks its boxes.

Source: [spec.md → Development plan](https://github.com/albalaeff/Everest-Game/blob/develop/spec.md#development-plan).
