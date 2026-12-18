# Northview Spring Picker

Field tool for picking a replacement 2″ torsion spring pair from truck inventory, given door height (6′0″–10′0″), door weight and track type.

- **Live:** https://northviewdoorsystems.github.io/springs/
- **Hosting:** GitHub Pages, deploy from branch `main`, folder `/ (root)`
- **iPhone:** open the live URL in Safari → Share → Add to Home Screen

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole app: markup, styles, script, spring data, and the logo (embedded) |
| `apple-touch-icon.png` | 180×180 home-screen icon. Filename is referenced by `index.html`; keep it exact. |

No build step, no sign-in, no external data. Fonts load from Google Fonts and fall back to system fonts if offline.

## How it picks

Pair lift = (IPPT × 2 × turns) ÷ HMA. The pick is the pair whose lift is closest to door weight. Heights 6′0″–10′0″ in 3″ steps.

- **IPPT, dimensions, cycle ratings:** Northview Torsion Spring Reference (Updated 11/2026). Mixed pairs use the average IPPT of the two springs, as on the chart.
- **Drums:** 4″ standard-lift. Up to 8′2″: Canimex/Action D400-96 (400-8, HMA ≈2.27″). 8′3″–10′0″: D400-144 (400-12, HMA ≈2.29″). HMA = table multiplier × table turns for the height and track.
- **Turns to wind:** published turns for the height and track (Canimex/Action tables), rounded to the nearest quarter turn. 7′ = 8 / 7½ / 7¼ (15″ / 12″ / low headroom); 8′ = 8¾ / 8½ / 8; 10′ = 10½ / 10¼ / 10. Lift is computed at the turns actually wound (effective multiplier = HMA ÷ turns).
- **Low headroom** assumes front-mount double track on standard drums. Not valid for rear-mount or low-headroom drums.
- **Cycles:** the chart rates each spring at 7′ and 8′ (SSC turns 7.9 / 8.9). Stress is proportional to turns, so cycles are fit as cycles ∝ turns^−k through those two ratings, per spring. Below 7.9 turns the tool shows "> 7′ rating"; past 8.9 turns values are extrapolations, marked "est.". Under 10,000 shows in amber.
- **Wound length** = free length + turns × wire diameter, per spring (DDM).
- **Narrowest door that fits:** Σ over both springs of (free length + turns × wire diameter + 2.25″ cones) + allowance for drums, bearing plates, center bracket and clearance: `ALLOW` = 4″ (400-8) / 6″ (400-12), rounded up to the inch. The allowance is an estimate; tune `ALLOW` in `index.html` if field experience says otherwise.
- **Gold** is one spring sold with a standard (5-yr) or high-cycle (10-yr) warranty; it appears in both inventories.

## Updating

- **Spring inventory changes:** edit the `S` array in `index.html` (name, colors, dimensions, IPPT per spring, cycles @ 7′, cycles @ 8′, inventory flag: 0 standard, 1 high cycle, 2 both). The dimensions string must keep the `2 × .234 × 30` / `1 × … + 1 × …` format; door width and wound length are parsed from it. Keep it in step with the printed reference chart.
- **Deploy:** upload the changed file to `main`. Pages republishes in about a minute. On the iPhone, close and reopen the home-screen app.
