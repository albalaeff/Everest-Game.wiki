# Phone and PC

The game is one web application for every device: the same build runs in a browser on a PC and on a phone. On a phone it can also be installed on the home screen as a progressive web app (PWA), with its own icon, full screen, and single-player without a network. Players on phones and PCs meet in the same rooms, because they run the same code against the same server.

**The 3D game is a PC's for now.** On 29 November 2026 albalaeff decided the game is made in 3D, on a PC, with no phone version for now; the 3D phone controls' issue was closed ([#341](https://github.com/albalaeff/Everest-Game/issues/341), [#318](https://github.com/albalaeff/Everest-Game/issues/318)). What follows holds for the 2D game, which still plays on phones until it's deleted ([#337](https://github.com/albalaeff/Everest-Game/issues/337)), and for a phone version later.

## Why a web game, not a store app

| Option | For | Against | Decision |
| --- | --- | --- | --- |
| Browser and PWA | One code base; free; an update reaches every player at once, so a room never mixes versions; no store review | Not in the App Store or Google Play; on an iPhone, installing goes through Share → Add to Home Screen, which the game has to show | The main way |
| A store app wrapping the same web code (Capacitor) | A listing in the stores | USD 99 a year for Apple, USD 25 once for Google Play; every update waits for review, and players update when they choose, so the server must accept the previous version for a while | Later, if a listing is needed: the same code, not a second game |
| A separate native app (Swift and Kotlin, or Unity) | The best performance | A second game to write and keep identical to the first, the simulation included | No |

Open question: is a store listing needed, and when? ([#91](https://github.com/albalaeff/Everest-Game/issues/91))

## What changes on a phone

- **Controls.** The left thumb walks and sets the pace on a round joystick that appears where the thumb lands. The right thumb has the cowstails, the jumar and the oxygen flow, with the zoom's [-] 20 m [+] in a row above the oxygen's. The ice tools are taps on the ice above the head, and a tap on the face below a lip steps down onto it ([#216](https://github.com/albalaeff/Everest-Game/pull/216)); [Pull out] hauls a partner or a fallen ladder ([#209](https://github.com/albalaeff/Everest-Game/issues/209), [#228](https://github.com/albalaeff/Everest-Game/issues/228)). Both thumbs work at once. Buttons are at least 48 px (the right thumb's 64 px) and stay clear of the notch. The radio has ready phrases, because typing mid-climb is slow ([Gameplay and controls](Gameplay-and-Controls)). The Icefall in 3D, `?3d`, has a PC's controls only.
- **Screen.** Climbing is in landscape: held upright, the phone asks to be turned, because iPhones don't let a web page turn itself. Camp, menus, training cards and the debrief work in portrait too.
- **Performance.** 30 frames a second on a mid-range phone, 60 where it can. A quality setting reduces the parallax layers and particles. In camp, when nothing moves, the frame rate drops to save the battery.
- **Interruptions.** A call, another app or a locked screen pauses the single-player game and lets go of every control, so the climber doesn't walk on alone. The climb is saved on the device as the tab goes, and goes on where it paused. That resume point keeps the place, but it can't replay a decision: saves stay in camps only. In co-op, leaving is a disconnection: the AI takes the climber to the nearest camp, and the player rejoins with the same code. For now the climber stops where it stands, and the same browser gets it back by the code or the link ([Co-op](Co-op#the-rooms-built-so-far)).
- **Saves on an iPhone.** Safari deletes a site's data after seven days of use without a visit to it, but an app installed on the home screen keeps its data ([WebKit](https://webkit.org/blog/10218/full-third-party-cookie-blocking-and-more/)). So on an iPhone the game offers to install itself, keeps an export to a file, and stores co-op expeditions on the server. The rooms are on the server already; the climb alone is in the browser's IndexedDB, which the seven days reach until the game can be installed.
- **Sound** starts with the player's first touch or key, since browsers allow sound only after one; the 3D game's recordings already do ([Graphics, sound and interface](Graphics-Sound-Interface#sound)).
- **Long sessions.** Camps already split the expedition; on a phone the game says in each camp how long the next section takes.

## Cross-play

- The server doesn't know or care which device a player uses: every device sends the same actions.
- The server checks the game's version when a player joins, and asks an old one to reload, once: a page still old after it says the game is being updated. An installed PWA updates on its next launch.
- No action depends on reaction speed, and pace comes from the body model, not from how fast a finger moves: the body sets each climber's speed on the slope, on every device alike ([Simulation](Simulation#built-so-far)).
- Tests run the 2D game on a PC, an emulated Android phone and an emulated iPhone, and play a PC and a phone in one room, climbing the Icefall's first ladder together ([#29](https://github.com/albalaeff/Everest-Game/issues/29), [Co-op](Co-op#testing-and-hosting)), on request since CI checks the 3D game alone, on a PC. Before each release it's checked on a real iPhone and a real Android phone.

Open question: should starting on a PC and carrying on on a phone use an account or a transfer code? ([#77](https://github.com/albalaeff/Everest-Game/issues/77))

Source: [spec.md → Phone and PC](https://github.com/albalaeff/Everest-Game/blob/main/spec.md#phone-and-pc).
