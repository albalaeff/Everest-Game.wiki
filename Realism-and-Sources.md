# Realism and sources

Every number, mechanic and piece of advice in the game comes from an open source and names it. The facts live in a knowledge base kept apart from the code, so a mountain guide or a doctor can check and correct them without a programmer. Until they have, the game says it isn't reviewed by an expert.

## Principles

- **Source priority.**
  - Medicine: the [Medical library](Medical-Library), fifteen sources read in full. The Wilderness Medical Society 2024 guidelines and the CDC Yellow Book 2026 come first, then the 2018 Lake Louise score, the UIAA Medical Commission and the Medex booklet.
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
- **A coefficient** is a number the model is tuned with that no source states, such as a fatigue rate. It names the facts it was fitted to: the mountain's clock, 72 times faster than play, is fitted so that the 12 hours some climbers took from the South Col to the summit on 20 May 2026 play in 10 minutes. The body's coefficients are held to their facts by tests that run the model, within the spread of the sources, and the slope's by crossings of the Icefall that have to take the sources' hours, up and down, for a typical client, a novice and a veteran.
- **A death** is one record per recorded death on Everest: who they were, and per source the date, place, altitude, cause and phase of the climb. **An accident** is the chain of decisions and conditions that led to its deaths, step by step, with the weather and the crowd, each statement with its sources ([Real accidents](Real-Accidents)).
- **Status:** each record is `source only` until an expert reviews it, then `expert-reviewed`. The game tells the player which.
- **What never goes in:** a dose (CI refuses a number in mg, µg, g, mL or IU, alone or per something, as in mg/kg), a number no source or fit supports (that becomes a question for an expert), anything about the real dead beyond facts and a source.

On 22 November 2026 the base holds 1,080 records, among them 160 on medicine, 6 on acclimatization, 46 on the route, 27 on oxygen, 84 on the weather, 49 on the cold, 31 on time, 15 on crowds, 60 on the body, 53 on the objective hazards, 97 on technique, the slope's numbers among them, 56 on gear, 13 on the Sherpas' life, 6 on the mountain's history, 12 on the tours, 5 on Nepal's rules, and the accident chronicle's 349 deaths, its two totals and 9 accidents. Every medicine record cites the [Medical library](Medical-Library), and CI checks that too. The page and the room server read the same records. The areas filled so far:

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
| Your climber: fitness, age, experience and health | [#145](https://github.com/albalaeff/Everest-Game/issues/145), done: the VO2max estimate from sex, age, BMI and training, its activity scale, the summits and deaths by age, obesity, and how experience changes the summits, as facts; the novice's and the veteran's speed on ladders and ropes, 2 coefficients fitted to the Icefall's longest and shortest hours; 5 medicine records on past altitude illness and conditions, from the CDC Yellow Book; 2 questions ([Simulation](Simulation#built-so-far)) |
| The cost of walking | [#150](https://github.com/albalaeff/Everest-Game/issues/150), done: 7 facts from Minetti et al. 2002, the energy walking costs from 45% down to 45% up; the walking power, 2.5 W/kg, and the fastest walk, 0.5 m/s, fitted to the Icefall up and down, in place of 3 made-up speeds ([Simulation](Simulation#built-so-far)) |
| The scale the route is drawn at | [#167](https://github.com/albalaeff/Everest-Game/issues/167), done: 1:12 for the route, apart from the clock's, 1:72 since [#278](https://github.com/albalaeff/Everest-Game/issues/278), refit to the slowest summit day in 10 minutes ([Gameplay and controls](Gameplay-and-Controls#the-games-scale)) |
| The Icefall's real parts and steps of ice | [#172](https://github.com/albalaeff/Everest-Game/issues/172), [#184](https://github.com/albalaeff/Everest-Game/issues/184), done, and [#217](https://github.com/albalaeff/Everest-Game/pull/217): the route's parts, the ladders the sources count, the steps of ice and the fixed lines rappelled down ([The route](The-Route#the-icefall-built-so-far)) |
| Slips, stances, jolts and the rope | [#190](https://github.com/albalaeff/Everest-Game/issues/190), [#208](https://github.com/albalaeff/Everest-Game/issues/208), [#197](https://github.com/albalaeff/Everest-Game/issues/197), done: the chance of a slip by the ground and the pace, the steepest ice a flat foot holds on, 40°, the gusts and twisting ladders, the clip's and the changeover's time, refit to the Icefall's hours ([Simulation](Simulation#built-so-far)) |
| Gear | [#196](https://github.com/albalaeff/Everest-Game/issues/196), done, and [#216](https://github.com/albalaeff/Everest-Game/pull/216): `gear.json`, the crampons, the headlamp, the water and the pack, 5 facts, 4 coefficients and a question ([Gameplay and controls](Gameplay-and-Controls#the-pack)) |
| The Sherpas and the mountain's history | [#212](https://github.com/albalaeff/Everest-Game/issues/212), [#218](https://github.com/albalaeff/Everest-Game/issues/218), done: `sherpas.json`, 11 facts on Sherpa life, and `history.json`, 6 on the mountain's years, behind Pemba's words ([Gameplay and controls](Gameplay-and-Controls#pemba)) |
| The fixed rope under weight | [#232](https://github.com/albalaeff/Everest-Game/issues/232), done: how far a fixed rope stretches and how it runs under a climber's weight, from written accounts and rope specifications (`gear.fixed-rope-stretch`, `gear.fixed-rope-under-weight`) ([Graphics, sound and interface](Graphics-Sound-Interface#built-so-far)) |
| The tents, the stove and sleep | [#258](https://github.com/albalaeff/Everest-Game/issues/258), done: a three-person expedition tent's floor and peak, the gas canister, the stove's and the meal's times and gas, the nap, the breakfast and what an hour's sleep gives back, in `gear.json`, `time.json` and `body.json` ([Gameplay and controls](Gameplay-and-Controls#in-a-tent)) |
| Injuries, first aid and the rescue | [#241](https://github.com/albalaeff/Everest-Game/issues/241), done: 41 records in `medicine.json`, `technique.json`, `sherpas.json` and `gear.json`, the landings that injure by their speed and by how the body comes down, the tourniquet, the splint, the kits and the haul, and four new sources in the medical library ([Gameplay and controls](Gameplay-and-Controls#injury-and-rescue), [Medical library](Medical-Library)) |
| The devices, the air and the wind chill | [#260](https://github.com/albalaeff/Everest-Game/issues/260), done: the radios, satellite trackers and their SOS, the RECCO reflector Nepal requires since 2024, GPS watches and their limits, weather meters and batteries in the cold, in `gear.json` and `rules.json`; Base Camp's weather station by the hour, the spring lapse rate and the measured winds, in `weather.json`; Canada's wind chill index and its risk bands, in `cold.json`. The question for an expert on the Icefall's winds is gone ([Gameplay and controls](Gameplay-and-Controls#the-devices)) |
| The weather, the forecasts and the cold | [#272](https://github.com/albalaeff/Everest-Game/issues/272), done: 41 weather records, 26 cold and 2 gear, from the WMS 2019 hypothermia guideline, the AAFP, the MSD Manual, Perry et al. 2020, NOAA NESDIS, Penn State, Scientific American 2016, ExplorersWeb 2019, Arnette 2017 and Garmin's manual: the Khumbu's spring days, how often forecasts are right, hypothermia's stages and frostbite's times; fitted coefficients, how fast a dressed climber cools and how warm a tent is among them, and four questions for an expert ([Simulation](Simulation#built-so-far)) |

The format in full: [docs/conventions/knowledge-base.md](https://github.com/albalaeff/Everest-Game/blob/develop/docs/conventions/knowledge-base.md).

## Sources

The spec lists every source, grouped as medicine, statistics and seasons, route, weather and oxygen, prices and rules, co-op, and phone: [spec.md → Sources](https://github.com/albalaeff/Everest-Game/blob/develop/spec.md#sources).

Source: [spec.md → Realism and accuracy principles](https://github.com/albalaeff/Everest-Game/blob/develop/spec.md#realism-and-accuracy-principles).
