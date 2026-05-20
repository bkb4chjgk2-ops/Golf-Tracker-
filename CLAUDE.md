# Golf Tracker

Single-file HTML golf round + statistics tracker. Personal use — Lucas as the golfer; the app speaks like his caddie.

## Stack
- One file: `index.html` — vanilla JS, no build step, opens directly in a browser
- CDN: Chart.js 4.4 for charts
- All data persisted to `localStorage` under keys: `gt_rounds`, `gt_courses`, `gt_active` (in-progress round)

## App structure
Four tabs switched by `switchTab()`:
1. **Round** — start a new round (pick course, 9 or 18, front/back) → hole-by-hole scorecard entry
2. **Dashboard** — recent rounds, headline stats, strokes-gained-style breakdown, miss-tendency viz
3. **Rounds** — list of all completed rounds, drill into any of them
4. **Stats** — deep stats: fairways %, GIR %, putts/round, scrambling %, sand saves, by-par breakdown
5. **Courses** — view/edit the three courses

## Data schemas

**Round**:
```
{
  id, date, courseId, holesPlayed: 9|18, nineType: 'front'|'back'|'full',
  holes: [HoleData],
  totals: { score, toPar, fairways, fairwayChances, gir, putts, ... }
}
```

**HoleData** (per-hole tracking, "Full" depth):
```
{
  hole, par,
  score,                           // strokes
  fairway: 'L'|'M'|'R'|null,       // null on par 3s
  girHit: bool,
  greenMissZone: 'N'|'NE'|'E'|'SE'|'S'|'SW'|'W'|'NW'|null, // when missed
  putts,
  sand: bool,                      // bunker shot on the hole
  penalty: int                     // penalty strokes
}
```

**Course**:
```
{
  id, name, location, totalHoles: 9|18,
  holes: [{ hole, par, yardage, si }]   // si = stroke index
}
```

## Design language — "Caddie's notebook"
- Classic deep fairway green + cream/parchment paper
- Primary `#2d5016` (fairway green), accent `#b8860b` (brass/gold), surface `#f5f0e1` (parchment)
- Serif display font (Playfair / Cormorant) for headings, sans for body
- Scorecards styled to look like a real paper scorecard
- Soft paper-grain texture in the background
- Subtle pencil-stroke feel on inputs

## Strokes-gained-lite model
Real strokes gained needs PGA Tour shot-link data. We approximate using amateur baselines:
- **Off the tee**: fairways hit vs 55% baseline (par 4/5 only)
- **Approach**: GIR vs baseline by par (par 3: 35%, par 4: 30%, par 5: 50%)
- **Short game**: scrambling % (par made when GIR missed) vs 25% baseline
- **Putting**: putts per GIR vs 2.0 baseline, plus penalty for 3-putts

Each category produces a "gained/lost" number for the round. Tunable in code.

## Courses to bake in (reasonable defaults — editable in app)
- **Alresford Golf Club** (Hampshire, England) — 18 holes, par 69
- **Pine Cliffs Golf** (Algarve, Portugal) — 9 holes, par 33
- **Liphook Golf Club** (Hampshire, England) — 18 holes, par 70

## Working in this project
- Keep it a single file — no build step, no npm
- Match the parchment/green palette via CSS custom properties at the top
- Voice: app speaks to Lucas as if it's his caddie ("Nice round, boss.", "We bled shots on approach today.")
- Stats baselines and course defaults are all editable in the UI
