# ec-scraper

Scraping & data-ingestion tooling for USSSA Event Central / GameChanger — the batch jobs that
pull tournaments, games, teams, and stats into Supabase. This is operational tooling, not a
user-facing app.

## Main pieces
- `ec-scraper-service.mjs`, `ec-scraper-fetch.mjs`, `ec-polling-v2.mjs` — the current scrapers/pollers.
- `content-scraper.js`, `flbaseball-scraper.js` — site content scrapers.
- `crm-api-routes.js` — Express routes (CRM/data) used alongside the backend.
- `*.sql` — schema the scrapers depend on (shared with the backend's `migrations/`).

## ⚠️ Housekeeping
This repo accumulated many one-off debug/fix scripts (`debug-*.mjs`, `fix-*.py`, duplicate
`Dockerfile (1)`, `.DS_Store`). These can be pruned — see the cleanup list in the PR.
Never commit GameChanger session files (`gc-cookies.json`, `gc-browser-data/`); they're gitignored.

## Config
Requires `.env` with Supabase + (where used) GameChanger session. See each script's top comment.
