# FAQ & Troubleshooting

## General

**Do I need to know how to code to use Ledger?**
No, if you've simply been given a link to an already-deployed Ledger. Sign in, pick or create your spreadsheet, and go. You only need the technical setup in **[Getting Started](Getting-Started)** if you're deploying your own copy from scratch.

**Is my data safe?**
Yes — it lives in a Google Sheet only you have access to, with no separate database or server involved. See **[Privacy & Security](Privacy-and-Security)** for the full picture.

**Can more than one person use the same deployment?**
Yes. Each person signs in with their own Google account and either clones their own copy of the template or points Ledger at their own spreadsheet. Everyone's data stays completely separate — Ledger never mixes or shares data between users.

**Why Google Sheets instead of a real database?**
It means there's no backend to build, host, secure, or pay for, and your data is something you can open, edit, and export yourself at any time, using a tool you probably already know.

**Can I edit my spreadsheet directly instead of using the app?**
Yes, for almost everything. The two exceptions are the `Statement` and `Breakdown` tabs, which are driven by spreadsheet formulas Ledger relies on — avoid overwriting their calculated cells with typed numbers. See **[Your Spreadsheet](Data-Model)**.

## Troubleshooting

**I don't see my recent changes.**
Ledger keeps a short-lived (5-minute) local copy of your data to avoid re-fetching from Google on every click. If you edited the spreadsheet directly, click **Refresh** to see the change immediately, or just wait a few minutes.

**Something looks broken or stuck after a bigger change (e.g. I edited a column layout).**
Use the **Clear Cache** option — it purges everything Ledger has stored locally and reloads from scratch.

**I got signed out unexpectedly.**
Google sign-in tokens last about an hour. Ledger renews yours automatically in the background, including right before a save if it's about to expire — but if a device has been asleep for a long time, or you're on a very old cached tab, you may need to sign in again.

**Sign-in isn't working on my deployment.**
Double-check that the address you're visiting is listed as an authorized JavaScript origin on your Google Cloud OAuth client (see **[Getting Started](Getting-Started)**). A mismatch here is the most common cause.

**A chart or panel looks empty.**
Most Health charts need a `Physique` tab with at least a few days logged, and some (like the weight forecast) need your height, age, and sex filled in under Settings. Finance charts need at least one transaction and a properly-configured `Account` tab.

## Useful Settings

These go on the `Setting` tab as Key/Value pairs. All are optional — Ledger falls back to sensible defaults when a key is missing.

| Key | What it controls |
|---|---|
| `TAX_RATE_PCT` | The rate the Transaction form's Tax button applies (default 13%) |
| `GROQ_API_KEY` | Enables the AI-generated Insight reports |
| `USDA_FDC_API_KEY` | Enables real nutrition lookups and micronutrient panels |
| `HEIGHT_CM`, `BIRTH_DATE`, `SEX` | Your profile — needed for BMR, calorie targets, and the weight forecast |
| `BODY_MASS_TARGET_KG` | Your target weight |
| `WEEKLY_FAT_LOSS_KG` | Your target pace of change per week |
| `ACTIVITY_TARGET_MIN` | Your daily activity time target |
| `WIDGET_DEFAULT_CITY` | A fallback city for the weather widget if location isn't available |

For the full list — including the formula tuning options in the Health Formula Playground — open **Tune** on the Health Indicator panel, or see the [Configuration Reference](https://github.com/ainlamyae/ledger#configuration-reference) in the project README.

## Still stuck?

Open an issue on the [GitHub repository](https://github.com/ainlamyae/ledger/issues) with what you were doing, what you expected, and what happened instead.
