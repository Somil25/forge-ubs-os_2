# FORGE OS — UBS Growth & Demand Engine (Prototype)

This repo is **GitHub Pages**-ready.

## Files
- `index.html` — UI shell
- `style.css` — product styling
- `app.js` — logic + API calls

## Backend (Google Sheets + Apps Script)
1) Import the provided Excel into Google Sheets (keeps tabs + formulas):
- `FORGE_Prototype_Template.xlsx`

2) Apps Script Web App:
- Execute as: **Me**
- Access: **Anyone**
- Copy the Web App URL

3) Paste URL into `app.js`:
```js
const API_URL = "YOUR_WEB_APP_URL_HERE";
```

## Deploy to GitHub Pages
Repo → Settings → Pages → Deploy from branch → `main` /root

## Demo flow
1) HQ: Tier distribution + RED alerts
2) Dealer: Verma UBS → RED freeze
3) Dealer: Sharma UBS → Modules → credit engine + Activate logs to ACTIVATIONS sheet
4) Bharat Grid: Add Project (Nagpur + Foundation) → modules triggered
