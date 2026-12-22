# Mtaa — Kinzudi 3D Plot, Road Width & Construction Budget Planner

Interactive Three.js 3D neighborhood planner for Kinzudi, Dar es Salaam (`-6.714881, 39.1761432`), mapping compound plots, houses, measured road corridor widths, SRTM 30m elevation/drainage slope, and construction cost estimates.

## Features
- **3D Neighborhood Model (`index.html`)**: 18 digitized compound plots (15 directly fronting the proposed roads), 99 buildings (24 core digitized houses + 75 surrounding OpenStreetMap footprints), and surrounding unpaved tracks.
- **Measured Road Corridors (237.2 m total)**:
  - `R-1A` South Entrance Pinch Gate: `18.6 m` (`3.5–4.0 m` wall-to-wall)
  - `R-1B` SW Curve & Junction Throat: `33.7 m` (`5.2–8.5 m` clear)
  - `R-2` North Leg: `57.3 m` (`4.4–5.2 m` wall-to-wall)
  - `R-3` Northeast Spur: `44.4 m` (`4.4–5.1 m` wall-to-wall)
  - `R-4A` East Branch (Walled Section): `49.0 m` (`4.8–5.6 m` wall-to-wall)
  - `R-4B` East Branch (Swale & Trees Outfall): `34.2 m` (`3.5–4.6 m` usable)
- **Elevation & Stormwater Drainage**: Draped over SRTM 30m elevation data (`87–113 m` ASL) showing macro slope northward along `R-2` and eastward along `R-3`/`R-4` into the eastern vegetated drainage swale (`~95.5 m` outfall).
- **Live Construction Budget & BoQ Export**: Compare Murram/Gravel, Interlocking Cabros Pavers, Reinforced Concrete (150 mm C25), and Asphalt Tarmac with editable TZS/USD unit rates, per-plot cost sharing, and CSV export.

## Files
- `index.html` — Self-contained Three.js 3D planner and BoQ calculator
- `site_data.js` — Structured geometry, elevation grid, and road metadata
- `esri_wayback_kinzudi_2025-01-18.png` — Esri World Imagery reference capture (`2025-01-18`)

## Local Preview
```bash
python3 -m http.server 8080
```
Then open `http://localhost:8080/index.html`.
