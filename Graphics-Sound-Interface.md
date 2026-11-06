# Graphics, sound and interface

The style is silhouettes and gradients: the mountain is drawn in layers, and light, sky and weather make the atmosphere. The graphics teach too. The snow plume above the summit shows how strong the wind is, and a chain of headlamps on the ridge warns of a traffic jam ahead. All graphics and sound are made in code, so no licences for others' assets are needed.

## The visual target

The game has to look as good as the Everest scene on [albalaeff.eu](https://albalaeff.eu/#game): the blue hour before dawn on the summit ridge, a climber in a red down suit on the fixed rope, a headlamp beam, spindrift and the plume off the summit. Every screen of the climb is held to it ([#125](https://github.com/albalaeff/Everest-Game/issues/125)).

![The Everest scene on albalaeff.eu: the visual target](images/visual-target-site-scene.png)

## Graphics

- 5–7 parallax layers: distant ranges, neighbouring peaks (Lhotse, Nuptse, Pumori), the slope, the foreground.
- The sky changes with the time of day and darkens with altitude: the higher you are, the deeper the blue.
- Particle weather: snow, drifting snow, fog, the snow plume above the summit.
- The climber is a silhouette with skeletal 2D animation. You can see the oxygen mask, backpack, cowstails and a bright suit.
- Summit night: an almost black screen, a cone of light from the headlamp, and the lights of other groups.
- Hypoxia you can see and feel: a narrowing field of view, muted colours, slower reactions. With cerebral edema the controls become imprecise, but the game stays playable.

## Sound

Synthesized in the browser, with no licensed recordings.

- Wind, whose strength you hear before you see it.
- Breathing that speeds up with altitude, and the hiss of the regulator, which falls silent when it fails.
- The crunch of crampons, the clink of carabiners, the radio.

## Interface

- **Only what a climber can know at a glance** stays on screen: clock, altimeter, bottle pressure gauge.
- **Your condition is on Tab** (a button on a phone): symptoms in words, pulse oximeter readings, the colour of your fingers. No hidden health bars.
- **The turnaround time** is set before the summit push and shows on the clock as a red mark.
- **Russian and English**, switched in the menu. Metres and °C, or feet and °F.

## Design guidelines

Since [#132](https://github.com/albalaeff/Everest-Game/issues/132), Everest has its own design guidelines, in the manner of Apple's Human Interface Guidelines: [docs/guidelines.md](https://github.com/albalaeff/Everest-Game/blob/develop/docs/guidelines.md). Every change to what the player sees, hears or touches follows them. Seven principles decide where no rule fits:

1. **The mountain is the interface.** What a climber would know shows on the mountain and the gear; the screen adds only what they know at a glance.
2. **Readable before beautiful.** The climber, the rope, the anchors and the ladders read at a glance on a phone at arm's length, at night and in a storm.
3. **Every cue twice.** A colour comes with a shape or a word, a sound with a picture, a vibration with a sound or a picture.
4. **One game on every device.** A device changes the layout, never what the player can know or do.
5. **Easy hands, hard decisions.** The difficulty is in the decisions, never in reflexes, and a slip of a finger never makes a fatal mistake.
6. **Kind for six hours.** Nothing flashes or shakes, nothing is held for long, the frame rate is steady, the phone stays cool, and a pause keeps the player's place.
7. **Teach by doing.** A control is learned where the slope first needs it, one at a time.

Four pages hold the rules, each with its source (Apple, the Game Accessibility and Xbox Accessibility Guidelines, WCAG 2.2, Android, web.dev, PixiJS and others), what it means in Everest and how to check it: the interface, usability, graphics and performance. Where the game falls short, the rule names the issue that brings it, mostly the final style ([#86](https://github.com/albalaeff/Everest-Game/issues/86)) and smooth motion within the frame budgets ([#90](https://github.com/albalaeff/Everest-Game/issues/90)).

## Built so far

On the [latest build](https://albalaeff.github.io/Everest-Game/), drawn toward the visual target since [#149](https://github.com/albalaeff/Everest-Game/issues/149):

- **The slope in layers**, with the camera on the climber and three graphics levels, High, Medium and Low, on the [Graphics: …] button ([#19](https://github.com/albalaeff/Everest-Game/issues/19)). A phone starts on Medium. Low leaves out the optional layers and the falling snow, but keeps some spindrift, so the wind still shows; only High dithers the sky, so its gradient doesn't band.
- **The Khumbu behind the slope**: Pumori, Lingtren and Khumbutse across the valley over a sea of clouds; nearer, the West Shoulder and Nuptse's fluted wall with its rock bands and the plume off its summit; nearer still the Icefall's seracs, and the ice in front. Each farther layer is paler and hazier, so the slope reads first.
- **The light is the mountain clock's**: the night with its stars, the blue hour, the alpenglow on the crests and a glow on the horizon on the sun's side, then the day. At night the snow stays blue-white and the rope orange, each climber's headlamp throws its cone, and the tents glow from inside. The sky's darkening with altitude comes with the higher sections.
- **The weather shows**, set for now by the hazards' weather ([#39](https://github.com/albalaeff/Everest-Game/issues/39) brings its own): how much snow falls, the haze over the far layers, a veil behind the slope that never hides the rope, and gusts that the spindrift along the snow, the plume and the falling snow's slant follow.
- **The slope's ground**: sastrugi, the boot track and ice walls with lit edges; the ropes over a dark edge, on their pickets and anchors, so they read on snow, ice and rock alike; the ladders' rails.
- **The climber** is a drawn figure in a down suit with boots, crampons, pack, bottle, harness, cowstails, hood, mask, goggles and headlamp, the player's in the brighter suit. Their stride is paced by the ground the physics has them cover, so the feet stay planted, and it shortens in the rest step. They lean further the more tired they are, and an exhausted climber at a halt is bent double. Clipped in, a hand is on the jumar; on a ladder, both hands are on its lines. They breathe faster with altitude, tiredness and effort, a cloud out of the mask on each breath out. A fallen climber goes over. The clip's own motion comes with [#87](https://github.com/albalaeff/Everest-Game/issues/87), and the chains of other groups' headlamps with [#40](https://github.com/albalaeff/Everest-Game/issues/40).
- **The zoom**: 10, 20, 50 or 100 m of slope from the top of the screen to the bottom ([#142](https://github.com/albalaeff/Everest-Game/issues/142); the controls in [Gameplay and controls](Gameplay-and-Controls#controls)). The camera glides to a new level in a quarter of a second, and the climber stays where they are on the screen. Far out, a climber is never drawn under 24 px tall, nor a rope, a ladder or the ground's edge under 1.5 px wide; above that, everything is true to scale. At 100 m the ground runs on past the section's ends, and the ice in front fades out between 20 and 50 m.
- **The hazards are shown, never written** ([#24](https://github.com/albalaeff/Everest-Game/issues/24)): ice towers stand over a serac's stretch and loaded snow lies along an avalanche slope, so the player sees where not to linger; a hidden crevasse shows nothing. While one goes, its ice or snow comes down over the stretch and the picture shakes. The dead lie flat and dim.
- **The camps are rows of tents** on their stretch of the ground, by shape and colour, with the altimeter beside them ([#26](https://github.com/albalaeff/Everest-Game/issues/26)): Base Camp's behind the climber at the start, Camp 1's at the top of the Icefall ([The route](The-Route#the-icefall-built-so-far)).
- **The arrival at Camp 1** is a card over the slope, like the start's: the camp, the altimeter and the clock as the instruments read them, and how long the section took against the sources' hours, in English or Russian. [Continue] or Escape closes it, and the climb goes on behind it; the camp itself comes with [#53](https://github.com/albalaeff/Everest-Game/issues/53).

  ```
  Camp 1
  5,880 m · 07:50
  Base Camp to Camp 1: 4 h 50 min. Climbers take 3 to 7 hours the first time.
  [Continue]
  ```
- **The interface is glass over the slope** ([#149](https://github.com/albalaeff/Everest-Game/issues/149)): translucent panels, pill buttons, one accent colour, and red for danger alone. On a phone the thumbs' buttons stay 64 px and every other at least 48 px.
- **The instruments**, at the top of the screen ([#25](https://github.com/albalaeff/Everest-Game/issues/25)): the mountain's time, the altitude, and the oxygen bottle's gauge, its pressure in bar and the bottles left, or "Empty". The flow, in L/min, shows on the oxygen's control. Without WebGL they still run, on every frame.
- **The self-check**, on Tab or [Check yourself]: the symptoms in words (out of breath, thirsty, hungry, sleepy, or none), the pulse oximeter's SpO2, and the fingers' colour, warm, pale or blue, read for now off the SpO2 (from 90%, from 80%, below). [Close] or Escape shuts it. How tired a climber is shows in how they move, not here.

Source: [spec.md → Graphics, sound and interface](https://github.com/albalaeff/Everest-Game/blob/develop/spec.md#graphics-sound-and-interface).
