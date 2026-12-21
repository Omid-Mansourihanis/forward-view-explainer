# Forward View: interactive explainer

An interactive 3D page for a proposed study: measure, block by block and from open maps, how much of the
street ahead a driver can see, and test it against operating speeds and injury crashes on California
streets. English by default; Persian at `index.html#fa`.

It has six parts:

1. **Street builder.** A schematic street in Three.js. Change the road width, sidewalks, setbacks, lots,
   gaps, posted limit, look-ahead time and distance; add street trees, parked cars and hedges; drive the
   block or switch to the driver's eye, plan view or the open-data layers. The forward opening θ(R), the
   closed form, the wall distances and the segment median are computed live with the rule of the two
   manuscripts (73 rays 2.5° apart, rays up to 1,200 ft, wall distance as the median of the rays within 20°
   of perpendicular, capped at 300 ft).
2. **Look-ahead.** θ against R for the street you built, next to the Manhattan class means (Table 7).
3. **Road and room.** A cross-section of the street, with r = 0.22 and the cross-validated R² values (Tables 4 and 5).
4. **Photo check.** The 258 levelled Mapillary panoramas: means, rank correlation, blocked share and blockers,
   recomputed in the browser for R = 40 to 160 ft, a scatter of every point and the 73 rays of any point.
5. **Crashes.** The pre-specified rate ratio and Table A.2 as a forest plot, with what the result does not show.
6. **California study.** Policy context (AB 43, the Caltrans speed-limit manual), four questions, data, work plan
   and where it could fail, with sources.

## View it

Online: https://omid-mansourihanis.github.io/forward-view-explainer/ (served with GitHub Pages from the `main` branch).

Locally, the page needs a web server because it loads ES modules and a JSON file:

```bash
python3 -m http.server 8000
# then open http://localhost:8000/
```

## What is measured and what is illustrative

- The street builder is schematic. Its trees, cars, hedges and their eye-level widths are assumptions; the
  page says so where they appear. The two Fig. 1b streets of the Manhattan manuscript reproduce its values
  (32.5° and 82.5° at R = 80 ft).
- `data/panoramas.json` holds the 258 panorama points of `web/points.json`, one record per line: footprint
  distances `f`, calibrated photo distances `i` (both in feet, rounded to whole feet) and the blocker group
  `b` of each ray (0 none, 1 building, 2 vehicle, 3 vegetation, 4 fence or wall). Recomputed from this file,
  the means, the rank correlation, the blocked share and the blocker shares equal Tables 5 to 7 of the
  validation manuscript at 40, 60, 80, 100, 120 and 160 ft.
- The crash results and the Manhattan summary numbers are typed in from the manuscript's tables
  (Tables 4, 5, 7 and 12 to 14, and A.2); they are not recomputed here.
- Both manuscripts are unpublished and not peer reviewed.

## Files

| Path | What it is |
|---|---|
| `index.html` | The page (HTML, CSS and one module script) |
| `data/panoramas.json` | The panorama ray table used by the photo check |
| `vendor/three.module.js`, `vendor/OrbitControls.js` | three.js r170 (MIT, `vendor/THREE-LICENSE.txt`) |
| `fonts/` | Overpass and Vazirmatn variable fonts (SIL Open Font License, licence files included) |

## Credits

Street and building data © OpenStreetMap contributors (ODbL). Photo distances were measured from Mapillary
images (CC BY-SA 4.0); each point links to its image on Mapillary.

## AI assistance

The page's code, layout and explanatory text were drafted with Claude (Anthropic) from the author's
manuscripts, code and data. The research and all reported results are the author's.

## How to cite

Mansourihanis, O. (2026). Forward View: interactive explainer of footprint-based forward views and their
image-based check in Manhattan. https://github.com/Omid-Mansourihanis/forward-view-explainer
