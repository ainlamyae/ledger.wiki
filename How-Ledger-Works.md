# How Ledger Works

## The short version

Ledger is a single web page. There is no server sitting between you and your data — the page running in your browser talks directly to Google's APIs, using your own sign-in, to read and write a spreadsheet that you own. Everything you see — every chart, every total, every filter — is calculated on the fly, in your browser, from that spreadsheet.

```mermaid
flowchart TD
    subgraph Browser["Your browser"]
        App["Ledger (HTML / CSS / JavaScript)<br/>hosted on GitHub Pages"]
        LS[("Local cache<br/>a 5-minute copy of your data,<br/>kept only on this device")]
        App <--> LS
    end

    GIS["Google Sign-In"]
    Sheets["Google Sheets"]
    Drive["Google Drive"]
    YourSheet[("Your own spreadsheet")]

    App -- "1. sign in" --> GIS
    GIS -- "2. grants access to one file" --> App
    App -- "3. reads / writes" --> Sheets
    Sheets --> YourSheet
    App -. "renames the file, if you rename it in-app" .-> Drive

    Groq["Groq (AI reports)"]
    USDA["USDA food database"]
    Weather["Open-Meteo / BigDataCloud<br/>(weather & location)"]

    App -. "only if you add your own key" .-> Groq
    App -. "only if you add your own key" .-> USDA
    App -. "no account needed" .-> Weather
```

## Signing in

Ledger uses Google's own sign-in flow. The first time, you'll see a normal Google consent screen asking to grant Ledger access — always scoped to **one file**, never your whole Drive. After that, Ledger keeps you signed in silently: it renews its access token in the background roughly every hour, so a tab left open all day keeps working without interrupting whatever you're doing. If you're partway through filling out a form when the token needs renewing, Ledger renews it invisibly before letting the click through, so you never lose unsaved work to an expired sign-in.

## Picking a spreadsheet

The first time you sign in, Ledger asks you to either:

- **Get the Template** — makes you a private copy of the shared starting spreadsheet, with a blank version of every tab Ledger understands, or
- **Select my Ledger** — lets you pick a spreadsheet you already have, using Google's file picker.

Whichever you choose, Ledger remembers the file's ID on your device and uses it for every future visit — no need to pick it again.

## Loading the dashboard

When the dashboard opens, Ledger fetches the data it needs for each panel — transactions, accounts, health logs, and so on — in parallel, and renders every table and chart from what comes back. Nothing is computed ahead of time, and nothing lives on a server: the numbers you see are the numbers freshly calculated from your sheet, right then.

To avoid re-fetching from Google on every click, Ledger keeps a short-lived copy of your data in your browser's local storage for five minutes. Any add, edit, or delete you make writes straight back to your spreadsheet and immediately refreshes just the affected piece of the local copy — so the screen updates instantly without a full page reload. If you edit the spreadsheet directly (outside the app), use the **Refresh** button to see those changes right away, or just wait — the local copy expires on its own after five minutes.

## Section pages

Ledger has three areas — **Finance**, **Health**, and **Other** — each of which is also its own address (`/finance/`, `/health/`, `/other/`). That means you can bookmark, refresh, or share a link to just one section and land straight on it, rather than always starting from the combined dashboard.

## The optional AI and nutrition features

Two features are entirely opt-in and only run if you supply your own API key on the **Setting** tab of your spreadsheet:

- **Groq** powers the "Send to AI" reports (a plain-English read on your finances, health trends, or workout consistency) and helps parse free-text food logging into structured ingredients.
- **USDA FoodData Central** looks up real nutrition data for ingredients you log, including a full vitamin/mineral panel.

Neither is contacted unless you've added a key and clicked the button that uses it. See **[Privacy & Security](Privacy-and-Security)** for exactly what data each one receives.

Two more services run automatically, with no account or key required: **Open-Meteo** for weather, and **BigDataCloud** for turning your coordinates into a city name. Both only ever see a location, never anything from your spreadsheet.

## Under the hood

If you're browsing the source, the whole front end is plain JavaScript — no framework, no build step, no bundler. Around three dozen files, each responsible for one panel or feature, are loaded as ordinary `<script>` tags and share one global scope. The full file-by-file breakdown lives in the repository's [README](https://github.com/ainlamyae/ledger#frontend-module-map).
