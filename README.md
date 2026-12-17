# Aryush Foods — Mega Alto Lucky Draw & Live Digital Passbook (v29.0 Pro)

Cloudflare Workers + Static Assets + D1 Database Full-Stack ERP.

## Included Files
- `index.html` — Admin ERP, Live LED Stage Receiver (`?live=1`), & Retailer Digital Passbook (`?check=1` / `?k=...`)
- `worker.js` — Cloudflare Worker + D1 API Backend (PIN-protected admin routes, edge-cached video streaming, throttled TV heartbeat, full backup/restore)
- `functions/api/[[path]].js` — Cloudflare Pages Functions bridge (if deployed via Cloudflare Pages)
- `wrangler.toml` — Pre-configured Cloudflare Worker + Static Assets + D1 binding (`aryush-lucky-draw-db`)
- `sw.js` & `manifest.json` — Android/Desktop PWA assets
- `schema.sql` — D1 SQLite schema reference

## Deploy Steps (GitHub -> Cloudflare)
1. Extract this ZIP file.
2. Upload all files to your `aryush-lucky-draw` GitHub repository and **Commit changes**.
   *(Note: Red dot `• HTML` on GitHub repository list only indicates HTML is the main language of the repo — it is not an error.)*
3. Cloudflare will automatically build and deploy the updated app.
