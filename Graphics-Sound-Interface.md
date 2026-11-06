# Graphics, sound and interface

The mountain is drawn in layers of gradients, and light, sky and weather make the atmosphere. The graphics teach too. The snow plume above the summit shows how strong the wind is, and a chain of headlamps on the ridge warns of a traffic jam ahead. All graphics and sound are made in code, so no licences for others' assets are needed.

## The visual target

The game has to look as good as the Everest scene on [albalaeff.eu](https://albalaeff.eu/#game): the blue hour before dawn on the summit ridge, a climber in a red down suit on the fixed rope, a headlamp beam, spindrift and the plume off the summit. spec.md names it as the target, and every screen of the climb is drawn to it: light that tells the time, depth, a drawn climber and moving air ([#125](https://github.com/albalaeff/Everest-Game/issues/125)).

![The Everest scene on albalaeff.eu: the visual target](images/visual-target-site-scene.png)

## Graphics

- 5–7 parallax layers: distant ranges, neighbouring peaks (Lhotse, Nuptse, Pumori), the slope, the foreground.
- The sky changes with the time of day and darkens with altitude: the higher you are, the deeper the blue. At night the snow is navy under the stars, blue in the hour before the sun and white in it; the dawn glows pink, then orange, on the horizon and the summits, and the gradients are dithered so they don't band.
- Particle weather: snow, drifting snow, fog, the snow plume above the summit; the headlamp's beam lights the snow grains in the air and the breath at the mask.
- The climber is drawn, not a silhouette: a red down suit with baffles, a pack with the oxygen bottle and an ice axe, the mask, goggles, headlamp, harness, cowstails and crampons. They're lit as one figure, with a rim of the low sun's light on its side and the sky's cold light on the other. A skeleton with two-bone IK moves them as a climber moves: the feet planted on the snow, the rest step on the fixed rope (slide the jumar, step, lock the downhill leg, breathe), and a bend at each anchor to move the jumar past it.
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

On the [latest build](https://albalaeff.github.io/Everest-Game/), drawn toward the visual target since [#149](https://github.com/albalaeff/Everest-Game/issues/149), with the scene's light since [#125](https://github.com/albalaeff/Everest-Game/issues/125), the motion since [#165](https://github.com/albalaeff/Everest-Game/issues/165), and the climber's kit and the snow since [#168](https://github.com/albalaeff/Everest-Game/issues/168):

- **The slope in layers**, with the camera on the climber and three graphics levels, High, Medium and Low, on the [Graphics: …] button ([#19](https://github.com/albalaeff/Everest-Game/issues/19)). A phone starts on Medium. Low leaves out the optional layers and the falling snow, but keeps some spindrift, so the wind still shows; only High dithers the sky, so its gradient doesn't band.
- **The Khumbu behind the slope**: Pumori, Lingtren and Khumbutse across the valley over a sea of clouds; nearer, the West Shoulder and Nuptse's fluted wall with its rock bands and the plume off its summit; nearer still the Icefall's seracs, and the ice in front. Each farther layer is paler and hazier, so the slope reads first.
- **The light is the mountain clock's**: the night with its stars, the blue hour, the alpenglow on the crests and a glow on the horizon on the sun's side, then the day. The snow is navy at night, blue once the glow lights the sky before sunrise, and white by day, and the rope stays orange. The glow is pink before sunrise and orange as the sun rises, on the horizon, the crests, the snow's edge and the climber's rim. The far faces, the haze and the ice are darker at night, so the slope reads first. Each climber's headlamp throws a soft beam along the slope, with a halo at the lamp and a pool of light on the snow, where the spindrift's grains and the breath glint; the tents glow from inside. The sky's darkening with altitude comes with the higher sections.
- **The weather shows**, set for now by the hazards' weather ([#39](https://github.com/albalaeff/Everest-Game/issues/39) brings its own): how much snow falls, the haze over the far layers, a veil behind the slope that never hides the rope, and gusts that the spindrift along the snow, the plume and the falling snow's slant follow.
- **The slope's ground**: the snow rising and falling in its hummocks, as the climbers walk it ([The route](The-Route#the-icefall-built-so-far)), with sastrugi, the boot track and ice walls with lit edges; seracs with broken tops, a shaded face and cracks, in the hour's colours; the ladders' rails.
- **The ropes** run over a dark edge, on their pickets and anchors, so they read on snow, ice and rock alike. Each is a smooth curve through its chain, still where it lies on the snow and swaying on the gust where it hangs free, less near its anchors; the jumar in a climber's hand lifts it, less and less to 2.5 m away. A ladder across a crevasse gives a few centimetres under the climbers on it, and they with it; its hand line runs on a post at each end, at the hands' height.
- **The climber** is drawn in their kit: the down suit with its baffles, the boots and crampons, the pack with its bottle and ice axe, the harness and cowstails, the hood, the mask, the goggles and the headlamp, the player's in the brighter suit. Each part is shaded from the hour's light, with a rim of it on the sun's side and the far side cold, and is drawn once and only moved each frame.
- **The climber moves as climbers do**, drawn between the physics' steps, a step behind the mountain, so nothing jerks, and the camera follows them as drawn:
  - Their stride is paced by the ground the physics has them cover. Each boot is set down flat on the snow and stays there, the heel lifting as it leaves, and the hips sink as the weight comes on. The rest step locks the downhill leg and pauses for a breath.
  - The more tired they are, the further they lean, the shorter and lower their steps, the less their arms swing and the lower their head; an exhausted climber at a halt is bent double.
  - Clipped in, the near hand holds the jumar on the rope and slides it up in strokes while Space is held, and lets it go near an anchor, where the rope can't come up to it; the far hand holds the rope above. The cowstails run slack or taut to their carabiners, and a clip or an unclip is the hand going to the rope, the climber crouched to it.
  - Across a crevasse the boots go on the rungs and the hands on the lines; up a wall, hand over hand.
  - A fall tumbles; a climber held by their rope hangs below it, and gets up through a kneel. Each change of pose blends over a quarter of a second.
  - They breathe faster with altitude, tiredness and effort, a cloud out of the mask's valve on each breath out, blown downwind.
  - The player's mark comes with [#87](https://github.com/albalaeff/Everest-Game/issues/87), and the chains of other groups' headlamps with [#40](https://github.com/albalaeff/Everest-Game/issues/40).
- **The zoom**: 10, 20, 50 or 100 m of slope from the top of the screen to the bottom ([#142](https://github.com/albalaeff/Everest-Game/issues/142); the controls in [Gameplay and controls](Gameplay-and-Controls#controls)). The camera glides to a new level in a quarter of a second, and the climber stays where they are on the screen. Far out, a climber is never drawn under 24 px tall, nor a rope, a ladder or the ground's edge under 1.5 px wide; above that, everything is true to scale. At 100 m the ground runs on past the section's ends, and the ice in front fades out between 20 and 50 m.
- **The hazards are shown, never written** ([#24](https://github.com/albalaeff/Everest-Game/issues/24)): ice towers stand over a serac's stretch and loaded snow lies along an avalanche slope, so the player sees where not to linger; a hidden crevasse shows nothing. While one goes, its ice or snow comes down over the stretch and the picture shakes. The dead lie flat and dim.
- **The camps are rows of tents** on their stretch of the ground, by shape and colour, with the altimeter beside them ([#26](https://github.com/albalaeff/Everest-Game/issues/26)): Base Camp's behind the climber at the start, Camp 1's at the top of the Icefall ([The route](The-Route#the-icefall-built-so-far)). The tents' sides ripple and prayer flags over Base Camp stream on the gust, in muted colours, so the suits and the rope keep theirs; the snow puffs at each footfall.
- **The arrival at Camp 1** is a card over the slope, like the start's: the camp, the altimeter and the clock as the instruments read them, and how long the section took against the sources' hours, in English or Russian. [Continue] or Escape closes it, and the climb goes on behind it; the camp itself comes with [#53](https://github.com/albalaeff/Everest-Game/issues/53).

  ```
  Camp 1
  5,880 m · 07:50
  Base Camp to Camp 1: 4 h 50 min. Climbers take 3 to 7 hours the first time.
  [Continue]
  ```
- **Your climber**, before a new climb alone, is a panel of its own: the questions, the guide's words under them, and [Climb]; or the answers kept from the last climb, with [Keep these answers] and [Edit climber] ([#145](https://github.com/albalaeff/Everest-Game/issues/145), [Gameplay and controls](Gameplay-and-Controls#your-climber)). It fits a phone held either way up.
- **The interface is glass over the slope** ([#149](https://github.com/albalaeff/Everest-Game/issues/149)): translucent panels, pill buttons, one accent colour, and red for danger alone. On a phone the thumbs' buttons stay 64 px and every other at least 48 px.
- **The instruments**, at the top of the screen ([#25](https://github.com/albalaeff/Everest-Game/issues/25)): the mountain's time, the altitude, and the oxygen bottle's gauge, its pressure in bar and the bottles left, or "Empty". The flow, in L/min, shows on the oxygen's control. Without WebGL they still run, on every frame.
- **The self-check**, on Tab or [Check yourself]: the symptoms in words (out of breath, thirsty, hungry, sleepy, or none), the pulse oximeter's SpO2, and the fingers' colour, warm, pale or blue, read for now off the SpO2 (from 90%, from 80%, below). [Close] or Escape shuts it. How tired a climber is shows in how they move, not here.

Source: [spec.md → Graphics, sound and interface](https://github.com/albalaeff/Everest-Game/blob/develop/spec.md#graphics-sound-and-interface).
