# Realism and sources

Every number, mechanic and piece of advice in the game comes from an open source and names it. The facts live in a knowledge base kept apart from the code, so a mountain guide or a doctor can check and correct them without a programmer. Until they have, the game says it isn't reviewed by an expert.

## Principles

- **Source priority.**
  - Medicine: the [Medical library](Medical-Library), eleven sources read in full. The Wilderness Medical Society 2024 guidelines and the CDC Yellow Book 2026 come first, then the 2018 Lake Louise score, the UIAA Medical Commission and the Medex booklet.
  - Statistics: the Himalayan Database, and Alan Arnette's analyses of it.
  - Science: the BMJ study of mortality on Everest (2008).
  - Accidents: expedition reports, Explorersweb, Outside, The Himalayan Times.
- **A disclaimer** at the start and in training: the game trains knowledge and decisions, and replaces no course, instructor or doctor.
- **Medicines without doses.** The game explains why doctors use a medicine but never gives an amount: a doctor prescribes those. In the simulation a medicine is an action in the first-aid kit, not an instruction: each expedition carries a counted supply, in game units (days or courses, never milligrams), that the player manages.
- **Honest uncertainty.** Where sources disagree (camp altitudes, death counts, tour prices), the game shows a range, not one "exact" number.
- **Expert review before the public release.** Until a guide and a doctor have reviewed the facts and scenarios, the game is published only as a beta marked "not reviewed by an expert". Who reviews, and when, is the author's open decision ([#8](https://github.com/albalaeff/Everest-Game/issues/8)).

## The knowledge base

The records are JSON files in [`content/facts/`](https://github.com/albalaeff/Everest-Game/tree/develop/content/facts), one per area. CI checks every record: one without a source or a check date can't be merged.

- **A fact** is what the sources say. It has one version when they agree, or one per source when they don't. Each version has a value or a range with a unit, the source's title and link, and the day someone checked it.
- **An estimate:** a version whose source estimates its number rather than listing or measuring it, as with the prices of Nepalese operators, who mostly publish none, is marked as one. The experts' lists say so, and the game will wherever it shows the number.
- **A coefficient** is a number the model is tuned with that no source states, such as a fatigue rate. It names the facts it was fitted to: the game's scale, 1:12, is fitted to the 12 hours some climbers took from the South Col to the summit on 20 May 2026. The body's coefficients are held to their facts by tests that run the model, within the spread of the sources, and the slope's by a crossing of the Icefall that has to take the sources' hours.
- **A death** is one record per recorded death on Everest: who they were, and per source the date, place, altitude, cause and phase of the climb. **An accident** is the chain of decisions and conditions that led to its deaths, step by step, with the weather and the crowd, each statement with its sources ([Real accidents](Real-Accidents)).
- **Status:** each record is `source only` until an expert reviews it, then `expert-reviewed`. The game tells the player which.
- **What never goes in:** a dose (CI refuses a number in mg, µg, g, mL or IU, alone or per something, as in mg/kg), a number no source or fit supports (that becomes a question for an expert), anything about the real dead beyond facts and a source.

On 5 November 2026 the base holds 748 records, among them 130 on medicine, 36 on the route, 27 on oxygen, 14 on the weather, 12 on the cold, 28 on time, 15 on crowds, 42 on the body, 36 on the objective hazards, 26 on technique, the slope's numbers among them, 12 on the tours, 4 on Nepal's rules, and the accident chronicle's 349 deaths, its two totals and 9 accidents. Every medicine record cites the [Medical library](Medical-Library), and CI checks that too. The page and the room server read the same records. The areas filled so far:

| Area | Issue |
| --- | --- |
| Altitude medicine | [#10](https://github.com/albalaeff/Everest-Game/issues/10), done; the medical library, [#130](https://github.com/albalaeff/Everest-Game/issues/130) |
| The route | [#11](https://github.com/albalaeff/Everest-Game/issues/11), done ([The route](The-Route)) |
| Oxygen, weather, cold, time, crowds | [#12](https://github.com/albalaeff/Everest-Game/issues/12), done: 87 records from 21 sources ([Simulation](Simulation)) |
| Tours, prices and rules | [#13](https://github.com/albalaeff/Everest-Game/issues/13), done ([Roles and tours](Roles-and-Tours)) |
| The accident chronicle | [#14](https://github.com/albalaeff/Everest-Game/issues/14), done ([Real accidents](Real-Accidents)) |
| Questions for an expert | [#15](https://github.com/albalaeff/Everest-Game/issues/15) |
| The body: SpO2, capacity, paces and fatigue | [#22](https://github.com/albalaeff/Everest-Game/issues/22), done: 20 facts, 15 coefficients held to them by tests, 7 questions ([Simulation](Simulation#built-so-far)) |
| Objective hazards | [#24](https://github.com/albalaeff/Everest-Game/issues/24), done: 33 coefficients fitted to the route's facts, 3 questions for the guide ([Simulation](Simulation#built-so-far)) |
| The Icefall and the slope's numbers | [#26](https://github.com/albalaeff/Everest-Game/issues/26), done: the Icefall's length, steepness and ladders and the hour climbers set off; gravity and the snow's friction as facts, 13 coefficients fitted to the Icefall's hours ([The route](The-Route#the-icefall-built-so-far), [Simulation](Simulation#built-so-far)) |

The format in full: [docs/conventions/knowledge-base.md](https://github.com/albalaeff/Everest-Game/blob/develop/docs/conventions/knowledge-base.md).

## Sources

The spec lists every source, grouped as medicine, statistics and seasons, route, weather and oxygen, prices and rules, co-op, and phone: [spec.md → Sources](https://github.com/albalaeff/Everest-Game/blob/develop/spec.md#sources).

Source: [spec.md → Realism and accuracy principles](https://github.com/albalaeff/Everest-Game/blob/develop/spec.md#realism-and-accuracy-principles).
