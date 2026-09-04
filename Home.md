# Ledger

Ledger is a personal life dashboard: finances, health, time tracking, travel, applications, and contacts, all in one page. It's private by design — there's no server and no third-party database. Your data lives in a Google Sheet that only you own, and the app running in your browser reads and writes to that sheet directly.

```mermaid
flowchart LR
    You(["You, signed in with Google"]) --> Ledger["Ledger — a static web page"]
    Ledger <--> Sheet[("Your own Google Sheet")]
    Ledger -. optional .-> AI["Groq / USDA<br/>(only if you add your own API keys)"]
```

## Why it works this way

- **No backend.** Ledger is a static site — plain HTML, CSS and JavaScript — that talks straight to Google's APIs from your browser. There's nothing in the middle to be breached, and nothing to host or maintain.
- **You own the data.** Everything is stored in a Google Sheet cloned from a public template. Nobody but you can see it.
- **Narrow permissions.** Ledger only ever gets access to the one file you explicitly pick, never your whole Drive.
- **Free to run.** It's hosted on GitHub Pages and uses free tiers of Google's APIs, so there's no subscription and no hidden cost.

## What's inside

| Area | What you can track |
|---|---|
| **Finance** | Transactions, accounts and net worth, spending breakdowns, an AI-generated financial snapshot |
| **Health** | Body weight, calories, macros (protein, fiber, fat), sleep, workouts, and an AI-generated health check-in |
| **Time Tracker** | Hours worked per company, arrival/departure patterns, overtime |
| **Other** | Travel history, visa/immigration applications, contacts |

## Get started

- New to Ledger and want to run your own copy? Start with **[Getting Started](Getting-Started)**.
- Curious how it works under the hood? See **[How Ledger Works](How-Ledger-Works)**.
- Want a tour of what each section does? See **[Finance](Finance)**, **[Health](Health)**, and **[Other Sections](Other-Sections)**.
- Wondering what happens to your data? See **[Privacy & Security](Privacy-and-Security)**.
- Setting up your spreadsheet? See **[Your Spreadsheet (Data Model)](Data-Model)**.
- Something not working? See **[FAQ & Troubleshooting](FAQ-and-Troubleshooting)**.

## License

All rights reserved — see the [LICENSE](https://github.com/ainlamyae/ledger/blob/main/LICENSE) file in the main repository. No permission is granted to copy, modify, or redistribute this project without the copyright holder's prior written consent.
