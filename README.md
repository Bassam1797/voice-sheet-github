# Voice Sheet App (Mobile PWA)

Mobile-optimized, offline-capable voice-driven spreadsheet UI.

## Features
- iPhone-first UI (sticky headers, safe areas, horizontal pan on header)
- PWA: installable, offline cache, standalone UI
- Sheet-scoped column widths (`localStorage`)
- Mobile density presets (6/10/12 visible columns)
- Numeric keypad toggle for input-heavy sessions
- Mini floating toolbar (Copy / Cut / Paste / Delete)
- Snapshots (local backups) and restore
- CSV export (client-side)

## Local dev
```bash
# Serve over localhost to enable service worker
npx http-server -p 5173
# then open http://127.0.0.1:5173/
```

## Deploy to GitHub Pages
1) Push these files to a GitHub repo (root).  
2) Settings → Pages → **Deploy from a branch** (main / root).  
3) Open the Pages URL on iPhone → Share → **Add to Home Screen**.

## Cache busting
Bump the `CACHE` version in `sw.js` on every release.
