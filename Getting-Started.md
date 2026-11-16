# Getting Started

This page is for **deploying your own copy** of Ledger. If someone gave you a link to a deployed Ledger, skip all of this: open the link, sign in with Google, and create or pick your spreadsheet.

## What you need

- A GitHub account (GitHub Pages hosting).
- A Google account (template spreadsheet and a Google Cloud project).
- Python, to serve the site locally. Node is optional (version stamping).

## 1. Create the template spreadsheet

1. Create a Google Sheet with the tabs in **[Your Spreadsheet](Data-Model)**. Tabs marked "created by the app" can be left out.
2. Add a little sample data so charts aren't empty on a first run.
3. Share it as **Anyone with the link can view**. It must hold no real personal data: users copy it, nobody reads it directly.

## 2. Create Google Cloud credentials

1. In the [Google Cloud Console](https://console.cloud.google.com/), enable the **Google Sheets API**, **Google Drive API** and **Google Picker API**.
2. Create an **OAuth 2.0 Client ID** (Web application). Add your origins, e.g. `https://<your-username>.github.io` and `http://localhost:8000`.
3. Create an **API key**, restricted to the Picker API and the same origins.

Ledger asks only for the `drive.file` scope, so no sensitive-scope app review is needed.

## 3. Configure the app

Edit `assets/script/config.js`:

```js
const CONFIG = {
  CLIENT_ID: '<your-client-id>.apps.googleusercontent.com',
  TEMPLATE_SPREADSHEET_ID: '<your-template-spreadsheet-id>',
  PICKER_API_KEY: '<your-picker-api-key>',
  SHEETS: { /* tab names: Transaction, Account, Physique, Setting, ... */ },
};
```

- `SHEETS` is the only place tab names are spelled out, so renaming a tab is a one-line change.
- None of these values are secrets. See **[Privacy & Security](Privacy-and-Security)**.

## 4. Run locally

```sh
python scripts/serve.py 8000
```

Open `http://localhost:8000`. There is no build step. Use `serve.py` rather than plain `python -m http.server`: row addresses such as `/health/physique/2026-10-17/` have no file of their own and need its `404.html` fallback, as GitHub Pages provides.

## 5. Enable version stamping (optional)

```sh
git config core.hooksPath scripts/hooks
```

Each commit then stamps the footer version and updates the changelog. Needs `node`. See **[How Ledger Works](How-Ledger-Works#versioning)**.

## 6. Deploy to GitHub Pages

1. Push the repository to GitHub.
2. **Settings → Pages** → Source: **Deploy from a branch**, branch `main`, folder `/ (root)`.
3. The site publishes at `https://<your-username>.github.io/<repo>`.
4. Add that address as an authorized JavaScript origin on the OAuth client, or sign-in fails.

## Optional keys

Added later by each user on the Settings page, not in code:

- **AI provider** (Groq or OpenRouter): Calculate, Scan and Insight.
- **USDA FoodData Central**: nutrition lookups and micronutrients.
- **Twelve Data, Alpha Vantage, Finnhub**: Watch List, Market and Portfolio. See [Stock Data Setup](https://github.com/ainlamyae/ledger/blob/main/docs/stock-data-setup.md).

## What a new user sees

1. **Sign in** with Google (the 🔑 button) and grant access to one file.
2. Choose **Get the Template** (makes a private copy) or **Select my Ledger** (pick an existing spreadsheet).
3. The home page loads from their own data. Ledger remembers the spreadsheet and signs them back in on later visits.

More detail: [docs/getting-started.md](https://github.com/ainlamyae/ledger/blob/main/docs/getting-started.md) · [docs/deployment.md](https://github.com/ainlamyae/ledger/blob/main/docs/deployment.md)
