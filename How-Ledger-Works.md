# How Ledger Works

## The short version

Ledger is a static web page. The page in your browser talks to Google's APIs with your own sign-in and reads and writes a spreadsheet you own. Every chart, total and filter is calculated in your browser from that spreadsheet.

```mermaid
flowchart TD
    App["Ledger in your browser<br/>(HTML / CSS / JavaScript on GitHub Pages)"]
    GIS["Google Sign-In"]
    Sheets["Google Sheets API"]
    YourSheet[("Your own spreadsheet")]
    Picker["Google Picker"]

    App -- "1. sign in" --> GIS
    GIS -- "2. access to one file" --> App
    App -- "pick a spreadsheet" --> Picker
    App -- "3. read / write" --> Sheets --> YourSheet

    App -. "your own key" .-> AI["Groq or OpenRouter (AI)"]
    App -. "your own key" .-> USDA["USDA FoodData Central"]
    App -. "your own keys" .-> Stocks["Twelve Data · Alpha Vantage · Finnhub"]
    App -. "no key" .-> Weather["Open-Meteo · BigDataCloud"]
```

## Signing in

- The app and its pages show before sign-in; a 🔑 button signs you in.
- The first time, Google's consent screen asks for access to **one file** only.
- After that, Ledger signs you in silently on each visit and renews access in the background about every hour.
- Before opening a form or saving, Ledger checks your sign-in is fresh, so a form left open for hours still saves.
- A failed sign-in shows no banner; the 🔑 button stays available.

## Choosing a spreadsheet

On first sign-in (or after **Switch spreadsheet** in the account menu):

- **Get the Template** makes a private copy of the template spreadsheet.
- **Select my Ledger** opens Google's file picker to choose an existing one.

Ledger remembers the file on this device. The account menu also offers **Rename Ledger file** and **Sign out**.

## Loading and saving

- Each page reads only the tabs it shows; reads are batched into a few requests.
- **No caching.** Every load and **Refresh data** reads the sheet directly, so a change made in Google Sheets shows on the next load.
- Every save writes straight to your sheet, then re-reads just the affected data. No page reload.
- Saving never closes a form; a toast confirms "Saved". Only ❌ (or Back, Esc) closes it.
- Stock prices are the one thing kept in the browser, so a symbol's history is fetched once and then topped up.
- **Clear cache** (account menu) reloads fresh copies of the app's files. Sign-in and preferences are kept.

## Addresses and navigation

Every section, page, form and row has its own address, so a reload, bookmark or shared link lands on the same view.

| Level | Example breadcrumb | Address |
|---|---|---|
| Home | Ledger | `/` |
| Section | Ledger / Health | `/health/` |
| Page | Ledger / Health / Physique | `/health/physique/` |
| View | Ledger / Health / Insight / Plan | `/health/insight/plan/` |
| Form | Ledger / Health / Physique / Log | `/health/physique/log/` |
| Row | Ledger / Health / Physique / 2026-10-17 | `/health/physique/2026-10-17/` |
| Sub-page | … / 2026-10-17 / Micronutrients | `/health/physique/2026-10-17/micronutrients/` |

- **Sections:** Health, Finance and Track each have a hub page: summary cards, then one tile per page. Other (Contacts, Settings) opens from the account menu.
- **Breadcrumb** at the top-left is the page heading; every step but the last links back up.
- **Forms are pages,** not pop-ups, and take the page's place under their own breadcrumb.
- **Wide screens (1180px and up):** a sidebar lists every section and page, with Contact, Refresh data, Clear cache, Settings, display switches and your account at its foot. Hide it with its button or Ctrl+. (⌘. on Mac).
- **Phone and tablet:** a bottom tab bar (Ledger, Health, Finance, Track). On a page, its actions replace the tab bar, ending with ❌.
- **Badges:** small red pills on tiles and breadcrumbs flag something due, e.g. `Log` (Physique not logged today), `3d` (Work Time), `28d` (Car Service), `31d` (stale transactions or Insight), a met stock alert.
- **Motion:** moving down a level slides up from the bottom, moving up slides down, and moving between pages on the same level slides sideways.
- The full tree of every page is in the [Site Map](https://github.com/ainlamyae/ledger/blob/main/docs/site-map.md).

## Optional services

| Service | Used for | Needs |
|---|---|---|
| Groq or OpenRouter (`AI_PROVIDER`) | Calculate, photo and label Scan, Health and Finance Insight, Market's AI read, pricing new exercises | Your own key |
| USDA FoodData Central | Ingredient lookups and micronutrient panels | Your own key |
| Twelve Data, Alpha Vantage, Finnhub | Stock prices, symbol search, news | Your own keys |
| Open-Meteo, BigDataCloud | Weather widget and city name | No key |

Nothing is sent to an AI provider until you click the button that uses it. See **[Privacy & Security](Privacy-and-Security)**.

## Versioning

- The footer shows the version, e.g. `Ledger v3.38.0`.
- Versions come from commit messages: `feat:` raises the minor number, `feat!:` the major, anything else the patch.
- Each commit also updates the [changelog](https://github.com/ainlamyae/ledger/blob/main/docs/changelog.md).

## Under the hood

Plain JavaScript, no framework and no build step. Every page uses the same `index.html`; section folders hold small stubs that load it. See [Architecture](https://github.com/ainlamyae/ledger/blob/main/docs/architecture.md), [Project Structure](https://github.com/ainlamyae/ledger/blob/main/docs/project-structure.md), [Caching](https://github.com/ainlamyae/ledger/blob/main/docs/caching.md) and [Versioning](https://github.com/ainlamyae/ledger/blob/main/docs/versioning.md).
