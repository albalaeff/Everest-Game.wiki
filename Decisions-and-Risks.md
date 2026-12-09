# Decisions and risks

Eight questions about the game wait for the author's answer. Each is an issue with the label `question`. To answer one, write the answer on the issue and take its `postponed` label off; Claude then writes it into spec.md. Each question is needed by the iteration shown, before the work that depends on it.

## Open questions

| Question | Issue | Needed by | State |
| --- | --- | --- | --- |
| Which experts review the game (an IFMGA mountain guide for technique, a mountain medicine doctor for physiology?), and how to find them | [#8](https://github.com/albalaeff/Everest-Game/issues/8) | Iteration 7, the open beta | Deferred by the author, "maybe at the end of the project" |
| On death: does the expedition end at once, or back to the last camp? | [#32](https://github.com/albalaeff/Everest-Game/issues/32) | Iteration 1 | Open |
| How many other expeditions and climbers are on the mountain at once (realism against browser performance)? | [#33](https://github.com/albalaeff/Everest-Game/issues/33) | Iteration 1 | Open |
| In co-op, who leads the group: a player or an NPC guide? | [#34](https://github.com/albalaeff/Everest-Game/issues/34) | Iteration 1 | Open |
| Is the tour chosen freely, or does the player save up for an expensive one? | [#49](https://github.com/albalaeff/Everest-Game/issues/49) | Iteration 2 | Open |
| A story and a permanent character, or each expedition on its own? | [#50](https://github.com/albalaeff/Everest-Game/issues/50) | Iteration 2 | Open |
| Starting on a PC and carrying on on a phone: an account or a transfer code? | [#77](https://github.com/albalaeff/Everest-Game/issues/77) | Iteration 4 | Open |
| App Store and Google Play through Capacitor: needed, and when? | [#91](https://github.com/albalaeff/Everest-Game/issues/91) | Iteration 6 | Open |

The live list is the board's [Decisions](https://github.com/users/albalaeff/projects/2/views/12) view.

## Decided so far

- **Phone and PC are one game.** A web game for every device, installable on a phone as a PWA; phones and PCs share rooms. A store app wrapping the same code may come later ([Phone and PC](Phone-and-PC)). The 3D game is a PC's for now, below.
- **The room server runs on Cloudflare** Workers and Durable Objects, on the author's free account, built in [#28](https://github.com/albalaeff/Everest-Game/issues/28). WebRTC is the fallback ([Co-op](Co-op)).
- **Progress is kept, alone and in a room, and no room is deleted**, paused or not: climbers stay where they were when their players left. The room's code shows only on joining, not during the climb (albalaeff, on [#28](https://github.com/albalaeff/Everest-Game/issues/28)).
- **Who you are sets how you climb.** Before every new expedition the player says who is climbing, prefilled with the last answers, under [Keep these answers] and [Edit climber]. Sex is asked with [Prefer not to say] as the default, and enters only the fitness estimate, never the odds of a summit or a death. A room keeps its default bodies until everyone starts together at Ready (albalaeff, on [#145](https://github.com/albalaeff/Everest-Game/issues/145)).
- **The climber six times as fast as in life**, with the mountain's clock, so every section keeps its real hours and what they cost the body, and the expedition takes about an hour: three times at first (albalaeff, on [#167](https://github.com/albalaeff/Everest-Game/issues/167)), twice that since the climb went twice as fast (albalaeff, on [#278](https://github.com/albalaeff/Everest-Game/issues/278)).
- **The snow's unevenness counts:** the climbers walk on its hummocks, not only see them (albalaeff, on [#168](https://github.com/albalaeff/Everest-Game/issues/168)).
- **The game moves to 3D, in first person:** the climb seen through the climber's own eyes, their own body below them, after Death Stranding for the ground, the light and the weight of a step and Dota 2 for a picture that stays clear and fast, at 60 frames a second on a laptop with no graphics card; the mechanics stay the 2D game's, and the Icefall is the first level, behind `?3d` until 3D has caught up (albalaeff, on [#311](https://github.com/albalaeff/Everest-Game/issues/311), 28 November 2026; [Graphics, sound and interface](Graphics-Sound-Interface#built-so-far)).
- **The game is made in 3D alone, on a PC:** "Forget about 2d game, we don't need it anymore… Now I want full 3D game." The 2D game is to be deleted, the physics becomes 3D with free movement, the whole route is climbed in 3D, and friends climb together in 3D rooms on PCs; no phone version for now, so the 3D phone controls were dropped. CI checks the 3D game alone since then (albalaeff, in chat, 29 November 2026; [#341](https://github.com/albalaeff/Everest-Game/issues/341), [Phone and PC](Phone-and-PC)).
- **A climb opens in clear weather:** the player sees the mountain at its most beautiful first, to want to play on; fog, snow and storms come later, never on the first day (albalaeff, 8 December 2026, [#369](https://github.com/albalaeff/Everest-Game/issues/369)).
- **Graphics and sound by any means:** code, images, textures, 3D models, recordings and generated assets, whatever makes the game most real and beautiful, lifting the rule that everything is drawn in code; what others made keeps its licence and credit, and the download stays under 20 MB (albalaeff, in chat, 28 November 2026).
- **Development starts with the riskiest part**: the Icefall prototype, then the summit push, then the whole route ([Roadmap](Roadmap)).

## Risks

| Risk | Why it's dangerous | What we do |
| --- | --- | --- |
| False confidence in players | Someone decides they're ready for Everest after playing | A disclaimer; the focus on decisions rather than physical technique |
| An error in the medical content | Wrong advice can cause harm in reality | Official guidelines only; no medicine doses, which CI refuses; a beta until a doctor reviews it |
| Conflicting data | Altitudes, prices and death counts differ between sources | Ranges and check dates in the knowledge base |
| Amount of work | 5–10 hours of detailed content is a lot | The summit push as a vertical slice first, everything else after |
| Sensitivity of real tragedies | Relatives of the dead may find the game disrespectful | A fictional hero in a real situation; facts and sources only |
| Performance with crowds | Hundreds of agents can slow the browser | Distant groups simulated simply, in detail only near the player |
| Disconnections in co-op | A player drops out mid-route and the expedition breaks for everyone | The simulation runs on the server; rejoining with the same code; an AI takes an abandoned climber to the nearest camp |
| The phone as a second-class platform | A weak phone slows down, small buttons make re-clipping fiddly, phone players fall behind | The phone from the first prototype; a quality setting; touch controls checked on real phones; nothing depends on reaction speed |

Source: [spec.md → Open questions and risks](https://github.com/albalaeff/Everest-Game/blob/main/spec.md#open-questions-and-risks).
