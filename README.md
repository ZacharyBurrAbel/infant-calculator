# ✈ Monkey Miles — Lap Infant Fee Calculator

A standalone tool for calculating the exact cost — in miles **and** cash — of bringing a lap infant on any Star Alliance, oneworld, or SkyTeam airline.

**Live tool:** [monkeymiles.github.io/infant-calculator](https://monkeymiles.github.io/infant-calculator)

---

## What it does

- Covers all **59 alliance airlines** across Star Alliance, oneworld, and SkyTeam
- Handles both **cash tickets** and **award tickets** (miles/points)
- Correctly separates miles-based infant fees (British Airways, Turkish, Korean Air) from cash-based infant fees (Delta, United, American, Air France, etc.)
- Shows the retail cash price input for airlines that charge infant fees as a % of the cash ticket price — not the award fees
- Includes a full sortable, searchable **reference table** with every airline's policy
- Mobile responsive

---

## How to update

1. Edit `index.html` directly on GitHub (click the file → pencil icon)
2. Commit the change
3. GitHub Pages deploys automatically within ~60 seconds

---

## How to embed on monkeymiles.boardingarea.com

Add this to any WordPress page using a Custom HTML block:

```html
<iframe
  src="https://monkeymiles.github.io/infant-calculator/"
  width="100%"
  height="3200px"
  frameborder="0"
  scrolling="no"
  style="border:none; width:100%; overflow:hidden;">
</iframe>
```

Or simply link directly to the tool URL.

---

## Setup (first time only)

1. Go to **Settings → Pages** in this repository
2. Source: **Deploy from a branch**
3. Branch: **main** / root
4. Click Save — your site is live at `https://[your-username].github.io/infant-calculator/`

---

*Built by [Monkey Miles](https://monkeymiles.boardingarea.com) — Apr 2025*
