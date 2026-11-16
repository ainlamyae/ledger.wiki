# Health

Health tracks body mass, food, workouts and sleep, and turns them into a daily status, charts, a plan and optional AI reports. Everything reads the `Physique` tab (one row per day) plus your `Nutrition` and `Activity` catalogues.

**Address:** `/health/` · **Pages:** Chart, Physique, Nutrition, Activity, Insight, Tune, plus **Today** and **Workouts** shortcut tiles.

## Hub cards

- **Status** — today's energy budget: body mass (with its rolling average) against your healthy body mass, BMI, measured change per day, intake (TEI), digestion (TEF), activity burn (AEE), sleep deprivation (SD), the BMR chosen in Tune, maintenance (M), net balance (D) and an ETA to your healthy body mass.
- **Intake Macros** — protein, fiber, fat and carbohydrate against desired bands.
- **Physical Activity** — minutes and kcal for Cardio, NEAT and Strength.
- **Sleep** — window and duration against desired sleep.
- **Progress** — a body-mass bar toward your healthy body mass and a days bar to the forecast arrival date.

Rows read green when on the right side of the desired figure, red when not.

## Physique (daily log)

`/health/physique/` — one row per day.

- **📍 Today** opens today's entry (or a new one); **📝 Log** opens a blank day; **🧬 Micronutrients** shows nutrient totals over a range (1d to All) against daily reference amounts.
- The day form has **Day** (date, body mass, bed, wake), **Consumption** (one food per line, e.g. `200g chicken breast`) and **Workout** (one activity per line, e.g. `3 x 15 push ups`). Both suggest names as you type.
- **🧮 Calculate** prices every line: known foods from your Nutrition catalogue, new ones through USDA or your AI provider; workouts from the Activity catalogue's MET values. It also merges duplicate lines and sorts them highest-calorie first. Nothing is written until **💾 Save**.
- `(<lines>)/2` or `(<lines>)*3` scales a group of lines for a shared portion or several servings.
- **📷 Scan** reads a meal photo and adds the foods it sees to Consumption.
- A new exercise is priced by AI; 💾 beside it adds it to your Activity catalogue.
- The form ends with **Consumption Breakdown**, **Workout Breakdown** and **Summary** cards. Summary shows each figure with its Desire, what Remains and a ✅/❌.
- Saving onto a day already logged **merges** into it rather than duplicating.
- **Patterns** are dateless templates (a meal you repeat); 📋 Duplicate turns one into today's entry.
- Select days and use the bulk **🧮 Calculate** to reprice many at once.
- Saving a body mass closer to your healthy body mass drops confetti; saving a day short of the desired deficit flashes a red warning.
- Each day's 🧬 view lists that day's nutrients against daily reference amounts.

## Nutrition (ingredient catalogue)

`/health/nutrition/` — one row per ingredient, with Protein Source Rotation on top.

- Fields: Group, Name, Protein %, Amount (grams first, e.g. `32g (1 scoop)`), Calories, Protein, Fiber, Fat, Carbohydrates, TEF, then micronutrients.
- A ticked value is **locked** and never overwritten.
- **🧲 Complete** lists USDA's top matches (generic and branded) with a % match; the one you pick fills the unlocked values, scaled to the Amount.
- **📷 Scan** reads a Nutrition Facts label photo; **📏 Norm** capitalizes the name and rescales to 100g.
- New ingredients can be banked straight from Calculate's breakdown.
- **Log** adds ticked ingredients to today's Consumption; **Update** renames or reprices an ingredient across every past day.

## Activity and Workouts

`/health/activity/` — the exercise catalogue, with Activity Rotation on top.

- One table: Category, Group, Activity, Muscle Group, Load, Amount and Rest. Add, edit, duplicate or delete rows in the app.
- **💪 Workouts** (`/health/activity/workouts/`) shows one tile per group (strength days, Cardio, NEAT). Each group page has a card per exercise with its figure, sets × reps and rest.
- Tap cards to pick them, then **📝** logs them into today's Physique row, priced like Calculate, with Undo.

## Chart

`/health/chart/` — every Health chart on one range: **1w, 1m, 3m, 6m, 1y, All**.

- **Daily Progress** heatmap of each day's Calorie Balance grade.
- **Body Mass** (readings, an L_p-day trend and calorie-implied trend), **Calorie Balance**, **Intake** (macros stacked to total intake), **Physical Activity** and **Sleep**.
- **🔍** shows detail charts: Caloric, Protein, Dietary Fiber, Fat and Carbohydrate Intake, Protein Source Rotation and Activity Rotation.
- Results use five grades: Beat, Met, Near, Short of and Missed desired.
- Legend entries switch series on and off; **📤** saves the page as an image.

## Insight (AI)

`/health/insight/` — seven modes, each its own page: **Plan**, **Wellness**, **Food**, **Micronutrient**, **Activity**, **Protein** and **Pattern**.

- Pick a range (1w to All). Choosing a mode shows exactly what would be sent; **🤖 Send to AI** sends it.
- **Prompt template** shows the full text sent.
- Micronutrient is built on measured USDA data rather than guesses; Plan checks whether your Tune plan is realistic; Pattern compares periods to see what drives fat loss.
- A mode not run for 30 days gets a red badge.

## Tune

`/health/tune/` — your plan's settings and the arithmetic behind every desired figure, in four cards: **Plan Choices**, **Variables**, **Equations** and **Calculations**.

- **Solve for** calories, healthy body mass, activity or weekly fat loss (kg or %).
- Choose the BMR basis: Mifflin-St Jeor, Katch-McArdle, calibrated (`BMR_cal`, from your own logged history), adapted (`BMR_adp`) or their average (`BMR_avg`).
- Choose lean body mass by Boer or U.S. Navy (neck, waist, hip).
- Edits are live and local until **Save** writes them to Settings; **Update** also recomputes every stored day's BMR.

Formulas: [Health Formula Reference](https://github.com/ainlamyae/ledger/blob/main/docs/health-formulas.md). Feature docs: [features/](https://github.com/ainlamyae/ledger/tree/main/docs/features) (`health-*.md`).
