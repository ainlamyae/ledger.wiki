# Getting Started

This page is for whoever is **deploying their own copy of Ledger** — for example, forking the repository and hosting it for themselves. If you've simply been given a link to someone else's already-deployed Ledger, you don't need any of this: just open the link, sign in with Google, and either create your own spreadsheet from the template or pick an existing one. Ledger asks nothing else of you.

## What you'll need

- A GitHub account (to host the static site on GitHub Pages).
- A Google account (to create the template spreadsheet and a Google Cloud project).
- About 15–20 minutes.

## 1. Create the template spreadsheet

Ledger stores everything in a Google Sheet. You need one "template" sheet that new users copy when they first sign in.

1. Create a new Google Sheet with the tabs and columns described in **[Your Spreadsheet](Data-Model)**.
2. Add a little sample data to each tab so the charts aren't empty the first time someone opens the app.
3. Share it as **"Anyone with the link can view."** This is safe — it must contain no real personal data, since it's only ever used as a copy source. Every user gets their own private clone of it; nobody reads the template itself.

## 2. Create a Google Cloud project

Ledger needs its own Google API credentials so it can ask users to sign in and read/write their sheets.

1. In the [Google Cloud Console](https://console.cloud.google.com/), create a project (or reuse one).
2. Enable three APIs: **Google Sheets API**, **Google Drive API**, and **Google Picker API**.
3. Create an **OAuth 2.0 Client ID** (type: Web application). Add the addresses Ledger will be served from as authorized origins — for example `https://<your-username>.github.io` and `http://localhost:8000` for local testing.
4. Create an **API key**, and restrict it to the Picker API and the same origins.

None of this requires Google's sensitive-scope app review — Ledger only ever asks for the `drive.file` permission, which covers just the one file a user explicitly picks, so it qualifies as a low-risk, unverified-app-friendly scope.

## 3. Point the app at your credentials

Open `assets/script/config.js` in the repository and fill in the three values from the previous step, plus the ID of the template sheet you created:

```js
const CONFIG = {
  CLIENT_ID: '<your-client-id>.apps.googleusercontent.com',
  TEMPLATE_SPREADSHEET_ID: '<your-template-spreadsheet-id>',
  PICKER_API_KEY: '<your-picker-api-key>',
  SHEETS: {
    TRANSACTIONS: 'Transaction',
    REPORT: 'Statement',
    ACCOUNTS: 'Account',
    TIMESHEET: 'eTimeSheet',
    NUTRITION: 'Nutrition',
    CONTACTS: 'Contact',
    SETTINGS: 'Setting',
    TRAVEL: 'Travel',
    APPLICATIONS: 'Application',
  },
};
```

None of these values are secret — anyone can see them in your published site's source, and that's fine. Access to real data is controlled by Google's own sign-in and file-ownership checks, not by hiding these IDs. See **[Privacy & Security](Privacy-and-Security)** for the full explanation.

## 4. Run it locally

Ledger has no build step — it's plain HTML/CSS/JS. Serve the folder with any static file server, for example:

```sh
python -m http.server 8000
```

Then open `http://localhost:8000` in a browser.

## 5. Deploy to GitHub Pages

1. Push the repository to GitHub.
2. Go to **Settings → Pages**.
3. Under **Source**, choose **Deploy from a branch**, branch `main`, folder `/ (root)`.
4. Save. Your site publishes at `https://<your-username>.github.io/<repo>`.
5. Add that address as an authorized JavaScript origin on the OAuth client from step 2, or sign-in will fail.

## What a new user sees

Once deployed, nobody else needs to touch configuration. The first time someone opens the site, they:

1. Click **Sign in with Google** and grant Ledger permission to work with one file of their choosing (never their whole Drive).
2. Either click **"Get the Template"** to make their own copy of your template sheet, or **"Select my Ledger"** to point Ledger at a spreadsheet they already have.
3. Land on the dashboard, fully populated from their own data.

From then on, Ledger remembers their chosen spreadsheet and signs them back in automatically on return visits.
