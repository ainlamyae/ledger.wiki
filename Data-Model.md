# Your Spreadsheet

Ledger stores everything in one Google Sheet, one tab per topic. This page summarizes each tab in case you want to view, fix or extend your data by hand. The full column-by-column reference is [docs/data-model.md](https://github.com/ainlamyae/ledger/blob/main/docs/data-model.md).

- **Template tabs** come with the template copy.
- **Add yourself** tabs (`Physique`, `Nutrition`, `Activity`, `Contact`) need the tab and its header row if you want those features.
- **Created by the app** tabs (`LeetCode`, `Watchlist`, `Trade`, `Analysis`) appear on the first save.
- Physique, Nutrition and LeetCode find columns by **header name**, so their column order can change.

## Finance

| Tab | One row per | Columns |
|---|---|---|
| `Transaction` | transaction | Date, Account, Payee, Category, Description, Amount (positive income, negative expense). A `Type - ` prefix on Description drives the Type donuts; `@<km>km` on a Transportation row feeds Car Service |
| `Account` | account | Account, Institute, Type, Balance, Market Value (optional), Payment Day (optional). Net Worth total in `D1`. Your own formulas are kept on edit |
| `Statement` | month | *Formula-driven.* Income, Expenses, one column per category, Saved, Cumulative |
| `Breakdown` | category × type | *Formula-driven.* Category, Type, Last Month, Last Quarter, Last Year, Lifelong. The app writes only Category and Type |
| `Watchlist` | stock | Symbol, Name, Exchange, Currency, Notes, Alerts. *Created by the app* |
| `Trade` | buy, sell or split | Date, Account, Symbol, Action, Quantity, Price, Fees, Currency, Notes, FX to CAD. *Created by the app* |
| `Analysis` | AI read | Date, Symbol, Verdict, Score, Close, Stop, Report. *Created by the app*, append-only |

## Health

| Tab | One row per | Columns |
|---|---|---|
| `Physique` | day | Date, Body Mass, Derived, Bed, Wake, Sleep, Deprivation, Consumption, Breakdown, TEI, Protein, Dietary Fiber, Fat, Carbohydrate, TEF, Workout, Duration, AEE |
| `Nutrition` | ingredient | Group, Name, Amount, Calories, Protein, Fiber, Fat, Carbohydrate, TEF, Percent, Micronutrients |
| `Activity` | exercise | Category, Group, Name, Unit, Sets x Reps/Rest, Image, MET, Muscle Group, Weight (shown as Load), Weekly Desired |

Notes on `Physique`:

- You type Date, Body Mass, Bed, Wake, Consumption and Workout. Calculate fills Breakdown and the totals; Sleep, Deprivation and Derived (the day's BMR figures and body-mass trend) are computed on save.
- A blank Date marks a reusable **Pattern** row, which never reaches a chart.
- Saving onto a date already logged merges into that row.

`Nutrition`'s Percent is the ingredient's share of desired protein (blank leaves it out of Protein Source Rotation). `Activity`'s Weekly Desired is desired sessions per week for that group.

## Track

| Tab | One row per | Columns |
|---|---|---|
| `LeetCode` | solve | Date, Problem, Category, Difficulty, LeetCode, NeetCode Page, YouTube Video, Duration, Notes. *Created by the app* |
| `eTimeSheet` | work day | Company, Date, Day, Start, End, Break, Duration, Task |
| `Travel` | border crossing | Country/City, Port, Type (Arrival/Departure), Via, Date, Time, Reason, Detail |
| `Application` | header or update | Delay, Date, Action, Type, App Number. A row with Type and App Number starts an application; rows below it are its updates |

Car Service has no tab; it reads `Transaction`.

## Other

| Tab | One row per | Columns |
|---|---|---|
| `Contact` | contact | Names, prefix, tags, birthday, three phones, two emails, address, links, note (A–U) |
| `Setting` | setting | Key, Value, Notes. Missing keys fall back to defaults; obsolete keys are removed on load |

## Editing directly

You can edit any tab in Google Sheets; Ledger reads the sheet fresh on every load. Avoid typing numbers over the formula cells in `Statement` and `Breakdown`, or they stop updating. Tab names are set in one place, `assets/script/config.js`.
