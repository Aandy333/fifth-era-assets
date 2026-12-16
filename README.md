# Fifth Era map assets · v1.0.0

《第五纪元：钢铁、魔法、与战争》高清外链地图资产包。

- jsDelivr base (commit-pinned; jsDelivr's `@v1.0.0` permanent cache still serves the pre-HD engine):  
  `https://cdn.jsdelivr.net/gh/Aandy333/fifth-era-assets@b97d7ee87ba03f4a4c714a3b736fabccb54723af/v1.0.0/`
- Cloudflare R2 base (`r2.dev`, temporary/development endpoint):  
  `https://pub-f898f0bdf2c1446b97c8aaefed2b3059.r2.dev/fifth-era/v1.0.0/`
- Manifest: `v1.0.0/manifest.json`
- `v1.0.0/` contains three 4096×2560 WebP q85 maps plus 434 tiles (`z=0..4`, 256 px).
- Repository: `https://github.com/Aandy333/fifth-era-assets`

## Assets

| File | Purpose |
| --- | --- |
| `v1.0.0/maps/world/terrain_day.webp` | Terrain / daylight basemap |
| `v1.0.0/maps/world/polity_day.webp` | Copperplate polity overlay basemap |
| `v1.0.0/maps/world/night_glow.webp` | Black-background night-light mask (`screen` / `lighter`) |
| `v1.0.0/maps/world/tiles/terrain/` | z=0..4 terrain tiles, 217 files |
| `v1.0.0/maps/world/tiles/polity/` | z=0..4 polity tiles, 217 files |
| `v1.0.0/astrolabe.css` | Astrolabe shell styles extracted from the card |
| `v1.0.0/astrolabe.js` | Astrolabe engine extracted from the card; auto-loads the three HD basemaps |

![Terrain preview](docs/preview-terrain.jpg)

![51 city alignment check](docs/preview-alignment-check.jpg)

## HD basemap auto-loading

`v1.0.0/astrolabe.js` fetches `manifest.json` from the same CDN base and loads
`terrain_day.webp`, `polity_day.webp` and `night_glow.webp` as the day, polity and night-glow
basemaps. It falls back from the R2 source to jsDelivr. It also reads a host-provided `#fe-var-bridge` so the card's dynamic variables remain available, and mirrors the map pack's
third-continent affine mapping and reads the 51 city coordinates from `manifest.cities`.

## 51 city alignment

49 of 51 cities keep the card's existing coordinates. Because the third continent is mapped
into the brief's `0.74–0.96 × 0.06–0.34` box, the two Eldritch cities move with it:

| City | Map X | Map Y |
| --- | --- | --- |
| F12 艾瑟瑞昂 | 0.8261 | 0.2423 |
| H14 维里迪安 | 0.8835 | 0.1577 |

The bundled engine applies the affine mapping and uses `cities[]` from `v1.0.0/manifest.json`.
If you wire the map pack into another engine, remove/disable the old `THIRD_SHIFT` and use those
coordinates. See `docs/city-alignment.csv` for all 51 rows.

`astrolabe.css` / `astrolabe.js` are the engine files extracted from the card with
`extract_from_card.py` and are now included next to `manifest.json`.

The tile convention follows `build_map.py`: scaled-image pyramid, top-left origin, z=4 is
native 4096×2560, each lower level halves both dimensions, 256 px tiles with transparent
padding on edge tiles.
