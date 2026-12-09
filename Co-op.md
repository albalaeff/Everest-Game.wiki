# Co-op

Two to four friends climb together online. The Sherpas and the other expeditions around them stay NPCs. The slow pace of climbing makes this easier than in a shooter: nothing needs instant reactions. Co-op is built in from the first prototype, because adding it to a finished single-player game costs far more.

## How it works

- **By code, with friends.** One player creates an expedition and sends friends a code or a link. There's no matchmaking with strangers, so no moderation is needed.
- **Phones and PCs together.** It's the same game and the same server, which checks that every player has the same version ([Phone and PC](Phone-and-PC)).
- **The server runs the expedition.** One expedition is one Cloudflare Durable Object, which keeps its state. Players send their actions; the room takes 20 steps a second with all of them, with the same simulation as the single-player game, and sends each step to every browser, which draws it and never steps on its own. So every player sees the same mountain, and the expedition doesn't break when the room's creator closes their tab.
- **Free for small groups.** Durable Objects have been on Cloudflare's free Workers plan since April 2025 ([Tech Insider](https://tech-insider.org/cloudflare-durable-objects-multiplayer-game-server-2026/)), with a free limit of 100,000 requests a day ([Cloudflare](https://www.cloudflare.com/developer-platform/products/durable-objects/)). Its 13,000 GB·s a day hold about 28 hours of rooms in play ([production.md](https://github.com/albalaeff/Everest-Game/blob/main/docs/production.md)).
- **The fallback:** a direct browser-to-browser connection over WebRTC (PeerJS). It's free too, but players behind some routers need a relay server, and the expedition ends when its creator leaves ([PeerJS](https://peerjs.com/docs)).
- **Talking:** text chat and the in-game radio. For voice, players use Discord or any other service.

## Situations

| Situation | How it works in co-op |
| --- | --- |
| Time | Days in camp are skipped only when every player is safe and has pressed "Ready". On the route, time runs the same for everyone |
| Pace | Everyone walks at their own speed. The group stretches out, and someone has to decide whether to wait for the slowest |
| Radio | Communication is imperfect: interference, dying batteries, a radio left behind in the tent |
| Roles | One player can be the leader and the others clients; NPC Sherpas are assigned to players |
| Turnaround | The player descends to camp and becomes the coordinator: weather forecast, contact with Base Camp, calling for help |
| Death | The player watches until the expedition ends; the debrief shows which decisions led to it |
| Disconnection | An AI takes the climber to the nearest camp, and the player can rejoin with the same code ([#45](https://github.com/albalaeff/Everest-Game/issues/45)); until then the climber stops where it stands |
| Saves | The server keeps the expedition as it goes and never deletes it, so the same group carries on later where it left off |

## The rooms built so far

Since [#28](https://github.com/albalaeff/Everest-Game/issues/28), two players on two devices climb one expedition on the [latest build](https://albalaeff.github.io/Everest-Game/), across the Khumbu Icefall since [#26](https://github.com/albalaeff/Everest-Game/issues/26) ([The route](The-Route#the-icefall-built-so-far)).

- **The start.** After the disclaimer: [Alone], [Start over] when a climb is saved on the device, [Together: a new room], or a room's code and [Join] ([Gameplay and controls](Gameplay-and-Controls#starting-a-climb)). A code is five letters and digits with no look-alikes (no O and 0, no I and 1), typed in any case.
- **The link.** In a room the address is the link to share, `…/?room=<code>`; opened, it joins that room after the disclaimer. "You have joined room K7PX3" shows on joining, with [Copy link], and goes after 15 seconds, so the code never sits over the climb.
- **Seats.** A room has a seat for each of the scenario's climbers, taken in the order of joining: two on today's Icefall, so a third player is told the room is full. A seat is the browser's, by a random token it keeps: a reload, a lost connection or a visit tomorrow gets the same climber back. No account, no name.
- **The bodies are the route's.** A room starts its expedition when it's made, so its climbers keep the route's default bodies; each player's Your climber applies once everyone starts together at Ready ([#78](https://github.com/albalaeff/Everest-Game/issues/78), [Gameplay and controls](Gameplay-and-Controls#your-climber)).
- **What goes wrong is said** at the top of the screen: a connection lost, tried again every two seconds; a room that doesn't exist, or is full, with [Back] to the start.
- **The version at the door.** A page of another build is asked to reload, once; still old after it, it says the game is being updated.
- **Progress is kept, and no room is deleted**, as albalaeff asked. A room is saved when a player takes a seat, every ten seconds of play and when the last one leaves. Then it waits, paused, with its climbers where they were, however long it takes. A player who leaves leaves their climber standing, not walking on alone.
- **Pemba guides the team** ([#212](https://github.com/albalaeff/Everest-Game/issues/212)): one Sherpa for the room, who waits for the last of the team past the seracs and goes behind a player who goes ahead. A room seats nobody on him: every browser works his moves out from the players' ([Gameplay and controls](Gameplay-and-Controls#pemba)).
- **Teammates on the rope**: a player at the lip above holds F or [Help] to haul out a teammate hanging on the rope ([#209](https://github.com/albalaeff/Everest-Game/issues/209)); passing someone on their rope can jolt them ([#197](https://github.com/albalaeff/Everest-Game/issues/197)); and a fallen ladder takes two, one at either lip, holding F together, to haul it back ([#228](https://github.com/albalaeff/Everest-Game/issues/228)).
- **A teammate hurt**: a player with the kits gives them first aid, takes them on their back, or builds an anchor and hauls them out of a crevasse, with the same F ([#241](https://github.com/albalaeff/Everest-Game/issues/241), [Gameplay and controls](Gameplay-and-Controls#injury-and-rescue)); two players rescuing each other in a room is still to be checked by hand.
- **What each holds and does is seen**: which way a teammate faces ([#235](https://github.com/albalaeff/Everest-Game/issues/235)), the device in their hand ([#271](https://github.com/albalaeff/Everest-Game/issues/271)) and how far across the glacier they stand, off the trail ([#356](https://github.com/albalaeff/Everest-Game/issues/356)), go to every browser; two at one spot stand a step apart, the player's own in front ([#243](https://github.com/albalaeff/Everest-Game/issues/243)).
- **Sleep in a tent** skips the clock once every player in the room sleeps ([#258](https://github.com/albalaeff/Everest-Game/issues/258)). The weather is the room's, from its seed ([#272](https://github.com/albalaeff/Everest-Game/issues/272)).
- **The rooms are the 2D game's** for now. Rooms in 3D, each friend in first person on a PC, come once the physics knows the glacier in 3D ([#340](https://github.com/albalaeff/Everest-Game/issues/340), [#338](https://github.com/albalaeff/Everest-Game/issues/338)).

## What co-op adds to training

The hardest decisions on the mountain are made as a group: turning around while friends keep going, waiting for someone who's falling behind, getting down a person who can no longer walk. In 1996 Rob Hall stayed with his weakened client Doug Hansen and couldn't get down ([Advnture](https://www.advnture.com/climbing-mountaineering/what-was-the-1996-everest-disaster-the-chain-of-events-that-claimed-eight-lives-and-sparked-never-ending-controversy)). Co-op lets players feel that pressure with real people, and the debrief shows what every choice cost.

## Testing and hosting

A joint expedition is tested automatically: the room's rules in Node, and in Playwright two browsers at once in one room against a local room server, with a reload, a full room and an unknown code. Since [#29](https://github.com/albalaeff/Everest-Game/issues/29), a PC and a phone climb the Icefall together, on every change until 29 November 2026, when CI turned to the 3D game alone; the 2D game's stories, these among them, now run on request, `npm run e2e:2d`, for a change to what both games share: Chrome beside an emulated Android phone, and Safari beside an emulated iPhone. The PC opens a room and the phone joins by its link; they walk from Base Camp to the first ladder, one by keys and one by the joystick, clip into its rope and climb it, and each browser shows both climbers at the top, clipped, at the same place to the centimetre. A room keeps real time and can't start partway up, so the story walks the whole way; the god mode, which starts anywhere, is the climb alone's only ([Technical architecture](Technical-Architecture#god-mode)). The room server holds the stories' sky clear (`WEATHER`), so they never meet a storm by chance. CI's browsers draw without a GPU, so the room stories run on a small screen at graphics Low to keep up ([#154](https://github.com/albalaeff/Everest-Game/issues/154)). The room server runs on the project's free Cloudflare account as `everest-room`, deployed with every merge into `main` before the preview's page ([Technical architecture](Technical-Architecture#where-it-runs)).

Open question: in co-op, who leads the group, a player or an NPC guide? ([#34](https://github.com/albalaeff/Everest-Game/issues/34))

Source: [spec.md → Co-op](https://github.com/albalaeff/Everest-Game/blob/main/spec.md#co-op).
