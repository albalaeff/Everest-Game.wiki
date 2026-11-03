# Changelog

What each pull request merged into `develop` changed in the game and the project, newest first. Chores and releases aren't listed. The wiki agent adds the lines as it brings the wiki up to date ([How we work](How-We-Work#the-wiki)).

## 3 November 2026

- [#128](https://github.com/albalaeff/Everest-Game/pull/128) **The wiki agent** ([#126](https://github.com/albalaeff/Everest-Game/issues/126)). Every 6 hours the agent manager looks for PRs merged into `develop` since the wiki was last brought up to date. An agent updates the pages they touch and this changelog, and the manager pushes them to the wiki.
- [#115](https://github.com/albalaeff/Everest-Game/pull/115) **Altitude medicine and acclimatization** ([#10](https://github.com/albalaeff/Everest-Game/issues/10)). 27 records, each read against its source: AMS, HACE and HAPE, the acclimatization rules, and acetazolamide, dexamethasone and nifedipine by what they do. CI now refuses a dose. Each expedition's first-aid kit is a counted supply in game units, never milligrams ([Medical library](Medical-Library), [Simulation](Simulation)).
- [#127](https://github.com/albalaeff/Everest-Game/pull/127) **The game's scale** ([#116](https://github.com/albalaeff/Everest-Game/issues/116)). One ratio, 1:12, for the mountain's clock and the route. An hour on the mountain passes in five minutes of play, every section is drawn at a twelfth of life, and the altimeter reads the real altitude. Nothing shows on screen yet ([Gameplay and controls](Gameplay-and-Controls#the-games-scale)).
