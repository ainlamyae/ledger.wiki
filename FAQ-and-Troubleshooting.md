# FAQ & Troubleshooting

## General

**Do I need to code to use Ledger?**
No, if you were given a link to a deployed Ledger: sign in, create or pick your spreadsheet, and go. Setup is only for deploying your own copy ([Getting Started](Getting-Started)).

**Is my data safe?**
It lives in your own Google Sheet, with no separate server or database. See [Privacy & Security](Privacy-and-Security).

**Can several people use one deployment?**
Yes. Each person signs in with their own Google account and uses their own spreadsheet. Data is never shared between users.

**Can I edit the spreadsheet directly?**
Yes. Avoid typing over the formula cells in `Statement` and `Breakdown`. See [Your Spreadsheet](Data-Model).

**Can I link to a specific page?**
Yes. Every page, form and row has its own address, e.g. `/health/physique/log/` or `/finance/watchlist/`. See [How Ledger Works](How-Ledger-Works#addresses-and-navigation).

**Where are Contacts and Settings?**
In the account menu (your picture), or the sidebar's bottom panel on a wide screen.

## Troubleshooting

**I don't see a change I made in Google Sheets.**
Click **Refresh data** in the account menu, or reload. Ledger doesn't cache sheet data.

**The app looks out of date or broken after an update.**
Use **Clear cache** in the account menu. It reloads fresh copies of the app's files and keeps your sign-in.

**I got signed out.**
Ledger renews sign-in in the background, but after a long sleep or a revoked permission you may need the 🔑 button again.

**Sign-in fails on my own deployment.**
Check that the site's address is an authorized JavaScript origin on your OAuth client.

**A row address shows "File not found" locally.**
Serve with `python scripts/serve.py 8000`, not plain `python -m http.server`.

**A chart or card is empty.**
Health needs a `Physique` tab with a few days logged, and your height, birth date and sex in Settings. Finance needs transactions and an `Account` tab.

**Watch List or Market says "Add a … setting".**
Add the free stock-data keys: see [Stock Data Setup](https://github.com/ainlamyae/ledger/blob/main/docs/stock-data-setup.md).

**"Quota exceeded".**
Google allows 60 read requests a minute; Ledger retries automatically. Stock services have their own daily limits (Alpha Vantage allows 25 calls a day).

## Useful settings

Keys on the Settings page (`Setting` tab). All optional; missing keys use defaults.

| Key | Controls |
|---|---|
| `HEIGHT_CM`, `BIRTH_DATE`, `SEX` | Your profile, for BMR and the plan |
| `BODY_MASS_HEALTHY_KG` | Your healthy body mass |
| `WEEKLY_FAT_LOSS_KG` | Desired change per week |
| `ACTIVITY_DESIRED_MIN` | Desired daily activity |
| `SLEEP_DESIRED_HOURS` | Desired sleep |
| `TAX_RATE_PCT` | The Transaction form's Tax rate (default 13) |
| `AI_PROVIDER` | `groq` (default) or `openrouter` |
| `GROQ_API_KEY` / `OPENROUTER_API_KEY` | AI features |
| `GROQ_MODELS` / `OPENROUTER_MODELS` | The provider's text and vision models (JSON) |
| `USDA_FDC_API_KEY` | Nutrition lookups and micronutrients |
| `TWELVE_DATA_API_KEY`, `ALPHA_VANTAGE_API_KEY`, `FINNHUB_API_KEY` | Stock prices and news |
| `WIDGET_DEFAULT_CITY` | Fallback city for the weather widget |

Most Health plan values are easier to set on the **Tune** page. Full list: [Configuration Reference](https://github.com/ainlamyae/ledger/blob/main/docs/configuration.md).

## Still stuck?

Open an issue on the [GitHub repository](https://github.com/ainlamyae/ledger/issues) with what you did, what you expected and what happened.
