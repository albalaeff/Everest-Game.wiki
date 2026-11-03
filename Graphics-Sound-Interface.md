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

Source: [spec.md → Graphics, sound and interface](https://github.com/albalaeff/Everest-Game/blob/develop/spec.md#graphics-sound-and-interface).
