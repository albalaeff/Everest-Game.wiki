# Gameplay and controls

## Windows quick start

1. Download [Everest-Windows.zip](https://github.com/albalaeff/Everest-Game/releases/latest/download/Everest-Windows.zip) from the official GitHub release. Extract the ZIP and run `Everest.exe`.
2. Choose **Climb**, complete the climber questionnaire, review your pack, then choose **Set off**. There is no separate gear checklist.
3. Use a keyboard and mouse for climbing. A gamepad works in menus and can open Pause, but does not control the climb.

The current Godot Windows build is first-person and solo, focused on the Khumbu Icefall between Base Camp and Camp 1. The shared room server is retained for planned Godot co-op, which is not playable in this release.

> **Historical material below:** This earlier design and prototype record includes browser, 2D, phone and room instructions. Those versions are retired. For the current release, follow the Windows quick start above.

The game has three layers, as a real expedition does: planning in camp, moving on the slope, and deciding under pressure. The real six to eight weeks are compressed into about an hour. Waiting days are skipped, and summit day gets the most detail.

## The three layers

- **Strategy in camps.** The player plans rotations, watches sleep and food, checks gear, reads forecasts and works out oxygen. A leader does this for the whole group.
- **Climbing, seen from the side.** Between camps the player guides the climber along a 2D slope; on the Icefall, with `?3d`, they can climb it through the climber's own eyes too, in 3D, on the same mechanics ([In 3D](#in-3d)). Every mechanic mirrors a real action: re-clipping from one rope to the next so you're always attached, crossing a ladder over a crevasse, going up on a jumar, the rhythm of steps and breathing, swapping a bottle. The exact technique of each is still to be checked with an expert.
- **Survival decisions.** Choices without an obvious answer: go in a short window or wait for the next one, stand in the queue or turn around, help a stranger or rescue your own people. Their consequences often show hours later.

The game runs in real time, not in turns: the mountain, the weather and the crowd go on whether or not the player acts, and all players move at once. You can turn around at any stage. Symptoms, strong wind or a queue are all reasons to descend, and the debrief counts that as a correct decision, not a loss.

## Starting a climb

The game opens on the disclaimer. After [I understand] comes the main menu: Everest, Lhotse and Nuptse before dawn, seen from above Kala Patthar and drawn in code to true scale, with the South Col route drawing itself as the fixed rope's orange line from Base Camp to the summit, each camp at the knowledge base's altitude, while the night turns to dawn and headlamps climb the ridge ([#248](https://github.com/albalaeff/Everest-Game/issues/248)). Its choices are the start's ([#28](https://github.com/albalaeff/Everest-Game/issues/28)):

- **[Alone]** goes on with the climb saved on the device, from where the climber stood. **[Start over]**, there only when a climb is saved, begins anew at Base Camp, at 03:00. A new climb alone opens Your climber first, then the pack and the gear check, and so does [Alone] on a climb saved by a build from before it, which starts anew.
- **[Together: a new room]**, or a friend's code and **[Join]**, climbs in a room ([Co-op](Co-op#the-rooms-built-so-far)). A link with a code skips the choice.

The climb alone is saved on the device every ten seconds of play and when the tab is hidden, so a reload, or a visit tomorrow, finds the climber where it was, standing. It's a resume point: it only goes on, and can't replay a decision. Saves in camps come later ([#60](https://github.com/albalaeff/Everest-Game/issues/60)).

The climb is the Khumbu Icefall, from Base Camp to Camp 1 ([#26](https://github.com/albalaeff/Everest-Game/issues/26), [The route](The-Route#the-icefall-built-so-far)). Reaching Camp 1's tents opens the camp's notice, with Pemba's line and the debrief, how long the crossing took and how it went, and [Continue] closes it ([Training](Training#built-so-far)); a climber injured on the way and carried down ends the climb at Base Camp, evacuated ([Injury and rescue](#injury-and-rescue)). The camps' tents can be gone into ([In a tent](#in-a-tent)); the camp screen, and the way on to Camp 2, come later ([#53](https://github.com/albalaeff/Everest-Game/issues/53), [#54](https://github.com/albalaeff/Everest-Game/issues/54)).

### Your climber

Before every new climb alone, the guide asks who is climbing, as operators ask each client for their record ([#145](https://github.com/albalaeff/Everest-Game/issues/145)). The body then climbs as that person would ([Simulation](Simulation#built-so-far)).

- **The questions:** age, height and weight, as numbers, for an adult; sex, [Male], [Female] or [Prefer not to say], the default; training, six levels from "I avoid walking and exercise" to running, cycling or swimming over 3 hours a week; mountain experience, from none through treks to 5,000 m and alpine climbs to a 7,000 or an 8,000 m peak; AMS, or HAPE or HACE, before; and under "More about you", what doctors ask about before you go high: asthma, COPD, heart disease, sleep apnoea, diabetes, a heart attack or a stroke in the last 3 months.
- **The first time**, the questions open on the typical client's answers: 40 years, 175 cm, 75 kg, 1 to 3 hours of training a week, alpine climbs behind them. [Climb] sets off.
- **The next time**, the answers kept on the device open as a summary, with [Keep these answers] first and [Edit climber] second.
- **The guide** says what the answers mean in plain words, and changes as they do: fitter or less fit than most clients, the summits growing rarer with age, a novice slow on the ladders and ropes, Nepal's proposed 7,000 m peak, and each illness and condition, in the CDC's terms. No number of the model shows.
- **In a room**, the climbers keep the route's bodies until everyone starts together at Ready ([#78](https://github.com/albalaeff/Everest-Game/issues/78)), which applies each player's answers.

### The pack

After Your climber, the player packs at Base Camp ([#216](https://github.com/albalaeff/Everest-Game/pull/216)):

- **What goes in:** the jumar, a second ice tool, water, energy bars, oxygen, a first-aid kit and a rescue kit, each drawn on its tile as many times as it can be carried, packed in colour and left behind as ghosts, with why it matters, its weight, and a bar for the whole load. The first-aid kit, 0.4 kg, a tourniquet, a splint and dressings for one casualty, is in every pack; the rescue kit, 1.17 kg, a thin rope with its pulley and ascender and two ice screws, is in Base Camp's store for whoever takes it ([#241](https://github.com/albalaeff/Everest-Game/issues/241)). Under them, what is always carried, drawn too: the ice axe, crampons, the harness with two cowstails, the helmet and the headlamp.
- **It matters:** the pack's weight is on the body each step, so a heavier pack shortens the stride, and its gear is on the harness: no jumar climbs no rope, and a second tool is a second pick. The route's pack is the jumar, 2 L, two bars and the first-aid kit, 2.7 kg, so the climber still sets off with 10 kg, and no oxygen, as nobody breathes it in the Icefall.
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
- **Turning round.** The first push back the way the climber came turns them to face out of the screen, toward the player, standing; the next walks them back, side-on ([#235](https://github.com/albalaeff/Everest-Game/issues/235)). Only on their feet on the ground, and it changes no speed or slip.
- **Standing isn't safe everywhere.** Still on the front points, on a face or on blue ice steeper than 40°, the climber slips now and then; on the flat at a crevasse's lip or a wall's foot they don't ([#237](https://github.com/albalaeff/Everest-Game/issues/237)); resting on the rope that holds them there is safe. A ladder bouncing hard under someone else's steps slips them too.
- **Ladders** ([#256](https://github.com/albalaeff/Everest-Game/issues/256)). Down a wall's ladder is no faster than up it, 0.91 of the speed up, as firefighters measured, but tires less. One climber on a ladder at a time, as the Icefall Doctors ask: stepping onto a crossing someone is on draws a 1-in-10 chance that it creaks, slides off its lip at the end the second stepped from and falls, the ropes holding whoever is clipped. The coach says to wait at a ladder someone is on, and the debrief says why it fell.
- **Jolts.** Gusts cross the Icefall and lashed ladders twist, more often in the morning's warmth and in wind, each warned of first, 1 s of play for a gust and 0.75 s for a twist since the climb went twice as fast ([#278](https://github.com/albalaeff/Everest-Game/issues/278)): stand braced, or be held by the rope. Passing someone on their rope can jolt them.
- **The rope.** A clip takes the typical client 15 s of the mountain's time and a changeover half a minute; walking is as fast clipped as unclipped. Unclipped, a fall of about 7 m onto ice kills. A climber the rope holds hangs, and climbs back on the jumar, the first cowstail on the rope (E while hanging clips it on), up with W and over the lip ([#216](https://github.com/albalaeff/Everest-Game/pull/216)). At the foot of a wall's ladder, R and E clip onto the ladder's own rope, so change over there; climbed on the rope you came on, it stops you 2 m up, and a slip there drops you to its foot, no further. A slip past a rope's last anchor is held where you stood ([#305](https://github.com/albalaeff/Everest-Game/issues/305)).
- **Steps of ice**, 4.6, 5 and 6 m high since [#290](https://github.com/albalaeff/Everest-Game/issues/290). Click the ice above the head to swing a tool in: the left mouse button swings the left hand's, the right button the right hand's, and the other hand's pick stays in the ice, so on two tools the climber hangs on one while moving the other; a tap names no hand, and the tools take turns ([#344](https://github.com/albalaeff/Everest-Game/issues/344)). Where a pick bites soundly, the feet step up under it by themselves, 0.6 s after the swing, until it's 1.6 m above them, as a climber steps up under their tools, so a face is climbed on the buttons alone, left and right in turn; W pulls up further, until the pick is at the shoulder, to reach over a band of brittle ice ([#372](https://github.com/albalaeff/Everest-Game/issues/372)). Over-reached picks and picks in brittle ice bite poorly, lift nobody and slip far more. A second ice tool pays; on the axe alone it's slower and each swing can come off. From a lip, a click or a tap on the face below steps down onto it, the way out of a crevasse with no rope or no jumar too ([#216](https://github.com/albalaeff/Everest-Game/pull/216), [#217](https://github.com/albalaeff/Everest-Game/pull/217)).
- **Down a step on its rope.** Clipped to the fixed rope down a step, the climber stops at its edge instead of walking off it; S lowers them down the rope, as the fixed lines are rappelled, and W takes them back up ([#217](https://github.com/albalaeff/Everest-Game/pull/217)).
- **What the Icefall stages**, from the climb's seed: a serac that cracks as the climber comes near, so they can stop or back off, then tips over and shatters on the route; and a long ladder that creaks, so they can clip in, then breaks into its crevasse ([#209](https://github.com/albalaeff/Everest-Game/issues/209), [#229](https://github.com/albalaeff/Everest-Game/issues/229)). The ladder stays down until two climbers, one at either lip, hold F together to haul it back, about 5 s of play; one alone can't lift it ([#228](https://github.com/albalaeff/Everest-Game/issues/228)).
- **A partner's pull.** A partner at the lip above holds F ([Help] on a phone) to haul a hanging climber out, faster with the climber climbing too ([#209](https://github.com/albalaeff/Everest-Game/issues/209)). A slip off the middle of a ladder that stands can be hauled out from either end, the climber coming up there; up a wall, from the top ([#239](https://github.com/albalaeff/Everest-Game/issues/239)), if their rope reaches it. Off a step of ice the haul is from its lip, however far below it they hang ([#305](https://github.com/albalaeff/Everest-Game/issues/305)).
- **The weather and the cold** turn through the climb ([Weather and the cold](#weather-and-the-cold)), and a hard fall can injure ([Injury and rescue](#injury-and-rescue)).
- **The sun clock** beside the time counts down to the sun on the ice at 06:00, then shows it's on it, in red. The coach gives one tip at a time, and the debrief at Camp 1 says how the crossing went ([#194](https://github.com/albalaeff/Everest-Game/issues/194), [Training](Training#built-so-far)).

### Pemba

Alone, the player climbs the Icefall with Pemba, a Sherpa in a blue suit with a bigger pack; in a room, one Pemba guides the team ([#212](https://github.com/albalaeff/Everest-Game/issues/212), [#218](https://github.com/albalaeff/Everest-Game/issues/218)).

- He waits at Base Camp until the player sets off, then leads 3 to 6 m ahead, waits for the last of the team past the seracs, never under them, and goes behind a player who goes ahead; past a client who rests ahead of him for two mountain minutes, he goes on to lead again.
- He crosses each ladder first and holds its line from the far end, facing the crossing, braced with both hands on it, so it bounces half as hard, and changes over to a ladder's rope at its lip ([#239](https://github.com/albalaeff/Everest-Game/issues/239)).
- He hauls out a player hanging on the rope from as near as he can stand, the rope running through his hands, then rests with them on safe ground ([#239](https://github.com/albalaeff/Everest-Game/issues/239)), always from the ground, never on a ladder's rungs, and a climber hanging against a crevasse's wall at their own lip ([#256](https://github.com/albalaeff/Everest-Game/issues/256)); hauls one off a step of ice from its lip, and comes down to one who hangs low on it on a rope that goes no higher, to help them down to its foot ([#305](https://github.com/albalaeff/Everest-Game/issues/305)); backs off from a cracking serac; comes to a fallen ladder's lip to haul it back with the player; and calls a gust or a twist.
- He rescues a player hurt in a fall, alone: treats them, gets them out of a crevasse on his rescue kit and carries them down across the ladders to Base Camp ([Injury and rescue](#injury-and-rescue)).
- He talks in a bubble over his head, or at the screen's edge pointing to him while he's off it: warnings at once, what he does, a line for each part of the route, facts and stories, and a joke now and then, 105 lines in English and Russian. While he works, going to a client on the rope, hauling, raising a ladder or backing off from a hazard, he says what he does and saves his breath: the stories wait for after ([#244](https://github.com/albalaeff/Everest-Game/issues/244)). He says the weather as it comes: cloud, snow, wind, and a storm at once, "a tent, or down" ([#272](https://github.com/albalaeff/Everest-Game/issues/272)). He sees the mountain as a Sherpa does: Chomolungma and Miyolangsangma, the puja and the juniper smoke before the Icefall, 30 to 40 crossings a season, the family at home, bistari and jam jam. He knows its years, 1953, 1996, 2012, 2014 and 2015, and the Sherpas' records, every number from the knowledge base. The climb's seed picks which line comes first and which facts and stories he tells, so two climbs don't sound alike.
- The camp's notice opens with his line, and the debrief names him when he pulled the player out. His live voice, a Claude model writing his lines through the API, is postponed ([#224](https://github.com/albalaeff/Everest-Game/issues/224)).

### Injury and rescue

A hard landing hurts, and the casualty is rescued, by Pemba or by a player with the kits ([#241](https://github.com/albalaeff/Everest-Game/issues/241)).

- **How they land decides.** Only an unroped fall counts: a rope that holds the fall hurts nobody. From 5 m/s a landing can sprain, from 7.7 break a bone, from 9.9 break it through the skin, which bleeds; 12 m/s kills, as before. One draw says how they came down: now and then unhurt, 6 in 10 at the slowest and 1 in 20 just short of lethal, mostly a leg feet first, an arm against a face. Off a step, a ladder, a slide over a lip or into a crevasse.
- **Hurt.** A sprain limps at half the pace, three quarters once wrapped. A fracture ends the climb: the climber sits where they came to rest and can't walk, and a broken arm holds no rope.
- **One key rescues.** F, [Help] on a phone, held, does the next thing a rescuer would where they stand: the tourniquet where it bleeds, then the splint or a sprain's wrap; the casualty onto their back; at a crevasse's edge two ice screws and the rope down, S down it and W back up; from its anchor, the haul, 3 m of rope for each metre. The coach says each step, and to clip in at the edge first. One long hold never undoes itself: let go and hold again.
- **Pemba** goes to the player, treats them, gets them out and carries them to Base Camp, saying what his hands do. Alone, the game runs three times as fast while the player lies waiting and while they're hauled, six times while they're carried ([#278](https://github.com/albalaeff/Everest-Game/issues/278)): out of the first crevasse, about a minute of play.
- **The ending:** "Evacuated to Base Camp", with the injuries and the hour in the debrief. A casualty beyond a broken ladder waits for a choice ([#262](https://github.com/albalaeff/Everest-Game/issues/262)): today Pemba treats them, hauls them out on his side and waits.

### Weather and the cold

The weather turns through the days from the climb's seed, and the cold harms and kills a climber caught out in it ([#272](https://github.com/albalaeff/Everest-Game/issues/272)).

- **The sky** turns over 40 minutes of the mountain's time, about 33 s of play: clear, cloud, snow, a strong wind, or a storm, snow in a gale with the far ridges gone. Mornings are clear, cloud builds by 09–12 and snow comes from 12–15 on a bad day; bad days come in spells, about four in ten. The first day of every climb is fine and clear from midnight to midnight, so the player first sees the mountain at its most beautiful; fog, snow and storms come from the second day ([#369](https://github.com/albalaeff/Everest-Game/issues/369)). The hazards and the jolts read the weather of the hour.
- **Two forecasts**, which can be wrong, more so the further ahead: the radio's [Forecast?], Base Camp's forecaster's three days, a day a line with how sure they are; and the messenger's weather, the general model's three days in six hours, a day at a time, back after five minutes of sky, wrong more often, storms most ([The devices](#the-devices)). Choosing the day and the hour to set off by them comes with [#273](https://github.com/albalaeff/Everest-Game/issues/273).
- **The cold** is the wind chill where the climber stands. In a wind colder than their clothes keep out the body cools: clumsy and slower, then stopped, then unconscious, then dead of hypothermia. Shivering rewarms them out of the cold while it's mild; a tent warms from any cold. The face and the fingers go numb, then frostnipped, which thaws, then frostbitten, which stays. Check yourself and the tent say it in symptoms, never a temperature, and the debrief names frostbite and a death from the cold.

## In a tent

The camps' tents are expedition domes at their real size, 2.64 m long and 1.23 m high, two at Base Camp and two at Camp 1 ([#258](https://github.com/albalaeff/Everest-Game/issues/258)).

- **The way in.** At a tent's door [Enter the tent] shows over it; it, or T, takes the climber in, down on hands and knees, and the tent opens cut through from end to end, with the person in it and a panel; out the same way. Nobody with a bone broken, or with a casualty on their back, goes in. In 3D it's through the climber's eyes, 4.4 s in and 3.8 s out: a step to the door, the zip run down, the door swung back, the crawl, the turn, and they sit in the middle facing the door, the panel over the picture ([#314](https://github.com/albalaeff/Everest-Game/issues/314)).
- **The panel**, in pictures and few words ([#264](https://github.com/albalaeff/Everest-Game/issues/264)): where and when, and how the climber feels; the water, the gas, the meals, the bars and the oxygen, drawn as the pack draws them; and the chores, [Melt], [Cook], [Nap], [Sleep] and [Play], each with what it takes and gives, what it lacks crossed out, and a ring of progress with its stop. [Drink], [Eat], [Pack] and [Leave] beside them, and [Devices] opens the devices' card over the tent ([#271](https://github.com/albalaeff/Everest-Game/issues/271)).
- **What things cost.** A litre of snow melted takes 12 minutes and 38 g of gas; a meal 15 minutes, 10 g and 0.4 L, for 600 kcal. Base Camp's kitchen never runs out; Camp 1 has 454 g of gas and six meals, and its water is melted. A nap is an hour, a sleep lasts to the alarm at 02:00, and an hour's sleep takes back 3 hours awake: alone the clock skips at once, in a room once every player sleeps. The guitar, at Base Camp only, passes the time.
- **The person** melts snow, cooks, eats, drinks, plays the guitar, reaches into the pack, lies down and wakes with a stretch, every act drawn ([Graphics, sound and interface](Graphics-Sound-Interface#built-so-far)). Not in yet: the cold in a tent, the stove's fumes as a danger, tent-mates and Pemba inside.

## The devices

Every climber carries what real Everest teams carry, from open sources: a handheld radio, a GPS watch, a pocket weather meter and a satellite tracker ([#260](https://github.com/albalaeff/Everest-Game/issues/260)). One card, [Devices] or G, opens at the device used last, [Radio] or Q at the radio; the arrows go between devices and through their buttons. The device on the card is in the climber's hand, on the slope as they walk and in the tent, and a teammate sees it ([#271](https://github.com/albalaeff/Everest-Game/issues/271)). Each is drawn as one real model and works as that model does, its buttons pressed on the picture; a press lights its screen for a few seconds ([#284](https://github.com/albalaeff/Everest-Game/issues/284)). In 3D the same keys take the device out into the gloved hand, held up in front of the eyes, its own screen live on its glass and its buttons pressed with the mouse where the model's are; the card beside it keeps its tabs and the radio's lines ([#326](https://github.com/albalaeff/Everest-Game/issues/326)).

- **The radio**, after a Motorola DP4801e: push-to-talk on its side, and six ready phrases, Radio check, Report position, Conditions?, Forecast?, Route ahead? and I need help. Its LCD reads channel 1 BASE; its light is green while it sends and blinks green while it hears a call. Base Camp answers from what the mountain is doing: the position logged with its time, the weather and its station's temperature, the hour the sun reaches the ice, a ladder that's down, its forecast. From a crevasse: static.
- **The GPS watch**, after a Garmin fēnix 7: ▲ ▼ turn its pages, the altitude, the route's profile with the track, the arrival and the time; LIGHT lights it, BACK goes to the first page, START pauses the activity, and paused it records no time, distance or track. It gives the part of the route, the distance done and left, the metres still to climb, and the arrival at Camp 1 at the pace so far against the sun's hour. Under the ice it keeps its last fix.
- **The weather meter**, after a Kestrel 2500: one number at a time, each screen's name flashing first, ◄ ► stepping through the wind now, its strongest and its average, the air to a tenth of a degree and the wind chill, with Canada's risk of frostbite, red once bare skin freezes within half an hour. ◐ lights it; held 3 s, it switches off and starts afresh, as a Kestrel has no reset.
- **The messenger**, after a Garmin inReach Mini 2: off at the start; a menu of tracking, check-in and weather, then the forecast a day at a time, ▲ ▼ on its left, OK and back on its right. Tracking sends a point every 10 minutes under the sky; the SOS, under a red cap, is held 3 seconds while the screen counts down. An SOS reaches Base Camp, and nobody sets out from there yet.

## Controls

| Action | On a PC | On a phone |
| --- | --- | --- |
| Walk along the slope | A / D | Joystick left, right |
| Turn to face you, then walk back | The key back the way you came: once to turn, again to walk | The joystick pushed back: once to turn, again to walk |
| Up and down ladders and ropes | W / S | Joystick up, down |
| Pace: rest step or faster | Hold C / hold Shift | Joystick: a small push is the rest step, the outer ring is faster |
| Clip a cowstail onto the next rope | E (first cowstail), R (second) | [Clip 1], [Clip 2] |
| Slide the jumar along the fixed rope | Hold Space | Hold [Jumar] |
| Lower down a step on its fixed rope, clipped at its edge | S | Joystick down |
| Help, where you stand: pull out a partner hanging on the rope, haul a fallen ladder back with a teammate, first aid for one who's hurt and take them on your back, a rope down to one who lies in a crevasse and the haul back out | Hold F | Hold [Help] |
| Ice tools on a step of ice; a step down from a lip; the ice axe stops a slide | Click the ice above the head: a pick, the left button the left hand's tool and the right button the right hand's. Click the face below a lip: step down onto it. In a slide, click just above the climber | Tap the ice above the head; tap the face below a lip; in a slide, tap just above the climber |
| Oxygen flow | + / − | [O2 +], [O2 −] |
| Check yourself: symptoms, pulse oximeter, fingers | Tab, or its button | [Check yourself] |
| Radio: Base Camp's ready phrases | Q, or its button | [Radio] |
| Devices: the radio, the GPS watch, the weather meter, the satellite messenger | G, or its button | [Devices] |
| The pack: drink, eat; in a camp, leave or take an item | I, or its button | [Inventory] |
| Go into a tent, at its door in camp, and out of it | T, or its button | [Tent], or the button over the tent |
| See more or less of the slope: 10, 20, 50 or 100 m on the screen | Mouse wheel, Z / X | [-], [+] |

- **No Ctrl.** Ctrl+W closes the browser tab and a web page can't stop it, so next to W one slip would close the game. Ctrl and the wheel stay the browser's zoom.
- **A gamepad** plays the same actions: the left stick is the joystick, the triggers use the ice axe and crampons just ahead of the climber, the d-pad's ↑ and ↓ turn the oxygen, and its ← and → the zoom; LB helps, as F does ([#209](https://github.com/albalaeff/Everest-Game/issues/209)); the left stick pressed in opens the devices ([#260](https://github.com/albalaeff/Everest-Game/issues/260)).
- **The zoom** is the player's own, not the expedition's: every climb starts on the last level chosen on the device, 20 m at first, and the room and replays never hear it. The wheel moves a level a notch, at most one every quarter of a second, so a trackpad's swipe doesn't run to the end ([#142](https://github.com/albalaeff/Everest-Game/issues/142)).
- **Stopping a slide** takes the ice axe at once: in its first second or so, while the climber is still on the ground ([Simulation](Simulation#built-so-far)).
- **Nothing depends on reaction speed**, so a player on a phone is as strong a teammate as one on a PC.

You can try the controls in the [latest build](https://albalaeff.github.io/Everest-Game/): the page names every action the game receives.

### In 3D

`?3d` in the address, on the live site or the machine, plays the climb alone on the Icefall in first person ([#311](https://github.com/albalaeff/Everest-Game/issues/311), [Graphics, sound and interface](Graphics-Sound-Interface#built-so-far)); `?3d&god` adds the god mode and its flight over the level ([Technical architecture](Technical-Architecture#god-mode)). The simulation hears the same actions as in 2D, so the climb, the body, the hazards and Pemba are the same. Since 29 November 2026 it is the game albalaeff is making, for a PC; there's no phone version for now ([#341](https://github.com/albalaeff/Everest-Game/issues/341)).

| Action | On a PC |
| --- | --- |
| Look round | Click the picture, then the mouse turns the head; Esc lets the mouse go |
| See your own body | Look down |
| Walk anywhere on the glacier | W forward the way you look, S back, A and D to the sides: along the route, onto a ladder and up it, and off the trail as far as the towers, the walls, the tents, a drop and, clipped, a cowstail's reach let you |
| Ice tools on a face of ice | The left button swings the left hand's tool and the right button the right hand's, into the ice where you look, as high as you look; looking down at the boots, the crampons |
| Into a tent and out | T at its door, or the button over the door once you turn to it |
| A device in the hand | G, Q or [Devices]; its buttons are clicked on the model |
| Everything else: clips, the jumar, help, oxygen, the pack | The 2D game's keys |

- **Off the trail** ([#338](https://github.com/albalaeff/Everest-Game/issues/338)) the snow is untrodden: a boot sinks deeper and the walk slows, a twentieth in the night's frost and a quarter at the snow's softest, while the trail's packed middle keeps the pace the route's hours are fitted to ([#357](https://github.com/albalaeff/Everest-Game/issues/357), [Simulation](Simulation#built-so-far)). No ladder, face, rope down a face, tent door or haul takes a climber from off the trail; a step onto a ladder, a face or a rope eases them back onto it. Where they stand across the glacier is the physics', so a replay and a save keep it.
- **On a face**, W climbs on over its lip when the flat top is all that's ahead ([#347](https://github.com/albalaeff/Everest-Game/pull/347)); until the coach has seen a face climbed once, a ring on the ice shows where the next pick goes ([Training](Training#built-so-far)).
- **The head's turn is the player's own**, as the zoom is: no action, replay or room hears it. It follows the mouse smoothly and turns no further than 1.9 rad from the body, which turns after it on the feet ([#348](https://github.com/albalaeff/Everest-Game/issues/348)).
- **Not yet:** the rescue in first person ([#316](https://github.com/albalaeff/Everest-Game/issues/316)), the coach's words for 3D's controls ([#320](https://github.com/albalaeff/Everest-Game/issues/320)), and rooms in 3D ([#340](https://github.com/albalaeff/Everest-Game/issues/340)). A phone's controls were dropped with the phone version ([#318](https://github.com/albalaeff/Everest-Game/issues/318)).

## How long it takes

| Stage of one expedition | Play time, min |
| --- | --- |
| Preparation: tour, gear, trek to Base Camp | 15 |
| First rotation: Icefall, Camp 1 | 20 |
| Second and third rotations: Camp 2, Lhotse Face | 30 |
| Waiting for a window and climbing to the South Col | 20 |
| Summit push and descent | 30 |
| Expedition debrief | 15 |

spec.md now gives the whole expedition about an hour without training, since the climb went twice as fast ([#278](https://github.com/albalaeff/Everest-Game/issues/278)), and training another half hour; the stages' minutes in its table are still the first plan's. The game saves only in camps, so a decision on the route can't be replayed.

## The game's scale

Two ratios set the mountain's clock and the route ([#116](https://github.com/albalaeff/Everest-Game/issues/116), [#167](https://github.com/albalaeff/Everest-Game/issues/167), [#278](https://github.com/albalaeff/Everest-Game/issues/278)):

- **The clock**, 1:72 since albalaeff found the game too slow; it was 1:36. An hour on the mountain passes in 50 seconds of play, on every section, and every player in co-op shares it. Nights, rest days and waits for a window are skipped from camp.
- **The route**, 1:12. Each section is drawn at a twelfth of its real length and height, so its steepness is real. The climber, the ladders, the crevasses and the seracs are life-size.
- **The walk.** The climber goes six times as fast over the drawn ground as in life, at a walker's pace on the screen: going up is still slower than the flat, and the stride grows with the speed, so the steps keep their cadence. So a section takes its real hours on the mountain's clock, and the body tires, thirsts and sickens by them: a steady crossing of the Icefall, 280 m drawn, takes the typical client about 4.8 hours, about 4 minutes of play, waiting their turn at a ladder someone is on ([#197](https://github.com/albalaeff/Everest-Game/issues/197), [#256](https://github.com/albalaeff/Everest-Game/issues/256)). Falls, the hazards' knock and the reach of an arm or a cowstail stay at life size: a slip or a step off an edge sets off at the walk's speed in life, not the sped-up one.
- **The altimeter** reads the section's real altitude at the point reached, plus the drawn ground's own ups and downs at life size: a 10 m fall into a crevasse reads 10 m, not 120.

The clock's ratio is fitted to the longest summit day in the knowledge base: 12 hours from the South Col to the summit, in the queue of 20 May 2026, plays in 10 minutes, within the 10–15 the push is given, and the whole climb takes about an hour once camp skips the waits. The warnings keep their mountain seconds, so the player has half as long on screen to react as at 1:36: a gust's 1 s of play, a twist's 0.75 s. Standing still costs time on the clock: a clip itself takes the typical client 15 s of the mountain's time, and a changeover half a minute ([#197](https://github.com/albalaeff/Everest-Game/issues/197)). The clock and the altimeter show at the top of the screen, beside the oxygen bottle's gauge ([#25](https://github.com/albalaeff/Everest-Game/issues/25), [Graphics, sound and interface](Graphics-Sound-Interface#built-so-far)).

Source: [spec.md → Gameplay](https://github.com/albalaeff/Everest-Game/blob/main/spec.md#gameplay).
