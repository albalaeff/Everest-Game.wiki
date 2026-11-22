# Medical library

Everything medical in the game rests on fifteen open sources: eleven read in full on 3 November 2026, on altitude illness, the body at altitude, cold injuries, the eyes and the first-aid kit, and four on falls and their first aid, read on 17 November 2026 for injuries and the rescue ([#241](https://github.com/albalaeff/Everest-Game/issues/241)). Every `medicine` record of the knowledge base cites one of them, and CI fails on a record that cites anything else, or on a source that no record cites ([#130](https://github.com/albalaeff/Everest-Game/issues/130)). Nothing here is medical advice: the game trains decisions, and gives no doses.

## The sources

| Source | Year | What the game takes from it |
| --- | --- | --- |
| [CDC Yellow Book 2026: High-Altitude Travel and Altitude Illness](https://www.cdc.gov/yellow-book/hcp/environmental-hazards-risks/high-altitude-travel-and-altitude-illness.html) (Hackett, Shlim) | 2026 | Current guidance: acclimatization, the three illnesses, treatment, medicines, the hyperbaric bag |
| [WMS 2024 Acute Altitude Illness guideline, summary](https://wms.org/magazine/1463/2024-Altitude-Summary/default.aspx) | 2024 | The Wilderness Medical Society's own summary of the 2024 guideline; the AMS classes by score |
| [Omidi et al. 2025, a review of the WMS 2024 guidelines](https://doi.org/10.3390/ijerph22020284) | 2025 | What changed in 2024; frostbite and avalanche burial |
| [The 2018 Lake Louise AMS Score](https://ora.ox.ac.uk/objects/uuid:caab0da0-71d4-4f22-a5df-7785a501ce57) (Roach et al.) | 2018 | The model of a climber's AMS |
| [UIAA MedCom No 2: AMS, HAPE, HACE in the field](https://www.theuiaa.org/documents/mountainmedicine/English_UIAA_MedCom_Rec_No_2_AMS_HAPE_HACE_2012_V3.3.pdf) | 2012, updated 2024 | Risk factors, onset, symptoms, what to do on the spot, what else looks like it |
| [UIAA MedCom No 3: Portable Hyperbaric Chambers](https://www.theuiaa.org/documents/mountainmedicine/English_UIAA_MedCom_Rec_No_3_Portable_Hyperbaric_Chambers_2012_V3-2.pdf) | 2012 | The hyperbaric bag |
| [UIAA MedCom No 10: Extremes of Temperature on Drugs](https://www.theuiaa.org/documents/mountainmedicine/UIAA_MedCom_Rec_No_10_Drugs_at_Altitude_2008_V1-2.pdf) | 2008 | The first-aid kit in the cold and heat; side effects at altitude |
| [UIAA MedCom No 20: Eye Problems on Expeditions](https://www.theuiaa.org/documents/mountainmedicine/Engl_UIAA_MedCom_Rec_No_20_Eye_problems_2020_V2-4.pdf) | 2021 | Snow blindness, retinal bleeds, eye surgery and contact lenses |
| [UIAA MedCom No 22a: Drug Use and Misuse](https://www.theuiaa.org/documents/mountainmedicine/English_UIAA-MedCom-Rec-No-22a-Drug-misuse-2014-V1-2.pdf) | 2014 | Summit-day drugs on Everest, what each risks, what doesn't work |
| [Medex: Travel at High Altitude](https://medex.org.uk/medex_book/Book%20update%20June%202011/English/TravelSafeHighv27A4.pdf) | 2008 | Symptoms in plain words, what to do, real cases for training |
| [Wikipedia: Death zone](https://en.wikipedia.org/wiki/Death_zone) | — | Background on the death zone only |
| [Nau et al. 2021, Falls from Great Heights](https://doi.org/10.3390/jcm10112307) | 2021 | Which bones and organs a fall injures by its height, and that the surface and the body's position decide it: the landings that injure are fitted to it. Nothing on treatment |
| [Amadasi et al. 2025, Injury pattern of feet and lower limbs in a feet-first fall from height](https://doi.org/10.1007/s12024-025-00939-3) | 2025 | What a landing on the feet breaks, and why: which limb a landing hurts |
| [WMS Magazine: Tourniquet Replacement](https://wms.imiscloud.com/magazine/1424/Tourniquet-Replacement/default.aspx) | 2024 | When a tourniquet is used in the field, where it goes, how long it stays on, and the cold: the first aid of a limb that bleeds |
| [NOLS: 7 Materials That Can Be Used To Improvise a Splint](https://www.nols.edu/?p=745352) | 2016 | What a splint has to be in the backcountry, and what it's improvised from: the first aid of a fracture |

## How they rank

1. **Current guidance:** CDC 2026 and WMS 2024. Treatment and medicines follow these.
2. **The 2018 Lake Louise score:** the model of AMS. Its authors call it a research tool, so the game never presents it as a diagnosis.
3. **UIAA and Medex:** symptoms, field actions, the kit, cases. Where they differ from the current guidance, the record keeps both versions and the game follows the guidance. For example, Medex still gives acetazolamide for HAPE; the 2024 guideline advises against it.
4. **Wikipedia:** background, never a treatment.

## What the mechanics take from them

- **Acute mountain sickness (AMS) is the Lake Louise score.**
  - Four symptoms are scored, 0–3 each: headache, stomach, fatigue, dizziness.
  - AMS is a headache of at least 1 point and at least 3 points in all: mild 3–5, moderate 6–9, severe 10–12.
  - A second score, 0–3, says what the symptoms did to the climber's day, up to evacuation.
- **When it comes:**
  - AMS 2–12 hours after arrival, rarely below 2,500 m. It passes in 12–48 hours without going higher.
  - HACE 24–72 hours after arrival, rarely below about 4,000–4,300 m.
  - HAPE after 1–5 days, rarely below about 3,000 m.
- **What the climber feels and the partner sees:**
  - HACE: staggering and confusion, like drunkenness, and often a climber who insists they're fine and asks to be left alone.
  - HAPE: a sudden fall in pace, breathlessness at rest, cough, froth in the spit.
- **What the player can do:**
  - Stop and rest at the same altitude.
  - Descend: 300 m eases AMS; severe illness needs 500–1,000 m, HAPE 1,000 m. The sick climber is carried, carries nothing and never goes alone.
  - Oxygen, aiming at a saturation above 90%.
  - The hyperbaric bag: worth 1,500–2,500 m of descent, for 60–120 minutes. Most climbers relapse within 12 hours, and above 7,000 m it's too hard to pump.
  - Medicines, as actions without doses, from a counted kit: each expedition carries a supply in days or courses, never milligrams, and the player manages it.
    - Acetazolamide speeds up acclimatization, to prevent and treat AMS.
    - Dexamethasone treats AMS and HACE but doesn't acclimatize: a climber on it goes no higher until the symptoms stay away without it.
    - Nifedipine prevents HAPE in climbers who have had it, and treats it when descent is impossible or delayed and there's neither oxygen nor a hyperbaric bag.
- **The kit:** medical bags have been measured from −40 to +80 °C. A frozen ampoule is suspect; dexamethasone survives cold and heat; nifedipine capsules break down above 30 °C.
- **The traps training teaches:**
  - Dexamethasone hides the symptoms and dulls the sense of risk. In 2012, at least two thirds of the Everest climbers surveyed had been prescribed summit-day drugs.
  - Hiding symptoms kills, and porters fall ill too.
  - A stove in a closed tent gives carbon monoxide poisoning that looks like AMS.
- **The eyes and frostbite:**
  - UV light rises 4% per 300 m, and snow reflects 80% of it: snow blindness comes in minutes.
  - Frostbite is a risk below 0 °C. A frozen part must never thaw and freeze again, and it's rewarmed at 37–39 °C.
- **The death zone:** above 8,000 m nobody acclimatizes, and many deaths come from poor decisions.
- **Falls and their first aid** ([#241](https://github.com/albalaeff/Everest-Game/issues/241), [Gameplay and controls](Gameplay-and-Controls#injury-and-rescue)):
  - A hard landing can sprain, break a bone or break it through the skin, by its speed and by how the body comes down: mostly a leg feet first, an arm against a face. The landing speeds are coefficients fitted to Nau et al. 2021.
  - A limb that bleeds gets a tourniquet first, then the splint; a sprain a wrap. A casualty isn't moved before their fracture is treated. The first-aid kit, a tourniquet, a splint and dressings, treats one casualty.
- **Before the climb, the guide's warnings** ([#145](https://github.com/albalaeff/Everest-Game/issues/145)): on Your climber, the answers on illness and health get the CDC Yellow Book's word ([Gameplay and controls](Gameplay-and-Controls#your-climber)).
  - HAPE or HACE before puts a climber at high risk of altitude illness, moderate to severe AMS at medium risk.
  - Well-controlled asthma, mild COPD and diabetes likely add no risk; heart disease, moderate COPD and severe sleep apnoea need caution and a doctor who knows altitude; poorly controlled asthma, a heart attack or a stroke in the last 90 days, and class 3 obesity rule going high out.
  - With diabetes, altitude illness can bring on ketoacidosis, and not every glucometer reads true up high; with severe sleep apnoea, a climber goes high only with their CPAP and oxygen.
  - None of it changes the body yet: that comes with altitude illness in the game ([#37](https://github.com/albalaeff/Everest-Game/issues/37)).

## Questions for the doctor

No source in the library answers these. They wait for the doctor's review ([#93](https://github.com/albalaeff/Everest-Game/issues/93)):

- How fast does the Lake Louise score climb, hour by hour, above the altitude a climber is acclimatized to?
- How long can a climber with HACE at 8,000 m still walk down with help?
- Is a hyperbaric bag used at all at the South Col, above the UIAA's practical limit?
- How long do fingers take to freeze at −30 °C in a 50 km/h wind at 8,000 m? The game now freezes them by Canada's times for bare skin, 40 times slower in mittens, a fitted figure ([#272](https://github.com/albalaeff/Everest-Game/issues/272), [Simulation](Simulation#built-so-far)).

## In the repository

- [content/library.json](https://github.com/albalaeff/Everest-Game/blob/develop/content/library.json): the library.
- [content/facts/medicine.json](https://github.com/albalaeff/Everest-Game/blob/develop/content/facts/medicine.json): the records. The game reads every file in `content/facts/`.
- [docs/conventions/knowledge-base.md → The medical library](https://github.com/albalaeff/Everest-Game/blob/develop/docs/conventions/knowledge-base.md#the-medical-library): the rules.
