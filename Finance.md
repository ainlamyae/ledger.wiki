# Finance

Finance covers spending, account balances, investments and the stocks you follow.

**Address:** `/finance/` · **Pages:** Chart, Transaction, Account, Portfolio, Watch List, Insight (with Market and Snapshot).

## Hub cards

- **Net Worth**, **Monthly Cash Flow**, **Monthly Income** and **Monthly Expenditure**.
- Expenditure also shows the average of the previous three months. Income shows this month only, since it arrives in lumps; its average is on the hover.

## Transaction

`/finance/transaction/` — a searchable, sortable, paginated log of every transaction.

- **📝 Log** adds one. Payee, Description and Category suggest values from your history.
- **Amount** accepts arithmetic (`-32/2`, `=-9.97-1.30`). Positive is income, negative is an expense.
- **Tax** multiplies the amount by `TAX_RATE_PCT` (default 13%) for you to check before saving.
- **Update the account balance** (on by default) moves the account's Balance in the same save, and reverses it correctly on edits. It turns itself off when the Balance is a formula.
- Rows from one receipt are grouped with a line and a blue total row.
- Filter by search, payee and category, or build a date range and AND/OR filter; export what's filtered as CSV.
- Select rows to **Bulk Edit** or delete, with Undo. Hold 📋 on a row to append several copies at once.
- Saving an income transaction fires confetti. A `31d` badge appears when the newest transaction is over 30 days old.

## Account

`/finance/account/` — every account with institution, type, Balance and optional Market Value and Payment Day.

- A three-ring allocation donut (type, institution, account) sits above the table, with a Total row.
- **Reconciliation** compares recorded balances with your transaction history; a badge such as `A<T $13` flags a gap.
- **Payment Day** (e.g. a credit card's) shows a red `Pay 3d` badge for three days if the balance is still unpaid.
- **🔀 Transfer** moves money between two accounts' balances, with an option to pay off the destination in full.
- Formulas you put in account cells are preserved when you edit an account.

## Chart

`/finance/chart/` — range buttons **3m, 6m, 1y, 5y, All**.

- Cumulative Net Worth, Category Expenditure Trend (stacked spending with income as a line), period comparisons and category donuts.
- **Spending Breakdown by Type**: one donut card per category, using the `Type - ` prefix on a transaction's description.
- **📤** saves the page as an image.

## Portfolio

`/finance/portfolio/` — your trade log and what it's worth today, in CAD.

- **📝 Log** a Buy, Sell or Split, tagged with an account.
- Cards: Market Value, Cost Basis, Unrealized and Realized gain.
- Charts of gain/loss and market value against cost; tables for Holdings, By Account and Trades.
- Cost uses average cost (ACB), fees included. USD trades store their own exchange rate.
- Optional **🔄 Update Market Value** writes holdings into the Account tab (`PORTFOLIO_WRITE_MARKET_VALUE` = 1).

## Watch List

`/finance/watchlist/` — stocks you follow, with close and 1d / 1m / 1y change.

- **➕ Add** with symbol search: `AAPL` (US), `SHOP.TO` (TSX), `XYZ.V` (TSXV).
- **Alerts** per stock: close below or above a price, below or above the long-term average, or below the trailing stop. A met alert shows a red badge (e.g. `AC.TO<20.16`); ✅ dismisses it.

## Market

`/finance/market/` (its tile is on the Insight page) — one stock in depth.

- Chart from 1d to All with SMA200, 52-week high, trailing stop and the market benchmark.
- A rule-based **verdict** (Favourable, Mixed or Unfavourable) from trend, momentum, relative momentum and 52-week-high checks.
- Risk figures, levels (trailing stop, entry stop, position size) and recent news.
- **🤖 Send to AI** for a written read, saved to the `Analysis` tab; suggested alerts can be applied with 📌.
- Not financial advice; every report says so.

## Breakdown

`/finance/breakdown/` (no tile at present) — the `Breakdown` tab as a table: one row per category and type, with Last Month, Last Quarter, Last Year and Lifelong spend. Only the Category and Type names can be edited; the amounts stay the sheet's own formulas.

## Insight

`/finance/insight/` — **Snapshot** previews net worth, cash flow, spending by category and each account's Balance vs Market Value. Add an optional question in the **Ask** card, then **🤖 Send to AI** for an overview, what's going well, what needs attention, an investment outlook and suggestions. Nothing is sent before that click.

Watch List, Market and Portfolio need free stock-data keys: see [Stock Data Setup](https://github.com/ainlamyae/ledger/blob/main/docs/stock-data-setup.md). More: [finance.md](https://github.com/ainlamyae/ledger/blob/main/docs/features/finance.md), [finance-market.md](https://github.com/ainlamyae/ledger/blob/main/docs/features/finance-market.md), [finance-portfolio.md](https://github.com/ainlamyae/ledger/blob/main/docs/features/finance-portfolio.md), [finance-watchlist.md](https://github.com/ainlamyae/ledger/blob/main/docs/features/finance-watchlist.md).
