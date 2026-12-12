# Net Worth Tracker Pro

A personal net worth, portfolio holdings, retirement/FIRE modeling, and savings distribution Progressive Web App (PWA) built as a self-contained web application with offline caching and two-way URL data sync with the Lite version.

## Live Links & Companion App

* **Pro Version:** `https://dnialhkm03.github.io/net-worth-tracker-pro/`
* **Lite Version:** `https://dnialhkm03.github.io/net-worth-tracker-lite/`

Users can switch between **Lite** and **Pro** and carry their saved app state across via compressed URL hash transfer (`#sync=...`) using `lz-string`.

## Key Features

* **Dashboard:** Track net worth versus net capital invested, view asset allocation and category breakdowns across assets, investments, and liabilities, monitor financial goals, and review debt payoff/snowball progress.
* **Portfolio Insights & Exposure:** Inspect breakdown across accounts, asset classes, regions, and sectors, alongside portfolio composition and top gainers/losers.
* **Holdings & Net Worth Ledger:** Manage investment accounts, holdings, realized P/L, and monthly liabilities ledgers.
* **Goals, FIRE & Distribution:** Plan active financial goals, run retirement/FIRE simulations (including Monte Carlo percentile bands, sensitivity sweeps, and sequence-of-returns risk), view year-by-year projection schedules, and use the savings & debt distribution router.
* **Settings & Data Management:** Configure profile & savings rate targets, currencies & exchange rates, simulation defaults, accounts/categories, JSON backup/import, sample data loading, and full data reset.
* **PWA & Offline Support:** Includes `manifest.json` (`NW Pro`) and a service worker (`sw.js`, cache `nw-tracker-pro-v1`) for standalone app installation and offline fallback.

## Tech Stack & Dependencies

* **Frontend:** HTML5, CSS3, Vanilla JavaScript
* **Styling & UI Icons:** Tailwind CSS (CDN), Lucide Icons (CDN)
* **Charts:** Chart.js (CDN)
* **URL Sync Compression:** `lz-string` (CDN)
* **Storage:** Browser `localStorage` (`nw_prov2_data`, `savedCalculatorTotal`, `nw_sidebar_collapsed`)

## Hosting & Deployment on GitHub Pages

1. Keep the app files at the **root** of the repository (`index.html`, `manifest.json`, `sw.js`, and `icon-180.png`, `icon-192.png`, `icon-512.png`).
2. In your repository **Settings → Pages**, set the source branch (e.g., `main`) and root folder (`/ (root)`).
3. Ensure `start_url` and `scope` in `manifest.json` match your published repository path.

## Privacy Note

All portfolio, account, and financial data is stored locally in the user's browser (`localStorage`) and transferred client-side in URL hashes (`#sync=...`) when switching versions—no external backend database is used to store personal financial records.
```[cite: 14, 15, 16]

To add it to GitHub, open your `net-worth-tracker-pro` repository, click **Add file → Create new file**, name it `README.md`, paste the content above, and commit it to `main`[cite: 16]. Would you also like a matching `README.md` for your Lite repository?
