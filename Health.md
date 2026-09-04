# Health

The Health section tracks body weight, food, exercise, sleep, and macros, and turns them into charts, targets, and an optional AI check-in. Everything here reads from the `Physique` tab of your spreadsheet — one row per day — plus your personal `Nutrition` and `Activity` catalogues.

## Today at a Glance

Four tiles sitting above everything else: **Calories**, **Protein**, **Fiber**, and **Activity**. Each shows what you've actually logged today against your target, colored green when you're on the right side of it and red when you're not — grey if you haven't logged anything yet. Protein and Fiber show as a range (a healthy band) rather than a single number, since both have a sensible minimum and, for fiber, a practical ceiling too.

## Logging your day — Physique

**Log** opens a form for today (or any date) where you record your body mass, bedtime and wake time, and free-text lists of what you ate and what you did:

- **Consumption** — one food per line, e.g. `200g chicken breast`. As you type, Ledger suggests names from your own ingredient catalogue.
- **Workout** — one activity per line, e.g. `3 x 15 push ups`.

Click **Calculate** and Ledger works out calories, protein, and the rest automatically: known ingredients are priced from your own catalogue, and anything new is looked up (locally matched first, then optionally cross-checked against the USDA database or estimated by AI, if you've enabled those). The same happens on the exercise side, using each movement's calorie cost from your `Activity` catalogue. Nothing is written to your sheet until you click **Save**.

Logging the same day twice doesn't create a duplicate row — Ledger merges the new entry into the existing one, combining your food and workout lists and recalculating the totals.

A **Micronutrients** view, available from each day's row, shows that day's real nutrient totals (vitamins, minerals, and more) pulled from the USDA database, compared against standard daily reference amounts.

## Nutrition catalogue

Your personal list of ingredients, each with its calories, protein, and — once pulled — a full nutrient panel from the USDA database. New ingredients are added automatically the first time you log them; you can also add, edit, merge duplicates, or organize them into classifications (Dairy, Grain, Poultry, ...) to make your reports easier to read. A **Log** button lets you tick ingredients here and send them straight to today's food log, so you only have to type the amount.

## Activity Plan

A checklist-style workout plan — strength exercises grouped by muscle group, plus cardio and general movement (NEAT). Tick off what you did, click **Log**, and it's appended to today's entry without opening a separate form. An illustrated **Guide** shows each exercise's target muscle, sets/reps, and rest time, with an animated demonstration where available. The whole catalogue is editable in-app, so you can add your own exercises or adjust the numbers Ledger uses to estimate their calorie burn.

## Charts

All of the following live in the **Health Indicator** panel and share one adjustable date range:

- **State Trend & Forecast** — your smoothed weight trend and a projection toward your target weight, with an estimated arrival date.
- **Body Mass** — a bar per weigh-in, colored by whether it's moving the right direction.
- **Calorie Balance** — what you ate minus what your body burned that day, scored against your target deficit or surplus.
- **Physical Activity** — minutes spent per activity type, and calories burned.
- **Caloric Intake**, **Protein Intake**, **Fiber Intake**, **Fat Intake** — each plotted against a target (a line, or a shaded healthy band).
- **Sleep** — bedtime-to-wake-time bars, colored by how well they match your target hours.
- **Protein Source Rotation** — which foods you're actually getting your protein from, against a rotation plan you set, so you're not leaning on the same one or two sources every day.

Every chart also marks each week with a short dashed segment, so a target you're quietly drifting away from over several days is easy to spot next to the day-by-day detail.

## The Formula Playground

Click **Tune** on the Health Indicator heading to open it. This is where your calorie target, activity target, and macro bands actually come from — every input (height, age, sex, current weight, target weight, activity level, desired pace of change) and every formula that turns them into a daily number, laid out so you can see the whole calculation rather than trust a black box. You can solve for whichever piece you don't already know — for example, "given my target weight and desired timeline, what should my calories be?" — and everything updates live as you adjust the numbers. Nothing is saved until you click **Save**.

If you're curious about the exact math (BMR equations, the weight-loss forecast model, how the protein/fiber/fat bands are derived), the full formula reference lives in the [project README](https://github.com/ainlamyae/ledger#health-formula-reference).

## Health Insight (AI)

An opt-in panel with six modes — **Wellness**, **Food**, **Micronutrients**, **Activity**, **Protein Sources**, and **Health Plan** — each of which builds a plain-English report from your logged data. Clicking a mode never sends anything by itself; it only shows you a preview of exactly what would be sent. Click **Send to AI** to actually generate the report.

- **Wellness** compares your selected date range to the period before it.
- **Food** groups everything you ate by classification and summarizes calories, protein, and other macros.
- **Micronutrients** is the one mode built on real numbers rather than AI guesswork — it totals your actual USDA-sourced nutrient intake and asks the AI to judge whether you're getting enough, against standard daily targets.
- **Activity** looks at training volume and which muscle groups have been neglected.
- **Protein Sources** checks how well your actual eating matched your protein rotation plan.
- **Health Plan** reviews your saved targets from the Formula Playground and tells you whether the plan itself is realistic, given how you're actually logging.

This feature requires your own Groq API key, set on the `Setting` tab — see **[Privacy & Security](Privacy-and-Security)** for exactly what data each mode sends.
