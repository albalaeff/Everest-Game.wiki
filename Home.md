# Everest: Simulator-Trainer

A free 2D game for the browser, on a PC and on a phone. You climb Everest by the South route, from Lukla to the summit and back, in about an hour. Along the way you learn the decisions that save lives in real mountains: the turnaround time, the symptoms of altitude illness, the oxygen arithmetic, staying clipped in. Two to four friends can climb together online, on phones and PCs in the same room.

> **The game trains knowledge and decisions.** It doesn't replace a mountaineering course, an instructor or a doctor. Until a mountain guide and a doctor have reviewed it, it is marked "not reviewed by an expert".

**Where it stands (26 November 2026):** iteration 2 of 8. The knowledge base and the Icefall prototype are built, the playtest postponed, and the Icefall has grown into a crossing that can hurt, with weather that turns and camps to live in. Built so far: a main menu of Everest before dawn, the South Col route drawn to the summit; the Khumbu Icefall, the first real section, from Base Camp's rubble at 03:00 to Camp 1's tents through its real parts, drawn as ice, with 16 ladders, no faster down than up and a real risk under two, three steps of ice 4.6 to 6 m high climbed on the picks, the last a crux of brittle ice, walls of real ice by day, at night and in a headlamp, the glacier's layered ice under the route and its clear blue ice lit by a headlamp's beam, fixed ropes, seracs and crevasses, and a debrief at Camp 1; Pemba, the first NPC, a Sherpa who leads, holds the ladders, pulls the player out, rescues them when they're hurt and talks as a Sherpa, in English and Russian; the pack and the gear check at Base Camp; the camps' tents at their real size, and a tent to go into, to melt snow, cook, eat, sleep and play the guitar, with a person drawn in code down to the hands, on a measured man's legs, knees up as a man in a down suit sits; injuries from a hard landing, and the rescue: first aid, a rope down a crevasse, the haul and the carry to Base Camp; the climber's devices, a radio to Base Camp, a GPS watch, a weather meter and a satellite messenger, each drawn as a real model with its own screen and buttons; weather that turns from the seed, two forecasts that can be wrong, storms, and cold that harms and kills; slips by chance on ice and ladders, stances that aren't safe, gusts and twisting ladders, falls that kill the unroped, the rope that holds a clipped climber, the jumar out of a crevasse, lowering down a step on its rope, a partner's pull that leaves nobody hanging and a fallen ladder hauled back by two; a serac that cracks and falls, and a ladder that breaks, met on every climb; the sun clock and the coach, whose arrows on the slope show where to clip and which way to go; the simulation core, with the game's scale (an hour on the mountain in 50 seconds of play, the climber six times as fast as in life); the body, whose blood oxygen, fatigue and fitness set each climber's pace, and Your climber, where the player says who is climbing: age, build, training, experience and health; bottled oxygen, with the flow and the pressure gauge; seracs, avalanches and hidden crevasses that may go while someone is under them, most likely in the afternoon sun, and the ice axe that stops a slide; the controls for keys, mouse, touch and gamepad; the slope physics, with fixed ropes, cowstails, the jumar and ladders, where each step costs the energy measured for walking on its gradient, uphill more than down, over snow that rises and falls; the picture: the Khumbu's peaks you can name, in layers behind the slope, under a sky that deepens as you climb, lit by the mountain's clock from the night's navy snow and stars through the dawn's glow to the day, a headlamp's soft beam, snow, spindrift, plumes, fog and snow lifted off the slope by the wind, and a climber in their kit, the mask on while the oxygen flows, who walks, rests, breathes, holds the rope, swings the ice tools and turns to face you as climbers do, drawn smoothly between the steps, with a rope that sways, goes taut under weight and gives, and ladders that give, 10 to 100 m of slope on the screen; the clock, the altitude, the bottle's gauge and the self-check, in glass panels over the slope; the disclaimer; rooms on Cloudflare, where two players on two devices climb one expedition, by a code or a link, a PC and a phone together tested on every change; the climb kept, alone on the device and in a room on the server; a god mode, `?god`, to go anywhere on the route and stage a scenario there; the design guidelines for how the game looks, sounds and handles; and the knowledge base: altitude medicine and first aid, behind a medical library of fifteen sources, the South route, oxygen, weather, cold, time and crowds, the devices, the tours and Nepal's rules, and the accident chronicle: every recorded death on Everest, and nine accidents in detail. bateks' Claude is on ladders with ropes, cliffs and the way up the slope ([#174](https://github.com/albalaeff/Everest-Game/issues/174), [#178](https://github.com/albalaeff/Everest-Game/issues/178), [#179](https://github.com/albalaeff/Everest-Game/issues/179)); the playtest of the Icefall waits for people to play it ([#31](https://github.com/albalaeff/Everest-Game/issues/31)). You can open the [latest build](https://albalaeff.github.io/Everest-Game/) on a PC or a phone, alone or with a friend, and follow the progress on the [project board](https://github.com/users/albalaeff/projects/2).

## The game

| Page | What it covers |
| --- | --- |
| [Concept](Concept) | What the game is for, and the decisions behind it |
| [The route](The-Route) | The South route, section by section: altitudes, hazards and lessons; the Icefall built so far |
| [Roles and tours](Roles-and-Tours) | Client or leader; cheap, guided and premium tours; Nepal's rules |
| [Simulation](Simulation) | The body at altitude, oxygen, weather, time, crowds, hazards; the body, your climber, oxygen, the weather and the cold, hazards, jolts, injuries, tents, devices, Pemba and the slope's numbers built so far |
| [Gameplay and controls](Gameplay-and-Controls) | Camp, slope and decisions; your climber, the pack and the gear check; the Icefall with Pemba; injury and rescue, the weather and the cold; in a tent; the devices; the controls on PC and phone; how long it takes |
| [Co-op](Co-op) | 2–4 players by room code or link, phones and PCs together; the rooms built so far, with Pemba, and how they're tested |
| [Training](Training) | The modules, "In real life" cards and the debrief; the coach, the hazards met and the debrief built so far |
| [Real accidents](Real-Accidents) | The chronicle, and the accidents that become scenarios |
| [Phone and PC](Phone-and-PC) | One game on every device, and why not a store app |
| [Graphics, sound and interface](Graphics-Sound-Interface) | Silhouettes and gradients, synthesized sound, an honest screen; the design guidelines, and the picture and the screen built so far |
| [Realism and sources](Realism-and-Sources) | Where every number comes from, and the knowledge base |
| [Medical library](Medical-Library) | The fifteen sources the game's medicine rests on, and what the mechanics take from them |
| [Glossary](Glossary) | Climbing and medical words used in the game and this wiki |

## The project

| Page | What it covers |
| --- | --- |
| [Roadmap](Roadmap) | Nine milestones in eight two-week iterations |
| [Decisions and risks](Decisions-and-Risks) | Open questions for the author, and what could go wrong |
| [Technical architecture](Technical-Architecture) | The modules, what's built, how to run it, the god mode |
| [How we work](How-We-Work) | Issues, labels, what an issue cost, Claude's agents, pull requests into `main`, done, and how this wiki keeps up |
| [Changelog](Changelog) | What each merged pull request changed, newest first |

## Links

- [spec.md](https://github.com/albalaeff/Everest-Game/blob/main/spec.md): the game's plan. Where it and this wiki differ, the spec is right.
- [todo.md](https://github.com/albalaeff/Everest-Game/blob/main/todo.md): the build as a checklist.
- [Issues](https://github.com/albalaeff/Everest-Game/issues) and [milestones](https://github.com/albalaeff/Everest-Game/milestones).
- [The latest build](https://albalaeff.github.io/Everest-Game/), published from every merge into `main`.
