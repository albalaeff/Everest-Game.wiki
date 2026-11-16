# Gameplay and controls

The game has three layers, as a real expedition does: planning in camp, moving on the slope, and deciding under pressure. The real six to eight weeks are compressed into about two hours. Waiting days are skipped, and summit day gets the most detail.

## The three layers

- **Strategy in camps.** The player plans rotations, watches sleep and food, checks gear, reads forecasts and works out oxygen. A leader does this for the whole group.
- **Climbing, seen from the side.** Between camps the player guides the climber along a 2D slope. Every mechanic mirrors a real action: re-clipping from one rope to the next so you're always attached, crossing a ladder over a crevasse, going up on a jumar, the rhythm of steps and breathing, swapping a bottle. The exact technique of each is still to be checked with an expert.
- **Survival decisions.** Choices without an obvious answer: go in a short window or wait for the next one, stand in the queue or turn around, help a stranger or rescue your own people. Their consequences often show hours later.

The game runs in real time, not in turns: the mountain, the weather and the crowd go on whether or not the player acts, and all players move at once. You can turn around at any stage. Symptoms, strong wind or a queue are all reasons to descend, and the debrief counts that as a correct decision, not a loss.

## Starting a climb

The game opens on the disclaimer. After [I understand] comes the start ([#28](https://github.com/albalaeff/Everest-Game/issues/28)):

- **[Alone]** goes on with the climb saved on the device, from where the climber stood. **[Start over]**, there only when a climb is saved, begins anew at Base Camp, at 03:00. A new climb alone opens Your climber first, then the pack and the gear check, and so does [Alone] on a climb saved by a build from before it, which starts anew.
- **[Together: a new room]**, or a friend's code and **[Join]**, climbs in a room ([Co-op](Co-op#the-rooms-built-so-far)). A link with a code skips the choice.

The climb alone is saved on the device every ten seconds of play and when the tab is hidden, so a reload, or a visit tomorrow, finds the climber where it was, standing. It's a resume point: it only goes on, and can't replay a decision. Saves in camps come later ([#60](https://github.com/albalaeff/Everest-Game/issues/60)).

The climb is the Khumbu Icefall, from Base Camp to Camp 1 ([#26](https://github.com/albalaeff/Everest-Game/issues/26), [The route](The-Route#the-icefall-built-so-far)). Reaching Camp 1's tents opens the camp's notice, with Pemba's line and the debrief, how long the crossing took and how it went, and [Continue] closes it ([Training](Training#built-so-far)); the camp screen, and the way on to Camp 2, come later ([#53](https://github.com/albalaeff/Everest-Game/issues/53), [#54](https://github.com/albalaeff/Everest-Game/issues/54)).

### Your climber

Before every new climb alone, the guide asks who is climbing, as operators ask each client for their record ([#145](https://github.com/albalaeff/Everest-Game/issues/145)). The body then climbs as that person would ([Simulation](Simulation#built-so-far)).

- **The questions:** age, height and weight, as numbers, for an adult; sex, [Male], [Female] or [Prefer not to say], the default; training, six levels from "I avoid walking and exercise" to running, cycling or swimming over 3 hours a week; mountain experience, from none through treks to 5,000 m and alpine climbs to a 7,000 or an 8,000 m peak; AMS, or HAPE or HACE, before; and under "More about you", what doctors ask about before you go high: asthma, COPD, heart disease, sleep apnoea, diabetes, a heart attack or a stroke in the last 3 months.
- **The first time**, the questions open on the typical client's answers: 40 years, 175 cm, 75 kg, 1 to 3 hours of training a week, alpine climbs behind them. [Climb] sets off.
- **The next time**, the answers kept on the device open as a summary, with [Keep these answers] first and [Edit climber] second.
- **The guide** says what the answers mean in plain words, and changes as they do: fitter or less fit than most clients, the summits growing rarer with age, a novice slow on the ladders and ropes, Nepal's proposed 7,000 m peak, and each illness and condition, in the CDC's terms. No number of the model shows.
- **In a room**, the climbers keep the route's bodies until everyone starts together at Ready ([#78](https://github.com/albalaeff/Everest-Game/issues/78)), which applies each player's answers.

### The pack

After Your climber, the player packs at Base Camp ([#216](https://github.com/albalaeff/Everest-Game/pull/216)):

- **What goes in:** the jumar, a second ice tool, water, energy bars and oxygen, each drawn on its tile as many times as it can be carried, packed in colour and left behind as ghosts, with why it matters, its weight, and a bar for the whole load. Under them, what is always carried, drawn too: the ice axe, crampons, the harness with two cowstails, the helmet and the headlamp.
- **It matters:** the pack's weight is on the body each step, so a heavier pack shortens the stride, and its gear is on the harness: no jumar climbs no rope, and a second tool is a second pick. The route's pack is the jumar, 2 L and two bars, 2.3 kg, so the climber still sets off with 10 kg, and no oxygen, as nobody breathes it in the Icefall.
- **On the climb**, I or [Inventory] opens the same pack: [Drink] and [Eat] anywhere; in a camp, [−] and [+] leave an item in its store or take one. Base Camp's store never runs out; Camp 1 has its water and whatever was left there.

### The gear check

Then the gear check: the crampons, the headlamp's batteries and the water, each with why it matters, marked as the game's model, not instructions ([#196](https://github.com/albalaeff/Everest-Game/issues/196)). A skipped check catches up on the route:

- a crampon not checked comes loose on a ladder after an hour on the move: kneel on the ground and click or tap just below the feet to refit it;
- a headlamp not checked dies at 04:00, and until first light the climber slips more and throws no light;
- water not checked leaves them a litre short from the start.

The coach warns of each, and the debrief lists the checks skipped and traces a fall on a loose crampon back to one.

## On the Icefall

The crossing is where the rope earns its place, as albalaeff asked: the dangers are real, and the player sees them coming ([#190](https://github.com/albalaeff/Everest-Game/issues/190), [#208](https://github.com/albalaeff/Everest-Game/issues/208), [#197](https://github.com/albalaeff/Everest-Game/issues/197)).

- **Paces.** Careful (hold C), steady, or faster (hold Shift). The stride grows with the speed, and careful steps keep the boots low and the eyes on the feet ([#222](https://github.com/albalaeff/Everest-Game/issues/222)).
- **Slips** come by chance on blue ice, ladders and steep snow: more on steeper ice and a bouncing ladder, a quarter as likely holding C and about three times as likely holding Shift. No bar shows it: the climber wobbles more the riskier the steps.
- **Standing isn't safe everywhere.** Still on the front points, on a face or on blue ice steeper than 40°, the climber slips now and then; resting on the rope that holds them there is safe. A ladder bouncing hard under someone else's steps slips them too.
- **Jolts.** Gusts cross the Icefall and lashed ladders twist, more often in the morning's warmth and in wind, each warned of first, 2 s of play for a gust and 1.5 s for a twist: stand braced, or be held by the rope. Passing someone on their rope can jolt them.
- **The rope.** A clip takes the typical client 15 s of the mountain's time and a changeover half a minute; walking is as fast clipped as unclipped. Unclipped, a fall of about 7 m onto ice kills. A climber the rope holds hangs, and climbs back on the jumar, the first cowstail on the rope (E while hanging clips it on), up with W and over the lip ([#216](https://github.com/albalaeff/Everest-Game/pull/216)).
- **Steps of ice.** Click the ice above the head to swing a pick in, hold W to walk the feet up until the pick is at the shoulder, then swing the next. Over-reached picks and picks in brittle ice bite poorly and slip far more. A second ice tool pays; on the axe alone it's slower and each swing can come off. From a lip, a right-click or a tap on the face below steps down onto it, the way out of a crevasse with no rope or no jumar too ([#216](https://github.com/albalaeff/Everest-Game/pull/216), [#217](https://github.com/albalaeff/Everest-Game/pull/217)).
- **Down a step on its rope.** Clipped to the fixed rope down a step, the climber stops at its edge instead of walking off it; S lowers them down the rope, as the fixed lines are rappelled, and W takes them back up ([#217](https://github.com/albalaeff/Everest-Game/pull/217)).
- **What the Icefall stages**, from the climb's seed: a serac that cracks as the climber comes near, so they can stop or back off, then tips over and shatters on the route; and a long ladder that creaks, so they can clip in, then breaks into its crevasse ([#209](https://github.com/albalaeff/Everest-Game/issues/209), [#229](https://github.com/albalaeff/Everest-Game/issues/229)). The ladder stays down until two climbers, one at either lip, hold F together to haul it back, about 10 s of play; one alone can't lift it ([#228](https://github.com/albalaeff/Everest-Game/issues/228)).
- **A partner's pull.** A partner at the lip above holds F ([Pull out] on a phone) to haul a hanging climber out, faster with the climber climbing too ([#209](https://github.com/albalaeff/Everest-Game/issues/209)).
- **The sun clock** beside the time counts down to the sun on the ice at 06:00, then shows it's on it, in red. The coach gives one tip at a time, and the debrief at Camp 1 says how the crossing went ([#194](https://github.com/albalaeff/Everest-Game/issues/194), [Training](Training#built-so-far)).

### Pemba

Alone, the player climbs the Icefall with Pemba, a Sherpa in a blue suit with a bigger pack; in a room, one Pemba guides the team ([#212](https://github.com/albalaeff/Everest-Game/issues/212), [#218](https://github.com/albalaeff/Everest-Game/issues/218)).

- He waits at Base Camp until the player sets off, then leads 3 to 6 m ahead, waits for the last of the team past the seracs, never under them, and goes behind a player who goes ahead; past a client who rests ahead of him for two mountain minutes, he goes on to lead again.
- He crosses each ladder first and holds its line from the far end, so it bounces half as hard, and changes over to a ladder's rope at its lip.
- He hauls out a player hanging on the rope, then rests with them on safe ground; backs off from a cracking serac; comes to a fallen ladder's lip to haul it back with the player; and calls a gust or a twist.
- He talks in a bubble over his head, or at the screen's edge pointing to him while he's off it: warnings at once, what he does, a line for each part of the route, facts and stories, and a joke now and then, 105 lines in English and Russian. He sees the mountain as a Sherpa does: Chomolungma and Miyolangsangma, the puja and the juniper smoke before the Icefall, 30 to 40 crossings a season, the family at home, bistari and jam jam. He knows its years, 1953, 1996, 2012, 2014 and 2015, and the Sherpas' records, every number from the knowledge base. The climb's seed picks which line comes first and which facts and stories he tells, so two climbs don't sound alike.
- The camp's notice opens with his line, and the debrief names him when he pulled the player out. His live voice, a Claude model writing his lines through the API, is postponed ([#224](https://github.com/albalaeff/Everest-Game/issues/224)).

## Controls

| Action | On a PC | On a phone |
| --- | --- | --- |
| Walk along the slope | A / D | Joystick left, right |
| Up and down ladders and ropes | W / S | Joystick up, down |
| Pace: rest step or faster | Hold C / hold Shift | Joystick: a small push is the rest step, the outer ring is faster |
| Clip a cowstail onto the next rope | E (first cowstail), R (second) | [Clip 1], [Clip 2] |
| Slide the jumar along the fixed rope | Hold Space | Hold [Jumar] |
| Lower down a step on its fixed rope, clipped at its edge | S | Joystick down |
| Pull out a partner hanging on the rope, or haul a fallen ladder back with a teammate | Hold F | Hold [Pull out] |
| Ice tools on a step of ice; a step down from a lip; the ice axe stops a slide | Click the ice above the head: a pick. Right-click the face below a lip: step down onto it. In a slide, click just above the climber | Tap the ice above the head; tap the face below a lip; in a slide, tap just above the climber |
| Oxygen flow | + / − | [O2 +], [O2 −] |
| Check yourself: symptoms, pulse oximeter, fingers | Tab, or its button | [Check yourself] |
| Radio: the guide, Base Camp, your group | Q, or its button | [Radio] |
| The pack: drink, eat; in a camp, leave or take an item | I, or its button | [Inventory] |
| Set up a tent, in camp | T, or its button | [Set up tent] |
| See more or less of the slope: 10, 20, 50 or 100 m on the screen | Mouse wheel, Z / X | [-], [+] |

- **No Ctrl.** Ctrl+W closes the browser tab and a web page can't stop it, so next to W one slip would close the game. Ctrl and the wheel stay the browser's zoom.
- **A gamepad** plays the same actions: the left stick is the joystick, the triggers use the ice axe and crampons just ahead of the climber, the d-pad's ↑ and ↓ turn the oxygen, and its ← and → the zoom; LB pulls a partner out ([#209](https://github.com/albalaeff/Everest-Game/issues/209)).
- **The zoom** is the player's own, not the expedition's: every climb starts on the last level chosen on the device, 20 m at first, and the room and replays never hear it. The wheel moves a level a notch, at most one every quarter of a second, so a trackpad's swipe doesn't run to the end ([#142](https://github.com/albalaeff/Everest-Game/issues/142)).
- **Stopping a slide** takes the ice axe at once: in its first second or so, while the climber is still on the ground ([Simulation](Simulation#built-so-far)).
- **Nothing depends on reaction speed**, so a player on a phone is as strong a teammate as one on a PC.

You can try the controls in the [latest build](https://albalaeff.github.io/Everest-Game/): the page names every action the game receives.

## How long it takes

| Stage of one expedition | Play time, min |
| --- | --- |
| Preparation: tour, gear, trek to Base Camp | 15 |
| First rotation: Icefall, Camp 1 | 20 |
| Second and third rotations: Camp 2, Lhotse Face | 30 |
| Waiting for a window and climbing to the South Col | 20 |
| Summit push and descent | 30 |
| Expedition debrief | 15 |

That's about 2 hours without training, and training adds another 0.5–1 hour. The game saves only in camps, so a decision on the route can't be replayed.

## The game's scale

Two ratios set the mountain's clock and the route ([#116](https://github.com/albalaeff/Everest-Game/issues/116), [#167](https://github.com/albalaeff/Everest-Game/issues/167)):

- **The clock**, 1:36. An hour on the mountain passes in 100 seconds of play, on every section, and every player in co-op shares it. Nights, rest days and waits for a window are skipped from camp.
- **The route**, 1:12. Each section is drawn at a twelfth of its real length and height, so its steepness is real. The climber, the ladders, the crevasses and the seracs are life-size.
- **The walk.** The climber goes three times as fast over the drawn ground as in life, as albalaeff chose, an ordinary person sped up, not a superhero: going up is still slower than the flat. So a section takes its real hours on the mountain's clock, and the body tires, thirsts and sickens by them: a steady crossing of the Icefall, 280 m drawn, takes the typical client about 4.2 hours, 7 minutes of play ([#197](https://github.com/albalaeff/Everest-Game/issues/197)). Falls, the hazards' knock and the reach of an arm or a cowstail stay at life size.
- **The altimeter** reads the section's real altitude at the point reached, plus the drawn ground's own ups and downs at life size: a 10 m fall into a crevasse reads 10 m, not 120.

The clock's ratio is fitted to the longest summit day in the knowledge base: 12 hours from the South Col to the summit, in the queue of 20 May 2026, plays in 20 minutes, within the 20–30 the push is given, and the whole climb takes about two hours once camp skips the waits. Standing still costs three times as much of the clock as it did: a clip itself takes the typical client 15 s of the mountain's time, and a changeover half a minute ([#197](https://github.com/albalaeff/Everest-Game/issues/197)). The clock and the altimeter show at the top of the screen, beside the oxygen bottle's gauge ([#25](https://github.com/albalaeff/Everest-Game/issues/25), [Graphics, sound and interface](Graphics-Sound-Interface#built-so-far)).

Source: [spec.md → Gameplay](https://github.com/albalaeff/Everest-Game/blob/develop/spec.md#gameplay).
