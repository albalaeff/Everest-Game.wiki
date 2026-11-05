# Gameplay and controls

The game has three layers, as a real expedition does: planning in camp, moving on the slope, and deciding under pressure. The real six to eight weeks are compressed into 5–7 hours. Waiting days are skipped, and summit day gets the most detail.

## The three layers

- **Strategy in camps.** The player plans rotations, watches sleep and food, checks gear, reads forecasts and works out oxygen. A leader does this for the whole group.
- **Climbing, seen from the side.** Between camps the player guides the climber along a 2D slope. Every mechanic mirrors a real action: re-clipping from one rope to the next so you're always attached, crossing a ladder over a crevasse, going up on a jumar, the rhythm of steps and breathing, swapping a bottle. The exact technique of each is still to be checked with an expert.
- **Survival decisions.** Choices without an obvious answer: go in a short window or wait for the next one, stand in the queue or turn around, help a stranger or rescue your own people. Their consequences often show hours later.

The game runs in real time, not in turns: the mountain, the weather and the crowd go on whether or not the player acts, and all players move at once. You can turn around at any stage. Symptoms, strong wind or a queue are all reasons to descend, and the debrief counts that as a correct decision, not a loss.

## Starting a climb

The game opens on the disclaimer. After [I understand] comes the start ([#28](https://github.com/albalaeff/Everest-Game/issues/28)):

- **[Alone]** goes on with the climb saved on the device, from where the climber stood. **[Start over]**, there only when a climb is saved, begins anew at Base Camp, at 03:00.
- **[Together: a new room]**, or a friend's code and **[Join]**, climbs in a room ([Co-op](Co-op#the-rooms-built-so-far)). A link with a code skips the choice.

The climb alone is saved on the device every ten seconds of play and when the tab is hidden, so a reload, or a visit tomorrow, finds the climber where it was, standing. It's a resume point: it only goes on, and can't replay a decision. Saves in camps come later ([#60](https://github.com/albalaeff/Everest-Game/issues/60)).

The climb is the Khumbu Icefall, from Base Camp to Camp 1 ([#26](https://github.com/albalaeff/Everest-Game/issues/26), [The route](The-Route#the-icefall-built-so-far)). Reaching Camp 1's tents shows how long it took, and [Continue] closes the notice; the camp screen, and the way on to Camp 2, come later ([#53](https://github.com/albalaeff/Everest-Game/issues/53), [#54](https://github.com/albalaeff/Everest-Game/issues/54)).

## Controls

| Action | On a PC | On a phone |
| --- | --- | --- |
| Walk along the slope | A / D | Joystick left, right |
| Up and down ladders and ropes | W / S | Joystick up, down |
| Pace: rest step or faster | Hold C / hold Shift | Joystick: a small push is the rest step, the outer ring is faster |
| Clip a cowstail onto the next rope | E (first cowstail), R (second) | [Clip 1], [Clip 2] |
| Slide the jumar along the fixed rope | Hold Space | Hold [Jumar] |
| Ice axe and crampons on steep ice; the ice axe stops a slide | Click the slope: above the climber the ice axe, below it the crampons | Tap the slope, the same way |
| Oxygen flow | + / − | [O2 +], [O2 −] |
| Check yourself: symptoms, pulse oximeter, fingers | Tab, or its button | [Check yourself] |
| Radio: the guide, Base Camp, your group | Q, or its button | [Radio] |
| Inventory | I, or its button | [Inventory] |
| Set up a tent, in camp | T, or its button | [Set up tent] |
| See more or less of the slope: 10, 20, 50 or 100 m on the screen | Mouse wheel, Z / X | [-], [+] |

- **No Ctrl.** Ctrl+W closes the browser tab and a web page can't stop it, so next to W one slip would close the game. Ctrl and the wheel stay the browser's zoom.
- **A gamepad** plays the same actions: the left stick is the joystick, the triggers use the ice axe and crampons just ahead of the climber, the d-pad's ↑ and ↓ turn the oxygen, and its ← and → the zoom.
- **The zoom** is the player's own, not the expedition's: every climb starts on the last level chosen on the device, 20 m at first, and the room and replays never hear it. The wheel moves a level a notch, at most one every quarter of a second, so a trackpad's swipe doesn't run to the end ([#142](https://github.com/albalaeff/Everest-Game/issues/142)).
- **Stopping a slide** takes the ice axe at once: in its first second or so, while the climber is still on the ground ([Simulation](Simulation#built-so-far)).
- **Nothing depends on reaction speed**, so a player on a phone is as strong a teammate as one on a PC.

You can try the controls in the [latest build](https://albalaeff.github.io/Everest-Game/): the page names every action the game receives.

## How long it takes

| Stage of one expedition | Play time, h |
| --- | --- |
| Preparation: tour, gear, trek to Base Camp | 0.75 |
| First rotation: Icefall, Camp 1 | 1.0 |
| Second and third rotations: Camp 2, Lhotse Face | 1.5 |
| Waiting for a window and climbing to the South Col | 1.0 |
| Summit push and descent | 1.5 |
| Expedition debrief | 0.25 |

That's about 6 hours without training, and training adds another 0.5–1 hour. The game saves only in camps, so a decision on the route can't be replayed.

## The game's scale

One ratio, 1:12, sets both the mountain's clock and the route ([#116](https://github.com/albalaeff/Everest-Game/issues/116)):

- **The clock.** An hour on the mountain passes in five minutes of play, on every section, and every player in co-op shares it. Nights, rest days and waits for a window are skipped from camp.
- **The route.** Each section is drawn at a twelfth of its real length and height, so its steepness is real. The climber, the ladders, the crevasses and the seracs are life-size.
- **The walk.** The climber walks at real speed, so a section takes its real hours on the mountain's clock: a steady crossing of the Icefall, 280 m drawn, takes 5.1 hours, about 25 minutes of play ([#26](https://github.com/albalaeff/Everest-Game/issues/26)).
- **The altimeter** reads the section's real altitude at the point reached, plus the drawn ground's own ups and downs at life size: a 10 m fall into a crevasse reads 10 m, not 120.

The ratio is fitted to the longest summit day in the knowledge base: 12 hours from the South Col to the summit, in the queue of 20 May 2026, plays in an hour, within the 60–90 minutes the push is given. The clock and the altimeter show at the top of the screen, beside the oxygen bottle's gauge ([#25](https://github.com/albalaeff/Everest-Game/issues/25), [Graphics, sound and interface](Graphics-Sound-Interface#built-so-far)).

Source: [spec.md → Gameplay](https://github.com/albalaeff/Everest-Game/blob/develop/spec.md#gameplay).
