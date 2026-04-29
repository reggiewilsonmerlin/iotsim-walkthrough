# IOTSIM Settings Walkthrough Guide — PWA

A lightweight, installable Progressive Web App that delivers the **Settings Walkthrough Guide** for the *Infinite Outcome Trade Simulator & Insight Monitor* (V38).

## Run locally

Open `index.html` directly in any modern browser — works as a static site, no build step.

For full PWA features (service worker, install prompt, offline cache):

```bash
# from this folder
python3 -m http.server 8000
# then visit  http://localhost:8000
```

## Install

When loaded over HTTP/HTTPS the install banner appears automatically — click **Install** to add it to your home screen / app drawer for offline access.

## Contents

A section-by-section tour of every settings group (1 → 45) plus the trade lifecycle. Updated for **V38**:

- New PD Array Matrices (Groups 8, 10, 12, 19, 21, 23) replacing inline dynamic SL/Target methods
- New HTF Scout system in Group 5 (filter trades by HTF FVG / OB confluence)
- Rebuilt Move-SL-to-B/E dropdown (TP1/TP2/TP3) and updated SL method list
- Updated killzone defaults and emoji key
- All 45 groups documented with table of options + worked examples

## Files

| File | Purpose |
|------|---------|
| `index.html` | App shell + nav |
| `content.json` | All chapter HTML |
| `assets/theme.css` | Styling (matches Complete User Manual) |
| `assets/interactions.js` | Search + helpers |
| `manifest.json` | PWA metadata |
| `sw.js` | Service worker (offline) |
| `IOTSIM_LOGO.png` | Cover artwork |
| `icon192.png`, `icon512.png` | App icons |

© Reggie_W 2026+
