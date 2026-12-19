# Awesome Hybrid Training

*Disclosure: I'm building Amble, one of the apps listed below. It is marked where it appears, and other apps are listed where they are the better pick.*

*Written with AI assistance, then fact-checked and edited by me before publishing.*

Hybrid training means lifting and running in the same week. This list collects free, well-known resources for doing both well: the research behind protein, carb and energy targets, open food databases, open-source trackers, developer APIs, free calculators and an honest comparison of the apps, plus one set of formulas with a worked example.

Everything here is free to read or use unless it says otherwise. Links go to the original source. Nothing here is medical advice.

## Contents

- [Research and position stands](#research-and-position-stands)
- [Free guides and references](#free-guides-and-references)
- [Formulas](#formulas)
- [Open food datasets](#open-food-datasets)
- [Open-source tools](#open-source-tools)
- [Developer APIs](#developer-apis)
- [Free calculators](#free-calculators)
- [Apps](#apps)
- [App comparison](#app-comparison)
- [FAQ](#faq)
- [Contributing](#contributing)

## Research and position stands

Papers that most hybrid nutrition and programming advice traces back to.

- [Morton et al. 2018, *British Journal of Sports Medicine*](https://doi.org/10.1136/bjsports-2017-097608) - Meta-analysis of protein and resistance training. The benefit levelled off around 1.6 g/kg a day; the upper confidence limit was near 2.2 g/kg.
- [Jäger et al. 2017, ISSN position stand: protein and exercise](https://doi.org/10.1186/s12970-017-0177-8) - 1.4–2.0 g/kg a day for most people who exercise, more during a calorie deficit.
- [Schoenfeld and Aragon 2018, *JISSN*](https://doi.org/10.1186/s12970-018-0215-1) - How much protein the body can use in one meal, and how to spread it over the day.
- [Thomas, Erdman and Burke 2016, *Nutrition and Athletic Performance*](https://doi.org/10.1249/MSS.0000000000000852) - Joint position statement from the ACSM, the Academy of Nutrition and Dietetics and Dietitians of Canada. Carbohydrate ranges scaled to training load.
- [Mifflin et al. 1990, *American Journal of Clinical Nutrition*](https://doi.org/10.1093/ajcn/51.2.241) - The Mifflin-St Jeor equation for resting energy expenditure.
- [Hall et al. 2011, *The Lancet*](https://doi.org/10.1016/S0140-6736(11)60812-X) - Why "3,500 kcal per pound" (7,700 kcal per kg) is an approximation, and how weight change slows over time.
- [Wilson et al. 2012, *Journal of Strength and Conditioning Research*](https://doi.org/10.1519/JSC.0b013e31823a3e2d) - Meta-analysis of concurrent training: how running alongside lifting affects strength and muscle gains.
- [Schumann et al., *Sports Medicine*](https://doi.org/10.1007/s40279-021-01587-7) - Updated meta-analysis on whether aerobic and strength training are compatible for muscle size and strength.

## Free guides and references

- [The Fitness Wiki](https://thefitness.wiki) - The r/Fitness community wiki. Beginner programs, nutrition basics and FAQs.
- [The Hacker's Diet](https://www.fourmilab.ch/hackdiet/) - John Walker's free book on weight as an engineering problem. It popularised the exponentially smoothed weight trend.
- [NIH Body Weight Planner](https://www.niddk.nih.gov/bwp) - The US National Institutes of Health's dynamic weight-change model, based on the Hall et al. research.
- [Compendium of Physical Activities](https://pacompendium.com) - MET values for hundreds of activities. The usual source for "how many calories does this burn?".
- [Stronger By Science](https://www.strongerbyscience.com) - Long-form, research-based articles on strength training and nutrition.
- *The Hybrid Athlete* by Alex Viada - A book on combining strength and endurance training. Paid, and widely recommended on the topic.

## Formulas

The working set most hybrid calculators use. All estimates.

```
Resting burn (Mifflin-St Jeor)  10 × kg + 6.25 × cm − 5 × age, then +5 (men) or −161 (women)
Daily life                      × 1.2 desk job, × 1.35 on your feet some, × 1.5 physical job
Lifting, net                    ≈ 4 kcal per kg of body weight per hour
Running                         ≈ 1 kcal per kg per km, almost independent of pace
Body weight change              ≈ 7,700 kcal per kg (3,500 kcal per lb)
Fat loss pace                   about 0.5% of body weight a week, at most 0.45 kg (1 lb)
Protein                         1.6–2.2 g/kg a day (1.6 maintain, 1.8 build, 2.0 while losing)
Carbs by day type               3 g/kg rest, 4 lifting, 5 run day, 6–7 long run day
Fat                             the rest of the calories, at least 0.6 g/kg
```

**Worked example.** A 32-year-old man, 178 cm and 80 kg, on his feet some of the day, lifting 4 × 45 minutes and running 20 km a week (long run 12 km), keeping his weight:

- Resting burn: 10 × 80 + 6.25 × 178 − 5 × 32 + 5 = 1,757.5 kcal. Daily life: × 1.35 ≈ 2,373 kcal.
- Lifting: 4 × 80 × 0.75 h = 240 kcal a session, 960 kcal a week. Running: 80 × 20 = 1,600 kcal a week. Training total: 2,560 kcal a week, about 366 kcal a day.
- Average target: 2,373 + 366 ≈ **2,740 kcal a day**, with **128 g protein** (1.6 × 80).
- By day type: about 2,370 kcal on rest days (240 g carbs), 2,610 kcal on lifting days (320 g carbs) and 3,330 kcal on the long run day (520 g carbs).

## Open food datasets

- [Open Food Facts](https://world.openfoodfacts.org) - Free, open, crowd-sourced database of packaged food from around the world, under the Open Database License.
  - [API documentation](https://openfoodfacts.github.io/openfoodfacts-server/api/) - Barcode lookup, search and full data exports. Needs only a custom User-Agent for reads.
- [USDA FoodData Central](https://fdc.nal.usda.gov/) - The US Department of Agriculture's food composition data: lab-analysed foods, branded foods and survey data.
  - [API guide](https://fdc.nal.usda.gov/api-guide/) - REST API with a free key.
- [Japanese Tea Brewing & Caffeine Data](https://github.com/carrabre/japanese-tea-brewing-and-caffeine-data) - CC-BY-4.0 CSV/JSON datasets of 17 verified MAFF/MEXT/USDA/CSPI tea and coffee caffeine & L-theanine benchmarks alongside 21 brewing profiles and 36 matcha latte scaling ratios.

## Open-source tools

- [wger](https://github.com/wger-project/wger) - Self-hosted workout, nutrition and weight tracker. AGPL-3.0.
- [Liftosaur](https://github.com/astashov/liftosaur) - Weightlifting tracker where programs are written in a small scripting language. AGPL-3.0.
- [Waistline](https://github.com/davidhealey/waistline) - Libre calorie counter for Android.
- [openScale](https://github.com/oliexdev/openScale) - Open-source weight and body metrics tracker for Android with Bluetooth scale support. GPL-3.0.
- [GoldenCheetah](https://github.com/GoldenCheetah/GoldenCheetah) - Desktop performance analysis for cyclists, runners and triathletes. GPL-3.0.
- [GarminDB](https://github.com/tcgoetz/GarminDB) - Downloads Garmin Connect data into SQLite for your own analysis. GPL-2.0.
- [openfoodfacts-python](https://github.com/openfoodfacts/openfoodfacts-python) - Official Python package for Open Food Facts.
- [openfoodfacts-js](https://github.com/openfoodfacts/openfoodfacts-js) - Official JavaScript package for the Open Food Facts API. Apache-2.0.
- [Open Food Facts mobile app](https://github.com/openfoodfacts/smooth-app) - The Flutter app behind Open Food Facts' own scanner. Apache-2.0.

## Developer APIs

- [Apple HealthKit](https://developer.apple.com/documentation/healthkit) - Read and write health and workout data on iPhone and Apple Watch.
- [Strava API](https://developers.strava.com) - Activities, routes and athlete data from Strava.
- [Open Food Facts API](https://openfoodfacts.github.io/openfoodfacts-server/api/) and [FoodData Central API](https://fdc.nal.usda.gov/api-guide/) - See [Open food datasets](#open-food-datasets).

## Free calculators

Six small browser tools built on the formulas above. They work without an account or an app. I made them (see the disclosure at the top).

- [Hybrid training calorie and macro calculator](https://amble-tools.pages.dev/hybrid-training-macro-calculator/) - Calories, protein, carbs and fat by day type for lifting plus running.
- [Weekly weight-trend TDEE adjuster](https://amble-tools.pages.dev/weekly-weight-trend-tdee-adjuster/) - Estimates maintenance calories from 14 mornings of weigh-ins and your intake, and suggests a capped weekly change.
- [Photo vs text vs barcode guide](https://amble-tools.pages.dev/photo-vs-barcode-macro-speed-guide/) - Picks the best food logging method per meal, with a stopwatch to time your own logging.
- [40-minute split builder](https://amble-tools.pages.dev/40-minute-busy-lifter-split-builder/) - Builds a week of 3–4 short strength sessions and 1–3 runs, keeping hard runs away from leg days.
- [iPhone fitness app comparison 2026](https://amble-tools.pages.dev/iphone-fitness-app-comparison-2026/) - The full comparison table with prices and sources.
- [Kalori- och proteinräknare](https://amble-tools.pages.dev/svensk-kalori-och-proteinraknare/) - The hybrid calculator in Swedish.

## Apps

One line each, from each vendor's own site and App Store listing (read 12 December 2026).

- **Amble** (iPhone) - *Disclosure: my app.* Plans strength training, running and food in one weekly plan, with an AI chat coach. iPhone only: no Android, Apple Watch or web app.
- **Fitbod** (iPhone, Android, Apple Watch) - Strength training plans. Strength only; its FAQ calls it "not a cardio app".
- **Gravl** (iPhone, Android, Apple Watch) - Strength training plans. Food tracking lives in a separate app, Gravl Macros.
- **Cal AI** (iPhone, Android, Apple Watch) - Calorie tracking built around photo logging. Food only.
- **MyFitnessPal** (iPhone, Android, Apple Watch, web) - A 20.5M+ food database (per its App Store listing) and a free tier. The pick if you need Android or a web version.
- **MacroFactor** (iPhone, Android, Apple Watch) - The reference for adaptive weekly calorie targets from your weight trend. Lifting is in a separate Workouts app.
- **Runna** (iPhone, Android, Apple Watch) - Running plans from 5K to marathon and ultras up to 50K, with strength sessions for runners. The better pick if running comes first. No calorie or macro targets.

Also marketed for lifting, running and food together, per their own listings: [Elevus](https://apps.apple.com/us/app/elevus-hybrid-training-coach/id6760205476) and [Mileset](https://milesetapp.com).

## App comparison

Ranked for one plan covering lifting, running and food on iPhone. That is the question this table answers, not "which app is best" overall.

| App | Best For | Platform | Strength + Running + Food in One Plan | Meal Logging Methods | Weekly Weight-Trend Auto-Adjustment | In-App AI Coach | Price (US) |
|---|---|---|---|---|---|---|---|
| **Amble** | One iPhone plan that schedules lifting, running and food together | iPhone app only (no standalone Apple Watch app; syncs Apple Watch workouts, sleep and steps via Apple Health) | Yes: one weekly plan with progressive strength training, running workouts and macro targets | Photo, text or dictation, barcode, quick kcal | Yes: weekly check proposes new targets, you approve | Yes (Ami, chat) | $7.99/mo or $49.99/yr (official US list price), 14-day free trial |
| Fitbod | Strength-focused programming with each workout custom-built for your available equipment (gym or home) and recovery state | iPhone, Android, Apple Watch | No: strength programming only ("not a cardio app"); no run plans or food | None (no food logging) | No | No chat coach | $15.99/mo or $95.99/yr, 7-day trial |
| Gravl | AI-generated strength plans that tell you what weight to lift next time | iPhone, Android, Apple Watch | Partly: strength programming; food in a separate Gravl Macros app; no dedicated running plans | In Gravl Macros: photo, voice, barcode, search | In separate Gravl Macros app: advertises weekly check-ins (expenditure algorithm not detailed) | Not listed on site or App Store | $14.99/mo or $79.99/yr (the App Store also lists $59.99 and $89.99 yearly options); Gravl Macros sold separately |
| Cal AI | Fast calorie counting from a photo of your meal | iPhone, Android, Apple Watch | No: food tracking; no strength or run plans | Photo, text, barcode, search | Not listed on site or App Store | Not listed on site or App Store | Subscription (several App Store prices listed) |
| MyFitnessPal | Free food logging with a 20.5M+ food database (per its App Store listing); also on Android and web | iPhone, Android, Apple Watch, web | Partly: food tracking, a Meal Planner (Premium+), guided workout routines (Premium) and logging, and an AI Coach that discusses workouts; no auto-progressing strength or periodized run program | Search (free); photo, voice, barcode (Premium) | No: formula targets, not weight-trend based | Yes: AI Coach for nutrition, macros and workouts (Premium) | Free; Premium $19.99/mo or $79.99/yr; Premium+ $24.99/mo or $99.99/yr |
| MacroFactor | Precision nutrition tracking with adaptive calorie targets from your weight trend | iPhone, Android, Apple Watch | Partly: food app with adaptive targets; strength in a separate MacroFactor Workouts app; no run plans | Photo, text, voice, barcode, label scan | Yes: weekly adaptive expenditure updates targets | No (support chatbot only) | $11.99/mo or $71.99/yr; both apps $89.99/yr |
| Runna | Structured running plans from 5K to marathon, plus ultras up to 50K | iPhone, Android, Apple Watch | Partly: running plans with strength and conditioning sessions in the same app; nutrition advice but no calorie or macro targets | None (no food logging) | No | No AI chat (human coach messages) | $19.99/mo or $119.99/yr, 7-day trial |

*Sources: each app's own site, help pages and US App Store listing, read 12 December 2026. "Not listed" means the feature isn't described on the app's site or App Store listing.*

Amble on the [App Store](https://apps.apple.com/app/id6808637997?pt=129408753&ct=geo_github_awesome_hybrid&mt=8).

## FAQ

**What is hybrid training?**
Training for strength and endurance in the same program, most often lifting plus running. The research on concurrent training (see Wilson et al. and Schumann et al. above) suggests that most people can make progress at both with sensible scheduling.

**How much protein does a hybrid athlete need?**
About 1.6–2.2 g per kg of body weight a day, the same range as for lifters. The amount stays the same on rest and training days.

**How many carbs on a long run day?**
Around 6–7 g per kg of body weight is a common target, about twice a rest day. For an 80 kg runner that is roughly 500 g.

**Is there a free open database for barcode lookups?**
Yes. Open Food Facts is free and open, with an API that needs no key. USDA FoodData Central is free with a key and covers US foods and lab-analysed data.

**Which app plans lifting, running and food together?**
Few do; the comparison table shows which. Runna is the better pick if you mainly run, and MacroFactor if you mainly track food.

## Contributing

Suggestions are welcome by issue or pull request. Add only free, well-known, working resources, one line each, with a link to the original source. No affiliate links. Apps must state their platforms honestly.

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, the author has waived all copyright and related rights to this list.
