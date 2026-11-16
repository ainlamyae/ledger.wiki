# Ledger

Ledger is a private personal dashboard for health, finances, time tracking, LeetCode practice, travel, applications and contacts. There is no server and no third-party database: your data lives in a Google Sheet you own, and the app in your browser reads and writes it directly.

```mermaid
flowchart LR
    You(["You, signed in with Google"]) --> Ledger["Ledger, a static web page"]
    Ledger <--> Sheet[("Your own Google Sheet")]
    Ledger -. optional, your own keys .-> APIs["AI provider · USDA · stock data"]
```

## Why it works this way

- **No backend.** A static site on GitHub Pages that talks to Google's APIs from your browser. Nothing in the middle to host or breach.
- **You own the data.** Everything is stored in your own copy of a template spreadsheet.
- **Narrow permission.** Ledger only gets access to the one file you create or pick, never your whole Drive.
- **Free to run.** GitHub Pages plus free tiers of Google's APIs. Optional features use free keys you add yourself.

## What's inside

| Section | What it covers |
|---|---|
| **[Health](Health)** | Daily Physique log (body mass, food, workouts, sleep), Nutrition and Activity catalogues, Workouts, Chart, Insight, Tune, Micronutrients |
| **[Finance](Finance)** | Transactions, Accounts, Portfolio, Watch List, Market, Chart and Insight |
| **[Track](Track)** | LeetCode (NeetCode 250), Work Time, Car Service, Travel, Applications |
| **[Other](Other-Sections)** | Contacts and Settings, plus the home page and app-wide controls |

## Start here

- Run your own copy: **[Getting Started](Getting-Started)**
- How it works, sign-in and navigation: **[How Ledger Works](How-Ledger-Works)**
- The spreadsheet's tabs and columns: **[Your Spreadsheet](Data-Model)**
- What happens to your data: **[Privacy & Security](Privacy-and-Security)**
- Something not working: **[FAQ & Troubleshooting](FAQ-and-Troubleshooting)**

In-depth documentation lives in the [repository's docs](https://github.com/ainlamyae/ledger/tree/main/docs).

## License

All rights reserved. See [LICENSE](https://github.com/ainlamyae/ledger/blob/main/LICENSE). No permission is granted to copy, modify or redistribute this project without the copyright holder's prior written consent.
