# Everest: Simulator-Trainer

A free 2D game for the browser, on a PC and on a phone. You climb Everest by the South route, from Lukla to the summit and back, in about two hours. Along the way you learn the decisions that save lives in real mountains: the turnaround time, the symptoms of altitude illness, the oxygen arithmetic, staying clipped in. Two to four friends can climb together online, on phones and PCs in the same room.

> **The game trains knowledge and decisions.** It doesn't replace a mountaineering course, an instructor or a doctor. Until a mountain guide and a doctor have reviewed it, it is marked "not reviewed by an expert".

**Where it stands (6 November 2026):** iteration 1 of 8, the knowledge base and the Icefall prototype, all built but the playtest. Built so far: the Khumbu Icefall, the first real section, from Base Camp's tents at 03:00 to Camp 1's, with its ladders, fixed ropes, seracs and crevasses, and a notice at Camp 1 of how long the crossing took; the simulation core, with the game's scale (an hour on the mountain in 100 seconds of play, the climber three times as fast as in life); the body, whose blood oxygen, fatigue and fitness set each climber's pace, and Your climber, where the player says who is climbing: age, build, training, experience and health; bottled oxygen, with the flow and the pressure gauge; seracs, avalanches and hidden crevasses that may go while someone is under them, most likely in the afternoon sun, and the ice axe that stops a slide; the controls for keys, mouse, touch and gamepad; the slope physics, with fixed ropes, cowstails, the jumar and ladders, where each step costs the energy measured for walking on its gradient, uphill more than down, over snow that rises and falls; the picture: the Khumbu's peaks in layers behind the slope, lit by the mountain's clock from the night's navy snow and stars through the dawn's glow to the day, a headlamp's soft beam, snow and spindrift by the weather, and a climber in their kit who walks, rests, breathes and holds the rope as climbers do, drawn smoothly between the steps, with a rope that sways and ladders that give, 10 to 100 m of slope on the screen; the clock, the altitude, the bottle's gauge and the self-check, in glass panels over the slope; the disclaimer; rooms on Cloudflare, where two players on two devices climb one expedition, by a code or a link, a PC and a phone together tested on every change; the climb kept, alone on the device and in a room on the server; the design guidelines for how the game looks, sounds and handles; and the knowledge base: altitude medicine, behind a medical library of eleven sources, the South route, oxygen, weather, cold, time and crowds, the tours and Nepal's rules, and the accident chronicle: every recorded death on Everest, and nine accidents in detail. The final style and the player's mark in a crowd are in progress; next comes the playtest of the Icefall, once people can play it. You can open the [latest build](https://albalaeff.github.io/Everest-Game/) on a PC or a phone, alone or with a friend, and follow the progress on the [project board](https://github.com/users/albalaeff/projects/2).

## The game

| Page | What it covers |
| --- | --- |
| [Concept](Concept) | What the game is for, and the decisions behind it |
| [The route](The-Route) | The South route, section by section: altitudes, hazards and lessons; the Icefall built so far |
| [Roles and tours](Roles-and-Tours) | Client or leader; cheap, guided and premium tours; Nepal's rules |
| [Simulation](Simulation) | The body at altitude, oxygen, weather, time, crowds, hazards; the body, your climber, oxygen, hazards and the slope's numbers built so far |
| [Gameplay and controls](Gameplay-and-Controls) | Camp, slope and decisions; your climber; the controls on PC and phone; how long it takes |
| [Co-op](Co-op) | 2–4 players by room code or link, phones and PCs together; the rooms built so far, and how they're tested |
| [Training](Training) | The modules, "In real life" cards and the debrief |
| [Real accidents](Real-Accidents) | The chronicle, and the accidents that become scenarios |
| [Phone and PC](Phone-and-PC) | One game on every device, and why not a store app |
| [Graphics, sound and interface](Graphics-Sound-Interface) | Silhouettes and gradients, synthesized sound, an honest screen; the design guidelines, and the picture and the screen built so far |
| [Realism and sources](Realism-and-Sources) | Where every number comes from, and the knowledge base |
| [Medical library](Medical-Library) | The eleven sources the game's medicine rests on, and what the mechanics take from them |
| [Glossary](Glossary) | Climbing and medical words used in the game and this wiki |

## The project

| Page | What it covers |
| --- | --- |
| [Roadmap](Roadmap) | Nine milestones in eight two-week iterations |
| [Decisions and risks](Decisions-and-Risks) | Open questions for the author, and what could go wrong |
| [Technical architecture](Technical-Architecture) | The modules, what's built, how to run it |
| [How we work](How-We-Work) | Issues, labels, Claude's agents, pull requests, done, and how this wiki keeps up |
| [Changelog](Changelog) | What each merged pull request changed, newest first |

## Links

- [spec.md](https://github.com/albalaeff/Everest-Game/blob/develop/spec.md): the game's plan. Where it and this wiki differ, the spec is right.
- [todo.md](https://github.com/albalaeff/Everest-Game/blob/develop/todo.md): the build as a checklist.
- [Issues](https://github.com/albalaeff/Everest-Game/issues) and [milestones](https://github.com/albalaeff/Everest-Game/milestones).
- [The latest build](https://albalaeff.github.io/Everest-Game/), published from every merge into `develop`.
