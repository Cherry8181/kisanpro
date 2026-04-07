# KisanPro — Mill Procurement System

Groundnut mill procurement, billing, and P&L ledger system.

## Files
```
kisan-procurement/
├── public/
│   └── index.html      ← The entire app (HTML + CSS + JS)
├── server.js           ← Node.js web server
├── package.json
├── .replit             ← Replit config
└── README.md
```

## Deploy on Replit (Free)

1. Go to https://replit.com → Sign up / Login
2. Click **+ Create Repl**
3. Choose **Node.js** template
4. Name it: `kisanpro` (or any name)
5. Delete the default `index.js`
6. Upload all files:
   - Drag `server.js` into the root
   - Drag `package.json` into the root
   - Create a folder called `public`
   - Drag `index.html` into `public/`
7. Click the green **Run** button
8. Replit gives you a URL like: `https://kisanpro.yourname.repl.co`
9. Open that URL on any phone or browser — it works!

## Use on Phone (from anywhere)

Once deployed on Replit, you get a public URL.
Open it on your phone's browser — no app install needed.
Works on Chrome, Safari, and all Android/iOS browsers.

### Add to Home Screen (feels like an app)
**Android (Chrome):**
1. Open the URL in Chrome
2. Tap the 3-dot menu → "Add to Home screen"
3. Tap Add — it appears as an app icon

**iPhone (Safari):**
1. Open the URL in Safari
2. Tap the Share button (box with arrow)
3. Tap "Add to Home Screen"
4. Tap Add

## Data Storage
- Data saves in browser memory while open
- Use **Data File → Save to File** to download a `.json` backup
- Load it back with **Data File → Load from File**
- Use **Export CSV** to open in Excel / Google Sheets
