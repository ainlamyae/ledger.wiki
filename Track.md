# Track

Track holds LeetCode practice, work hours, car maintenance, travel and applications.

**Address:** `/track/` · **Pages:** LeetCode, Work Time, Car Service, Travel, Application.

## LeetCode

`/track/leetcode/` — the NeetCode 250 roadmap, ticked off from the solves you log.

- **Progress** card: solved and left, video hours watched, and a finish date at last week's pace.
- **Daily Progress** heatmap since your first solve, each day showing its solve count.
- **Roadmap** graph of NeetCode's categories with per-category progress; click a node to open its category.
- **Category tables** list each problem with difficulty, video duration and buttons for the 🎥 YouTube video, 📄 NeetCode page and 🔗 LeetCode problem.
- **Cheat Sheet** of Python used across the solutions, by category; 🖨️ prints it on one page.
- **📝 Log** a solve (date, problem, category, difficulty, links, duration, notes). The `LeetCode` tab is created on the first save.
- A red badge shows how many solves today still owes against your last 7 days' average.
- Progress counts only problems you log, so it can differ from LeetCode's own total.

## Work Time

`/track/work-time/` — hours worked per company.

- **📝 Log** a day: company, start, end, break and an optional task note, with a live duration preview. Company defaults to the last one used.
- Charts of arrival, departure and hours worked, plus an overtime summary by week, month, year and total.
- A red `3d` badge flags unlogged weekdays; optional daily browser notification (account menu → **Enable notifications**).
- A weekday with a note but no times counts as a holiday.

## Car Service

`/track/car-service/` — no tab of its own; it reads **Transportation** transactions whose description carries the odometer, e.g. `Service Oil Change @28902km`.

- An odometer chart with a forecast and past and upcoming services.
- **Predicted** and **Done** tables. Each prediction names its source: the manufacturer's schedule, the insurer's winter-tire dates (on by 1 Dec, off after 31 Mar), or your own history.
- A service due within 30 days shows a badge such as `28d` (or `-3d` when overdue), with an optional daily notification.

## Travel

`/track/travel/` — one row per border crossing (country, port, arrival or departure, date, time, reason).

- Arrivals are paired with departures; an open arrival counts up to today.
- **Time Spent by Country** flag tiles and a **Countries Visited** world map above the table.

## Application

`/track/application/` — visa, immigration or similar applications as expandable cards, grouped **Ongoing** and **Closed**, each with its status history. Searchable.

More: [track.md](https://github.com/ainlamyae/ledger/blob/main/docs/features/track.md), [time-tracker.md](https://github.com/ainlamyae/ledger/blob/main/docs/features/time-tracker.md).
