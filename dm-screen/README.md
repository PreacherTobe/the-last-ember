# The Last Ember â€” DM Screen

A self-contained, offline DM web app for running *The Last Ember*. No build step, no
dependencies, no internet â€” plain HTML/CSS/JS with a custom "Emberlight" icon set.

## What it does
- **Overview** â€” the four tiers at a glance + live campaign state + links to every source doc.
- **Campaign Clocks** â€” interactive, persistent trackers for the three long-burn conflicts:
  the **Ember Clock** (12â†’0, with live threshold warnings), the **Wardens/Court Meter**
  (âˆ’10 â†” +10), and **Sera's Tether** (10â†’0). Click pips or drag the meter; state saves locally.
- **Initiative Tracker** â€” add combatants by hand or **Load** any encounter straight from a
  tier page (auto-expands "4Ã— Skeleton" into four rows). Roll empty inits, track HP with
  +/âˆ’ and direct entry, advance turns with a round counter, mark foes/allies/PCs.
- **Tier pages (Iâ€“IV)** â€” story beats, encounter rows (one-click load), and signature treasure.
- **Halthurax** â€” all four villain forms as full stat blocks, each loadable into the tracker.
- **Legacy Items / Loot / Bestiary** â€” quick reference, milestone tables, supporting cast.
- **Dice tray** (top-right) and **global search** across beats, monsters, items, and encounters.

Everything you change (clocks, initiative) **persists in your browser** via localStorage.

## How to run

**Easiest â€” local server (recommended, keeps the doc links working):**
```bash
# from the repo root (the folder above dm-screen/)
python -m http.server 8765
# then open:  http://localhost:8765/dm-screen/
```

**Or just double-click `dm-screen/index.html`.** The app runs from `file://` â€” the only
caveat is that the "open the full writeup" links to the `.md` files work best when served.

> Tested in Chrome/Edge/Firefox. If localStorage is blocked (private mode), the app still
> runs; it just won't remember clocks/initiative between reloads â€” the footer will say so.

## Files
```
dm-screen/
â”œâ”€ index.html          app shell + inline Emberlight icon sprite (23 icons)
â”œâ”€ css/styles.css      the Emberlight design tokens + components
â”œâ”€ js/data.js          all campaign data (window.CAMPAIGN) â€” edit here to tweak content
â”œâ”€ js/app.js           the SPA (router, clocks, initiative, dice, search)
â”œâ”€ DESIGN-SYSTEM.md    token + icon + component reference
â””â”€ README.md           this file
```

## Customizing
- **Change content** (encounters, stat blocks, beats, items): edit `js/data.js` â€” it's a plain
  object, no build needed. Reload the page.
- **Restyle**: all colors/spacing/type are CSS custom properties at the top of `css/styles.css`
  (see `DESIGN-SYSTEM.md`).
- **Add an icon**: add a `<symbol id="ic-â€¦">` to the sprite in `index.html` following the
  24Ã—24 / stroke-1.6 / `currentColor` grammar, then reference it with `<use href="#ic-â€¦"/>`.
