# My Money

A simple, offline-first personal money tracker PWA (plain HTML, CSS, JavaScript, zero external dependencies, no build step).

## Features
- **Works 100% offline** via Service Worker (`sw.js`) — opens and saves transactions even with no Wi-Fi or mobile data
- Total money across all accounts (Banks & Investments) with hide/show eye toggle
- Separate accounts for each bank / e-wallet / cash and investment accounts
- Record expenses, income, and transfers — remembers your last expense account, with quick category pills and Today/Yesterday date buttons
- Tap any transaction to **edit** or **delete** (with quick **Undo**)
- Monthly summary (Spent, Income, Investment) with month-over-month comparison
- Interactive category donut chart — tap any slice or row to filter transactions
- Search transactions by note/bank and filter by account, grouped by day with daily totals
- **Backup & Restore** — export/import full `.json` backups (uses iOS Share Sheet on iPhone) and export monthly `.csv`
- Simple Apple-style light interface with Home Screen PWA icon

## How to run
- **Live app:** https://fadzly27.github.io/my-money
- **Offline on iPhone:** Open the app once while online so Safari caches it, then add to Home Screen (or reopen your existing Home Screen icon once online to update the cache). After that, it works without Wi-Fi or mobile data.

## Where data is saved
- All accounts and transactions are saved locally on your device (`localStorage` key `duit-saya-v1`).
- Use the **Gear** icon → **Export Backup (.json)** periodically to save a copy to Files / iCloud Drive.
