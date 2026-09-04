# Privacy & Security

Ledger is built around one rule: **your data stays in a spreadsheet only you can see, and nothing else gets it without you explicitly turning that on.**

## Where your data lives

Every user has their own private Google Sheet. Ledger has no database of its own and no server component at all — it's a static page that reads and writes your sheet directly, using your own Google sign-in. Nobody, including whoever hosts the site, can see your data unless they have access to your specific spreadsheet.

## What permission Ledger asks for

When you sign in, Google shows you a consent screen asking to grant Ledger the **`drive.file`** scope — the narrowest permission Google Drive offers. It covers only the one file you explicitly create or pick through Ledger's file picker. Ledger cannot list, browse, or touch anything else in your Drive.

Two more scopes, `userinfo.email` and `userinfo.profile`, are used only to show your name and photo in the header.

## Are the values in the app's source code secret?

No, and they don't need to be. The Client ID, template spreadsheet ID, and Picker API key that Ledger's code contains are all publicly visible — anyone can view them in the page source. That's fine, because they don't grant access to anything by themselves. Real access is controlled entirely by Google's own sign-in and per-file ownership checks: those public values just tell Google *which app* is asking, not *whose data* it can see.

## The optional AI and nutrition features

Two integrations are entirely opt-in — they do nothing unless you add your own API key to the `Setting` tab of your spreadsheet, and even then, nothing is sent until you click the specific button that uses them:

| Feature | What it sends | When |
|---|---|---|
| Calculate (food logging) | The ingredient text you typed | When Ledger can't match it to something already in your catalogue |
| Ingredient lookup | The ingredient name | When you look up a new food's calories/protein |
| Pull Micronutrients | The ingredient name and amount | When you request a full nutrient panel for one ingredient |
| Wellness Insight | Age, height, BMI, body mass/target, and aggregated averages over your chosen date range | Only after clicking **Send to AI** |
| Food Insight | Your ingredient list grouped by classification, plus any question you typed | Only after clicking **Send to AI** |
| Micronutrients Insight | Your real, USDA-measured nutrient totals and standard daily reference amounts — the one AI mode that includes actual vitamin/mineral figures, since here they're measured rather than guessed | Only after clicking **Send to AI** |
| Activity Insight | Your activity types and per-muscle-group training breakdown | Only after clicking **Send to AI** |
| Health Plan Insight | Your saved plan settings (height, age, sex, current/target weight, activity target, pace, protein rule) plus the same aggregated averages Wellness sends | Only after clicking **Send to AI** |
| Financial Insight | Net worth, cash flow, spending by category, and account balances/market values | Only after clicking **Send to AI** |

The two services behind these features are:

- **Groq** — generates the plain-English AI reports and helps parse free-text food/workout logging.
- **USDA FoodData Central** — looks up real nutrition data for ingredients.

Unlike the app's own configuration values, `GROQ_API_KEY` and `USDA_FDC_API_KEY` **are real secrets**. They live only in your own spreadsheet's `Setting` tab — never committed to any code, never sent anywhere except directly to Groq or the USDA when you use those features.

## Weather and location

The dashboard's weather widget uses two free, key-less services — **Open-Meteo** for the forecast and **BigDataCloud** to turn coordinates into a city name. Neither ever receives your account, your spreadsheet data, or anything beyond a location: either your browser's geolocation (if you grant it) or a city you've typed manually. You can avoid this entirely by declining the location prompt and not setting a default city.

## Privacy mode

The floating privacy toggle visually masks dollar amounts, health figures, and contact details on screen — handy when sharing your screen. It's purely cosmetic: it changes nothing about what's stored or transmitted.

## In short

- No backend, no password storage, no third-party database holding your financial or health data.
- Access to your spreadsheet is controlled by Google, scoped to one file.
- AI and nutrition lookups are opt-in, keyed by you, and only run on your explicit click.
- Weather is anonymous and avoidable.
