# Finance

The Finance section covers everyday spending, account balances, and a longer-range view of where your money goes.

## At a glance

Four summary cards sit at the top: **Net Worth**, **Monthly Cash Flow**, **Monthly Income**, and **Monthly Expenditure**. Expenditure also shows how it compares to your average over the previous three months, so you can tell at a glance whether a given month is running hot or cold. Income is shown for the current month alone, since income tends to arrive in lumps (a bonus, a contract) that would make an average look misleading.

## Transaction Log

A searchable, filterable, sortable table of every transaction. A few conveniences worth knowing about:

- **Autocomplete** — Payee, Description, and Category all suggest values from your history as you type, and you can still type something new.
- **Amount accepts arithmetic** — type `-32/2` or `=-9.97-1.30` and Ledger works it out for you, rounded to the cent.
- **A Tax button** — multiplies the typed amount by your tax rate (set in `Setting` as `TAX_RATE_PCT`, defaulting to 13%) and puts the result back in the box for you to check before saving.
- **Update the account balance** — on by default when logging a transaction, this adds the amount straight onto the selected account's balance as part of the same save, so the transaction and the balance it affects never drift apart. Ledger automatically turns this off (and explains why) when the account's balance is itself a formula, since adding to a formula would double-count it.
- **Bulk actions** — select multiple rows to edit or delete them together, and undo either action from a toast that appears right after.
- **Filters and export** — build a date range or an AND/OR filter across any field, and export exactly what's currently filtered to a CSV.

## Accounts & Portfolio

The Account panel lists every account with its institution, type, balance, and (where relevant) market value — plus a total row and a reconciliation check that flags if your recorded balances don't match your transaction history, so you can catch a missing or mistyped transaction early.

Above the table, a nested donut chart shows your portfolio allocation in two rings — first by account type (Chequing, Saving, Investment...), then by institution — so you can see both how your money is split by purpose and where it actually sits.

## Breakdown

A maintainable table behind the category charts: one row per category (and, optionally, per sub-type within it), each showing your spending over the last month, quarter, year, and all time. You can rename or reclassify categories here, and Ledger keeps their underlying formulas intact when you add or duplicate a row — the dollar figures themselves are always the spreadsheet's own calculation, never something Ledger overwrites.

## Charts

The **Financial Indicator** panel plots your net worth over time, a stacked view of spending by category with your income drawn as a line over the top (so "where did it go" and "was it more than came in" read off one chart), and grouped comparisons across the last month, quarter, year, and your whole history.

## Financial Insight (AI)

Click **Financial Snapshot** to build a plain-text preview of your net worth, cash flow, spending by category, and every account's balance versus market value — nothing is sent anywhere yet at this point, you're only looking at what would be sent. Optionally type a question, then click **Send to AI** to get a short written read: an overview, what's going well, what needs attention, an investment outlook, and concrete suggestions.

This feature is opt-in: it only runs once you've added your own Groq API key to the `Setting` tab, and only when you click Send to AI. See **[Privacy & Security](Privacy-and-Security)** for exactly what's included.
