# Momentum Monitor

Installable web app (PWA). Tab 1: your momentum portfolio vs S&P (CheckTech logic). Tab 2: top-5 S&P 500 momentum stocks (PickStocksDoE logic).

## Where secrets live
- The EODHD token is typed into Settings (gear) once per device and kept only in that browser's local storage. It is not in any file in this repo.
- Symbols, buy date and buy prices are also stored only on the device. Use Export/Import backup to move them (the backup never includes the token).

## Publish (GitHub Pages)
1. Create a new repo containing ONLY this folder's files (not your Finance folder, which holds Setup.m with your token).
2. Settings > Pages > deploy from the main branch root.
3. Open the Pages URL on iPhone in Safari > Share > Add to Home Screen. Do first-time setup inside the home-screen app so its storage persists.

## Preview without a token
Add `?demo=1` to the URL to see the layout with synthetic data.
