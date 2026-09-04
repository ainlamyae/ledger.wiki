# Your Spreadsheet

Ledger stores everything in one Google Sheet, organized into tabs. Each tab is one topic — transactions, accounts, health logs, and so on. This page describes what each tab holds, in case you ever need to look at, fix, or extend your data by hand.

Some tabs come pre-built in the template; others (`Physique`, `Nutrition`, `Activity`) you add yourself if you want to use the Health features, since they're more involved and not everyone needs them.

## Finance tabs

### `Transaction`
One row per transaction.

| Column | Contents |
|---|---|
| Date | When it happened |
| Account | Must match a name in `Account` |
| Payee | Who you paid or were paid by |
| Category | Must match a category in `Breakdown` |
| Description | Optional detail |
| Amount | Positive = income, negative = expense |

### `Account`
One row per account (chequing, savings, credit card, investment, etc.), holding its institution, type, current balance, and — where it differs — its market value. A total cell at the top sums your net worth automatically. You can put your own formulas in the Balance or Market Value cells (for example, one that pulls a live stock price); Ledger preserves them instead of overwriting them with a plain number.

### `Statement` and `Breakdown` *(formula-driven — don't edit by hand)*
These two tabs calculate themselves from `Transaction`, using spreadsheet formulas already built into the template: `Statement` rolls transactions up into monthly income/expense/savings totals, and `Breakdown` splits spending by category and by a "Type" you can optionally tag onto a transaction's description. Ledger's charts and the Breakdown panel read from these, but only ever write to their two label columns (Category and Type) — the money columns stay the sheet's own arithmetic, always.

## Health tabs

*(Not included in the template by default — add these if you want to use Ledger's Health section.)*

### `Physique`
One row per **day**. This is the single tab every health chart, tile, and AI report reads from.

| Column | Contents |
|---|---|
| Date | One row per day — saving a second entry for the same day merges into the existing row rather than duplicating it |
| Bedtime / Wake-up Time | Used to chart sleep |
| Body Mass | Your weight for the day |
| Consumption | What you ate, one item per line, free text |
| Workout | What you did, one activity per line, free text |

Everything else on this tab — calories, protein, fiber, fat, carbohydrates, digestion cost, active minutes, calories burned — is filled in automatically when you click **Calculate**, which reads your Consumption and Workout text and looks each item up.

### `Nutrition`
Your personal ingredient catalogue — one row per food you've logged before, with its calories, protein, and (optionally) fiber, fat, carbohydrate and a full micronutrient panel pulled from the USDA database. New ingredients are added automatically the first time you log something Ledger hasn't seen before, so this table builds itself as you go; you can also edit it directly, or classify ingredients into groups (Dairy, Grain, Poultry...) to organize your Food reports.

### `Activity`
Your personal exercise catalogue — one row per movement (an exercise, a walk, a stretch), each with its category, target muscle group, and the numbers Ledger needs to estimate calories burned. This drives the Activity Plan's checklists and the illustrated exercise guide.

## Time Tracker tab

### `eTimeSheet`
One row per work day: company, date, start/end time, break length, computed duration, and an optional task note. A weekday with a note but no times reads as a holiday; one with neither reads as a missed entry, which is what powers the "log your time" reminder banner.

## Other tabs

### `Travel`
One row per border crossing — country, port, arrival or departure, date and time. Ledger pairs arrivals with departures automatically to build your travel history and time-per-country charts.

### `Application`
Tracks visa/immigration-style applications as a header row (type, application number) followed by its own status-update rows underneath, which Ledger renders as an expandable card per application.

### `Contact`
One row per contact — names, phone numbers, emails, address, birthday, and notes. Supports search, bulk export to a CSV your phone or email client can import, and merging duplicates.

### `Setting`
A simple Key / Value / Notes table for anything you want to configure — from your height and target body mass, to your own API keys for the optional AI and nutrition features, to display preferences. If a setting is left blank or missing, Ledger falls back to a sensible default. See **[FAQ & Troubleshooting](FAQ-and-Troubleshooting)** for the most commonly-used keys.

## A note on editing directly

Everything above can be edited two ways: through Ledger's own forms, or directly in Google Sheets. Both are safe — Ledger always re-reads the sheet rather than assuming its own copy is current. The one thing to be careful of is the two formula-driven tabs (`Statement`, `Breakdown`): don't overwrite their formula cells with typed numbers, or they'll stop updating themselves.
