# Privacy & Security

Ledger's rule: **your data stays in a spreadsheet only you can see, and nothing else receives it unless you turn that on.**

## Where your data lives

- Each user has their own private Google Sheet. Ledger has no database and no server.
- The page reads and writes your sheet directly with your own Google sign-in. Whoever hosts the site cannot see your data.
- No sheet data is stored in the browser. Only sign-in, your chosen file, display preferences and public stock prices are kept locally.

## What permission Ledger asks for

- **`drive.file`**, the narrowest Drive scope: only files you create or pick through Ledger. It cannot list or open anything else in your Drive.
- `userinfo.email` and `userinfo.profile`, only to show your picture, name and email in the account menu.

## Are the values in the source code secret?

No. The Client ID, template spreadsheet ID and Picker API key are visible in the page source, and that's fine: they identify the app, not whose data it can see. Access is enforced by Google's sign-in and per-file ownership.

## Optional services and what they receive

Each runs only once you add your own key on the Settings page, and AI calls only on your click.

| Feature | Sends |
|---|---|
| Calculate | The ingredient or exercise text you typed |
| USDA lookup and 🧲 Complete | The ingredient name |
| 📷 Scan (meal or label) | The photo you pick |
| Wellness, Pattern Insight | Age, height, BMI, body mass and healthy body mass, and averages over the chosen range |
| Plan Insight | Your plan settings plus the same averages |
| Food Insight | Ingredients grouped by Group, plus your question |
| Micronutrient Insight | Measured USDA nutrient totals and daily reference amounts |
| Activity, Protein Insight | Activity and muscle-group breakdown; protein rotation shares |
| Finance Insight | Net worth, cash flow, spending by category and account balances |
| Market AI read | One stock's public price figures and headlines; your shares and cost only if **Include my position** is ticked |
| Watch List, Market, Portfolio | Ticker symbols and dates to Twelve Data, Alpha Vantage and Finnhub. No amounts or account names |

- AI provider: **Groq** or **OpenRouter** (`AI_PROVIDER`). Nutrition: **USDA FoodData Central**.
- Your API keys (`GROQ_API_KEY`, `OPENROUTER_API_KEY`, `USDA_FDC_API_KEY`, `TWELVE_DATA_API_KEY`, `ALPHA_VANTAGE_API_KEY`, `FINNHUB_API_KEY`) **are** secrets. They live only in your own `Setting` tab and are masked on the Settings page.
- **LeetCode** sends nothing; its links only open YouTube, NeetCode or LeetCode in a new tab.

## Weather and location

The home page widgets use **Open-Meteo** and **BigDataCloud**, free and key-less. They receive only a location (your browser's, if you allow it, or a city you choose), never account or sheet data. Avoid this by declining the location prompt and not setting a city.

## Privacy mode

Turning the **Amounts** switch off masks amounts, health figures, contact details and setting values on screen, useful when sharing your screen. It changes nothing that is stored or sent. Public stock prices stay visible.

## In short

- No backend, no password storage, no third-party store of your financial or health data.
- Access is controlled by Google and scoped to one file.
- AI, nutrition and stock lookups are opt-in and use your own keys.

More: [docs/security.md](https://github.com/ainlamyae/ledger/blob/main/docs/security.md)
