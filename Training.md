# Training

Training is built around the decisions that most often cost lives on Everest: a late turnaround, missed symptoms and running short of oxygen. The controls module is mandatory for everyone. An experienced climber can skip the theory by passing a short situational test.

## Modules

| Module | What the player can do after it | Can it be skipped? |
| --- | --- | --- |
| 0. Controls and interface | Walk, re-clip, check their condition, manage the camp and the group | No |
| 1. The body at altitude | Recognize mountain sickness, cerebral and pulmonary edema in themselves and others; plan acclimatization | Yes, by test |
| 2. Gear and technique | Crampons, ice axe, fixed ropes, jumar, ladders; always stay clipped in | Theory yes, practice no |
| 3. Oxygen | Work out the supply, choose the flow, swap a bottle, notice a regulator failure | Yes, by test |
| 4. Weather | Read the wind forecast, see the plume above the summit, choose a window | Yes, by test |
| 5. Decisions | Set a turnaround time in advance and stick to it; turn someone else around; help a casualty | No |
| 6. Leadership | Lead a group, assign Sherpas and oxygen, keep the group from pressuring the decision | No; unlocks with the leader role |

## Every module follows the same pattern

1. Explain briefly, with a source.
2. Show it on a live example in the training camp near the Icefall.
3. Let the player do it themselves, without hurry.
4. Test it under stress: at night, in wind, in a queue, with a tired body.

## Taking it into real life

- **"In real life" cards.** Next to every mechanic: what to do, the typical mistake, the source. The cards collect into a personal handbook that can be printed.
- **Plain about limits.** Physical skills, such as walking in crampons or using a jumar, must be learned with an instructor. The game trains understanding and decisions.
- **A debrief after every expedition.** The player sees a timeline of their decisions, the last point where everything could still have been fixed, and a real accident with a similar mistake. A successful expedition gets a debrief too: a summit reached after breaking the turnaround time counts as luck, not skill.

## Built so far

On the [latest build](https://albalaeff.github.io/Everest-Game/), on the Khumbu Icefall:

- **The coach** ([#192](https://github.com/albalaeff/Everest-Game/issues/192)), on the route: one tip at a time, the most pressing where the player stands, naming their own keys or thumbs, each drawn as a key cap. The tutorial plays once and is kept on the device: the walk and its paces, the clip, the changeover at an anchor, the jumar, ladders up and down, a crossing, blue ice, the seracs, the picks on a step of ice, stepping down from a lip and lowering down a step on its rope ([#216](https://github.com/albalaeff/Everest-Game/pull/216), [#217](https://github.com/albalaeff/Everest-Game/pull/217)). Warnings come whenever they matter: hanging on the rope, and what gets the climber out; unclipped where a slip is a fall; under the seracs; careless steps on ice or a ladder; a gust or a twist coming, someone passing, a ladder bouncing under you, a stand on the front points held too long ([#197](https://github.com/albalaeff/Everest-Game/issues/197)); a pick in brittle ice; a loose crampon or a dead headlamp ([#196](https://github.com/albalaeff/Everest-Game/issues/196)); a fallen ladder to set back with Pemba or a teammate ([#228](https://github.com/albalaeff/Everest-Game/issues/228)); each step of a rescue, and to clip in at a crevasse's edge before hauling ([#241](https://github.com/albalaeff/Everest-Game/issues/241)). In English and Russian.
- **On the ice tools** the coach's tips say which mouse button swings which hand's tool, that the feet step up under a pick that bites soundly, and to hold W to reach over a band of brittle ice ([#344](https://github.com/albalaeff/Everest-Game/issues/344), [#372](https://github.com/albalaeff/Everest-Game/issues/372)). In 3D, until the coach has seen a face climbed once, a small ring on the ice shows where the next pick would go and how it would bite, green well, amber poorly, red out of reach, dark-edged so it reads in the sun and under the headlamp; after that there are no marks (`IceMark`). The rest of the coach's words for 3D come with [#320](https://github.com/albalaeff/Everest-Game/issues/320).
- **Hints that point** ([#233](https://github.com/albalaeff/Everest-Game/issues/233)): each tip has an arrow on the slope at the place it's about, with its key or button beside it: where the carabiner goes, `[R] Clip here`, then `[E] Now the jumar, here`, on the next rope at an anchor, a cowstail at a time; which way to walk, climb a ladder or back off from a cracking serac, `{A} twice` since the climber turns first ([#235](https://github.com/albalaeff/Everest-Game/issues/235)); where a careful climber's next pick goes; the face to step down onto; the edge to pull a partner from or set a ladder back; the boots of a loose crampon. The clip's tip stays until both cowstails are on a rope.
- **At the fixed ropes** ([#247](https://github.com/albalaeff/Everest-Game/issues/247)) the coach helps every time the rope stops the player, not once: Space whenever the jumar's grip holds them back; at a rope's end the changeover as four steps, ticked off as they're done, the arrow on the one to do now and a ring naming the anchor; and at the first rope what the carabiner and the jumar are, drawn as the pack draws them. On a phone on its side the steps fold into a row of numbers, so the card leaves the climber in view.
- **Hazards met, not read about** ([#209](https://github.com/albalaeff/Everest-Game/issues/209)): every climb stages, from its seed, a serac that cracks ahead and a ladder that creaks and breaks, so the player meets each and learns what saves them: stop or back off, clip in. The weather turns, and the forecasts that tell it can be wrong ([#272](https://github.com/albalaeff/Everest-Game/issues/272)).
- **The debrief** ([#194](https://github.com/albalaeff/Everest-Game/issues/194)), at Camp 1 and on a death: a verdict and eight lines on the crossing (out of the Icefall against the sun, unclipped, unclipped where a slip was a fall, falls the rope caught and ones it didn't, minutes under the seracs and standing still there, what came down nearby), the checks skipped at Base Camp ([#196](https://github.com/albalaeff/Everest-Game/issues/196)) and Pemba when he pulled the player out ([#212](https://github.com/albalaeff/Everest-Game/issues/212)). An evacuation to Base Camp names the injuries and the hour ([#241](https://github.com/albalaeff/Everest-Game/issues/241)); frostbite stays in it, and a death from the cold is traced to standing in a wind colder than the clothes keep out ([#272](https://github.com/albalaeff/Everest-Game/issues/272)). A death traces its cause to the mistake, and [Start over] goes straight to Your climber. The timeline of decisions, and a real accident with a similar mistake, come with [#46](https://github.com/albalaeff/Everest-Game/issues/46) and [#71](https://github.com/albalaeff/Everest-Game/issues/71).

Source: [spec.md → Training](https://github.com/albalaeff/Everest-Game/blob/main/spec.md#training).
