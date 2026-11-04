# Real accidents

The in-game chronicle includes every recorded death on Everest: 344 up to the end of 2025 in the Himalayan Database's own tables (339 in Alan Arnette's count from it), plus 5 more in spring 2026. The most instructive accidents become 15–20 playable scenarios, with at least one for each main cause of death. In each scenario you play a fictional climber in the real situation: the same date, weather and crowd.

The chronicle is in the knowledge base; nothing in the game shows it yet.

## Scenarios

| Year | What happened | Main lesson | Scenario |
| --- | --- | --- | --- |
| 2026 | 5 deaths. Two Indian climbers died on 22 May on the descent after the summit, one near the Hillary Step and one at Camp 2; reportedly both were already unwell on the way up ([Arnette](https://www.alanarnette.com/blog/2026/06/02/everest-2026-season-summary-records-crowds-trash-winds/)) | Recognize illness and turn around before the summit | "I feel bad, but the summit is close" |
| 2025 | 5 deaths. Subrata Ghosh (India) summited very late, then refused to descend below the Hillary Step; his Sherpa stayed with him through the night ([Outside](https://www.outsideonline.com/outdoor-adventure/everest/mount-everest-four-dead/)) | Exhaustion and a late summit; a Sherpa can't bring down someone who won't walk | Leader: a client refuses to descend |
| 2024 | On 21 May a cornice near the Hillary Step collapsed under a long queue. Daniel Paterson and Pastenji Sherpa died; several people were held by the fixed rope ([Arnette](https://www.alanarnette.com/blog/?p=45184)) | Always stay clipped in; a crowd on the ridge is a hazard in itself | Descending the ridge in a crowd |
| 2023 | A record 18 deaths. On 12 April a collapse in the Icefall killed three Sherpas; the others died of altitude, exhaustion and cold ([Explorersweb](https://explorersweb.com/everest-final-2023-death-toll-worst-ever/)) | An oxygen plan and safety standards matter more than speed | A season with a budget operator |
| 2019 | 11 deaths. 22–23 May: queues on the ridge in a short window; Cyclone Fani delayed fixing the ropes ([National Geographic](https://education.nationalgeographic.org/resource/traffic-jams-are-just-one-problems-facing-climbers-everest)) | A short window plus crowds means extra hours in the "death zone" | "Traffic jam": wait or turn around |
| 2015 | On 25 April a magnitude 7.8 earthquake set off an avalanche from between Pumori and Lingtren onto Base Camp; 14 deaths in the Himalayan Database, 18 to 22 in other accounts ([National Geographic](https://www.nationalgeographic.com/science/article/150425-everest-earthquake-basecamp-nepal-himalaya-climbing-sherpa)) | What to do in a natural disaster; helping the injured | Earthquake at Base Camp |
| 2014 | On 18 April ice fell into the Khumbu Icefall onto Sherpas waiting at a ladder; 16 Nepali high-altitude workers died by most counts, 15 in the Himalayan Database ([Mark Horrell](https://markhorrell.com/blog/2014/the-mother-of-all-avalanches-an-eyewitness-account)) | Time in the Icefall is the main risk for Sherpas | Leader: how many trips through the Icefall the Sherpas make |
| 2012 | On 21 April a Sherpa fell from a ladder into a crevasse near Camp 1, reportedly not clipped to the fixed ropes ([Arnette](https://www.alanarnette.com/blog/2012/04/21/everest-2012-2nd-sherpa-death-time-for-patience/)) | Clip in even on "easy" sections | Training camp: ladders |
| 1996 | On 10–11 May a storm caught people on the descent who had climbed past the 14:00 turnaround time; 8 deaths within 24 hours ([Explorersweb](https://explorersweb.com/1996-everest-tragedy-30-years-later/)) | The turnaround time is not up for discussion | Historical scenario with the old Hillary Step |

Almost a third of the deaths (98 of 339) came on the descent after a summit attempt. Hired workers make up about 38% of the dead (130 of 339) ([Global Summit Guide](https://www.globalsummitguide.com/everest-safety-fatality-statistics/), [Arnette](https://www.alanarnette.com/2026/01/26/everest-by-the-numbers-2026-edition/)); in the chronicle, 137 of the 349. That's why the descent and the safety of Sherpas are themes of their own in the game, not background.

## The chronicle in the knowledge base

Built in [#14](https://github.com/albalaeff/Everest-Game/issues/14): every statement has its sources, and every record is `source only`, on the mountain guide's list to review ([Realism and sources](Realism-and-Sources)).

- **349 deaths, one record each** (`content/facts/deaths.json`): the Himalayan Database's 344 through 2025, read from its own tables (the Autumn-Winter 2025 update), and spring 2026's 5, from the season's reports (Alan Arnette, Explorersweb, Outside, the Nepali press).
  - A record has the name, the citizenship and whether they were hired, and per source the date, place, altitude, cause, phase of the climb and a note.
  - The causes are the database's twelve classes, from altitude sickness and exhaustion to an Icefall collapse, an avalanche or a disappearance. The phase is the database's too: the approach, Base Camp, preparing the route (the Sherpas' work), the ascent, the descent, the evacuation.
- **Two totals** to the end of 2025: 344 in the database's tables and 339 in Arnette's count from it. CI holds the chronicle between them, and spring 2026 at 5: a death missed fails it.
- **The nine accidents of the table above** (`content/facts/accidents.json`): the dates, the weather, the crowd, the chain of decisions and conditions step by step, the dead by their records, and the lesson and scenario.
- **Where sources disagree,** a version each: the 2014 toll (15 in the database, 16 in most accounts, 14 in one), the dead at Base Camp in 2015 (14 against 18 to 22), spring 2026's dates, causes and places.
- **On the database's next update,** `scripts/himalayan_deaths.py` reads its download and writes its versions afresh, keeping every other source's.
- **Not in yet:** the few deaths only other sources record, such as 2015's Base Camp dead beyond the database's 14. A later issue would add them, each total still counting only what its own source records.

## How the game presents them

- The player plays a fictional climber in a real situation, never the role of a real person who died.
- The names of the dead appear only on "History" cards: facts and a source, no dramatization, no images of bodies.
- The debrief looks for the chain of decisions and conditions, not for someone to blame.
- Where sources disagree, both versions are shown.

Source: [spec.md → Real accidents as training scenarios](https://github.com/albalaeff/Everest-Game/blob/develop/spec.md#real-accidents-as-training-scenarios).
