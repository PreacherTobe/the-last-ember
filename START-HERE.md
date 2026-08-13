# START HERE â€” The Last Ember

A complete, original D&D 5e (2014) adventure path for **levels 1â€“20**, plus a custom DM web app
and print-ready sheets. This file is the map and the "how to begin."

---

## 1. The fastest way to begin (3 steps)

1. **Get the files.** Clone or download the repo:
   ```bash
   git clone https://github.com/PreacherTobe/the-last-ember.git
   cd the-last-ember
   ```
2. **Open the DM app.** Double-click **`dm-screen/index.html`** (or, to keep the doc links live,
   run a tiny server from the repo root and visit `http://localhost:8765/dm-screen/`):
   ```bash
   python -m http.server 8765
   ```
   The app gives you live campaign clocks, an initiative tracker you load encounters into, all
   four villain forms as stat blocks, the legacy-item builder, and links to everything else.
3. **Read in this order** before session one:
   `START-HERE.md` â†’ `The-Last-Ember.md` (the whole campaign) â†’ `Session-Zero-Kit.md` (run this
   with your players) â†’ `one-sheets/styled/index.html` (print Tier I) â†’ play.

---

## 2. Running it at the table (the loop)

- **Before the campaign:** run **`Session-Zero-Kit.md`** â€” pitch, safety tools, character hooks,
  and the legacy-item bonding. Hand players the **`Reference-Card-Items-and-Ember.md`** cards.
- **Each tier:** open that tier's **styled one-sheet** (`one-sheets/styled/`) for the run-at-a-glance,
  keep the **full tier writeup** (`Tier-N-*.md`) nearby for detail, and keep the **DM app** open to
  track the three clocks, initiative, and Halthurax's stat block.
- **The boss:** `one-sheets/styled/Boss.html` is the recurring-villain cheat sheet for every fight.

---

## 3. File map

```
the-last-ember/
â”‚
â”œâ”€ START-HERE.md                 â† you are here
â”œâ”€ README.md                     overview + status + how-to
â”‚
â”œâ”€ THE CAMPAIGN (read these)
â”‚  â”œâ”€ The-Last-Ember.md          master path: cosmology, structure, the 3 conflicts,
â”‚  â”‚                                the death system, the endings
â”‚  â”œâ”€ Tier-1-The-Marrowmoor.md   Tier I  (lvl 1â€“4, Material Plane) â€” keyed dungeon, fully runnable
â”‚  â”œâ”€ Tier-2-The-Verdant-Pyre.md Tier II (lvl 5â€“10, Feywild) â€” the faction tier
â”‚  â”œâ”€ Tier-3-The-Hoard-Kingdom.md Tier III (lvl 11â€“16, Shadowfell) â€” Ossuara, the dracolich
â”‚  â””â”€ Tier-4-The-Emberthrone.md  Tier IV (lvl 17â€“20, the Source) â€” the finale + 3 endings
â”‚
â”œâ”€ REFERENCE
â”‚  â”œâ”€ Appendix-A-Halthurax.md    the villain's 4 forms (stat blocks, named legendary/lair actions)
â”‚  â”œâ”€ Appendix-B-Legacy-Items.md the bonded growing-item system + 6 themes + forge-your-own template
â”‚  â””â”€ Magic-Items-and-Treasure.md per-tier loot tables (Return âŸ² / Hoard â—ˆ tags)
â”‚
â”œâ”€ AT THE TABLE
â”‚  â”œâ”€ Session-Zero-Kit.md        run this first â€” GM runsheet + player handout
â”‚  â”œâ”€ Reference-Card-Items-and-Ember.md  printable player cards (item + Ember Clock)
â”‚  â””â”€ one-sheets/
â”‚     â”œâ”€ Tier-1..4-One-Sheet.md  raw GM run-sheets (plain markdown)
â”‚     â”œâ”€ Boss-One-Sheet.md        Halthurax run-at-a-glance (all forms)
â”‚     â””â”€ styled/                  the same sheets in classic D&D book styling
â”‚        â”œâ”€ index.html            open this â€” hub to all 5 styled, print-ready sheets
â”‚        â”œâ”€ Tier-1..4.html, Boss.html   offline-readable styled sheets
â”‚        â”œâ”€ *.hb.md               Homebrewery V3 sources (paste into homebrewery.naturalcrit.com)
â”‚        â””â”€ phb.css               the shared "Old Tome" theme
â”‚
â””â”€ THE DM APP
   â””â”€ dm-screen/
      â”œâ”€ index.html               open this â€” the interactive DM screen
      â”œâ”€ css/styles.css           the "Emberlight" app theme
      â”œâ”€ js/data.js               all campaign data (edit here to tweak content)
      â”œâ”€ js/app.js                the app logic (clocks, initiative, dice, search, item forge)
      â”œâ”€ DESIGN-SYSTEM.md         token + icon + component reference
      â””â”€ README.md                how to run / customize the app
```

The files to open first are the ones listed in the reading order in section 1 above.

---

## 4. What this campaign is (one paragraph)

Every soul carries a mote of one finite fire â€” the **Ember** â€” that returns to the **Source** at
death to be reborn. A fallen gold-dragon guardian, **Halthurax**, has decided death is the enemy
and begun *hoarding* souls instead of letting them return; the world is quietly running out of life
to be born. Over twenty levels and four planes the party fights a villain who **grows each time they
"kill" him**, wields **soul-bonded items that level up with them**, and works three slow-burning
**non-combat conflicts** (redeem-or-corrupt a faction, a draining resource, a fraying loyalty).
Player death is expected â€” and coming back is never free.
