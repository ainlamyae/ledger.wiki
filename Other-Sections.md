# Contacts, Settings & Home

Contacts and Settings form the **Other** section (`/other/`). It has no tab or home card of its own: both open from the account menu (or the sidebar's bottom panel on a wide screen).

## Contact

`/other/contact/` — a searchable, paginated address book: names, phones, emails, address, birthday, links and notes.

- **➕ Add**, edit or delete contacts; select several to merge duplicates or delete.
- Export selected contacts as CSV for Google/phone (📱) or Outlook (📧).

## Settings

`/other/settings/` — the `Setting` tab as a Note / Key / Value table.

- Tabs, each with its own address: **AI & Keys** (default), **AI Responses**, **Health**, **Display** and **All**.
- **➕ Add** a key, or open a row to edit it (`/other/settings/<key>/`). Every key gets a default note explaining it.
- Keys ending `_API_KEY`, `_TOKEN` or `_SECRET` are masked, with a per-row reveal.
- **AI provider:** `AI_PROVIDER` is `groq` (default) or `openrouter`, each with its own key and a models setting (`GROQ_MODELS` / `OPENROUTER_MODELS`) naming a text and a vision model.
- **Export Transactions** and **Export Physique** download every row as CSV.
- Changes apply without a reload. A missing key falls back to its default.

Common keys are listed in **[FAQ & Troubleshooting](FAQ-and-Troubleshooting#useful-settings)**.

## Home page

`/` — an overview of every section: each section's summary cards (Health's Status and Progress, Finance's Net Worth, Cash Flow and Cumulative Net Worth; shown with the Bulbs switch) followed by its page tiles, with the same badges as the hubs.

**Widgets** (home page only, shown with the Widgets switch, work before sign-in):

- **Time** — local time plus a second clock for any city.
- **Date** — Gregorian, Shamsi and Ghamari dates side by side.
- **Azan** — prayer times computed in the browser for your location.
- **Weather** — current conditions, sunrise and sunset, and a 3-day forecast.

Location comes from a city you pick, your browser's location, or `WIDGET_DEFAULT_CITY`.

## App-wide controls

- **Switches** (sidebar or account menu): **Dark mode**, **Amounts** (off is privacy mode: masks amounts, health figures, contact details and setting values on screen), **Widgets** (the home page's Time, Date, Azan and Weather row) and **Bulbs** (the home page's summary cards). Widgets and Bulbs start off.
- **Account menu:** Contact, Settings, Refresh data, Clear cache, Rename Ledger file, Switch spreadsheet, Enable notifications, Sign out. The last-update time is shown there too.
- **Keyboard shortcuts:** `/` filter transactions by payee, `n` log a transaction, `Esc` close, `?` help.
- **Responsive:** the same app on phone, tablet and desktop; printing drops navigation and buttons.

More: [other.md](https://github.com/ainlamyae/ledger/blob/main/docs/features/other.md), [home.md](https://github.com/ainlamyae/ledger/blob/main/docs/features/home.md), [layout.md](https://github.com/ainlamyae/ledger/blob/main/docs/features/layout.md), [navigation.md](https://github.com/ainlamyae/ledger/blob/main/docs/features/navigation.md).
