# Fifth Era assets · v1.0.0

《第五纪元：钢铁、魔法、与战争》高清外链地图 + F01 低模 3D 城街资产包。

- **jsDelivr base (commit-pinned; jsDelivr's `@v1.0.0` exact-version cache may still serve the old engine):**  
  `https://cdn.jsdelivr.net/gh/Aandy333/fifth-era-assets@62f6870201e94427b16cb2e8a26eaec097870913/v1.0.0/`
- **Cloudflare R2 base (`r2.dev`, temporary/development endpoint):**  
  `https://pub-f898f0bdf2c1446b97c8aaefed2b3059.r2.dev/fifth-era/v1.0.0/`
- **Runtime commit / tag `v1.0.0`:** `62f6870201e94427b16cb2e8a26eaec097870913`
- Manifest: `v1.0.0/manifest.json`
- Repository: `https://github.com/Aandy333/fifth-era-assets`

## Assets

| File | Purpose |
| --- | --- |
| `v1.0.0/maps/world/terrain_day.webp` | Terrain / daylight basemap |
| `v1.0.0/maps/world/polity_day.webp` | Copperplate polity overlay basemap |
| `v1.0.0/maps/world/night_glow.webp` | Black-background night-light mask (`screen` / `lighter`) |
| `v1.0.0/maps/world/tiles/terrain/` | z=0..4 terrain tiles, 217 files |
| `v1.0.0/maps/world/tiles/polity/` | z=0..4 polity tiles, 217 files |
| `v1.0.0/astrolabe.css` | Astrolabe 2D engine + 2D/3D relay styles |
| `v1.0.0/astrolabe.js` | Astrolabe 2D engine; auto-loads HD basemaps and the lazy 3D relay |
| `v1.0.0/three.min.js` | Three.js r169 global build (MIT); never loaded on first screen |
| `v1.0.0/city3d.js` | F01 low-poly city/street module (`window.FE_CITY3D`) |
| `v1.0.0/cities/F01_3d.json` | F01 圣帕拉蒂姆 layout protocol data |

![Terrain preview](docs/preview-terrain.jpg)

![F01 3D city overview](docs/preview-city3d-engine.png)

![F01 3D night with R02 card](docs/preview-city3d-engine-night.png)

## HD basemap auto-loading

`v1.0.0/astrolabe.js` fetches `manifest.json` from the same CDN base and loads
`terrain_day.webp`, `polity_day.webp` and `night_glow.webp` as the day, polity and night-glow
basemaps. It falls back from R2 to jsDelivr. It reads a host-provided `#fe-var-bridge` so the card's
dynamic variables remain available, applies the third-continent affine mapping, and reads the
51 city coordinates from `manifest.cities`.

## F01 3D city relay

When the 2D view focuses and zooms into F01 — or the user chooses the “进入 3D 城郭” detail-card
button or the bottom 世界 / 地区 / 城市 / 街道 relay — `astrolabe.js` dynamically loads
`three.min.js`, `city3d.js` and `cities/F01_3d.json` from the active CDN base. The 3D canvas
cross-fades in over 2D; zooming out past `exitTo2DHeight` hands back to the 2D region view.

- First screen does not request Three.js, `city3d.js` or `cities/F01_3d.json`.
- F01 content: 15 POIs, 5 street gates, 5 ring walls, 372 rendered buildings (357 filled + 15 POIs —
  visual scale 2.2), 132 trees, 468 wall segments, 10 instanced archetype meshes.
- Draw calls: 14 static, 16 selected, 15 with weather points — below the 25 budget.
- Camera: FOV 40°, tilt 52°, heights 18–165 (default 85), `exitTo2DHeight` 175.
- Picking: raycast and DOM-label paths both fire `onSelectPoi` with the POI's `wbKey`;
  the detail card's 动身前往 button fires `onTravel(poi)`.
- Environment: day/dusk/night plus rain/snow/fog/dust/tide; fog distance adapts to camera height.
- Tests: 26/26 standalone checks and the 2D/3D integration checks pass with 0 unexpected runtime
  errors, including a 390 px mobile run. Only F01 has real 3D data; the other 50 cities use 2D.

More:

- [docs/CITY3D_SPEC.md](docs/CITY3D_SPEC.md) — architecture, data protocol, API and acceptance.
- [docs/CITY3D_TEST_REPORT.md](docs/CITY3D_TEST_REPORT.md) — integration/live-source test record.
- [docs/preview-city3d-engine.png](docs/preview-city3d-engine.png) — engine + 3D screenshot.
- [docs/preview-city3d-engine-night.png](docs/preview-city3d-engine-night.png) — night/rain + detail card.
- [docs/preview-city3d-mobile.png](docs/preview-city3d-mobile.png) — 390 px mobile standalone screenshot.
- [docs/preview-city3d-standalone.png](docs/preview-city3d-standalone.png) — standalone test page.

The full module source, build tools, test pages and write-up live in the project zip
(`fifth-era-map`); this repository only hosts the runtime assets and documentation.

## 51 city alignment

49 of 51 cities keep the card's existing coordinates. Because the third continent is mapped
into `0.74–0.96 × 0.06–0.34`, the two Eldritch cities move with it:

| City | Map X | Map Y |
| --- | --- | --- |
| F12 艾瑟瑞昂 | 0.8261 | 0.2423 |
| H14 维里迪安 | 0.8835 | 0.1577 |

The bundled engine applies the affine mapping and uses `cities[]` from `v1.0.0/manifest.json`.
If you wire the map pack into another engine, remove/disable the old `THIRD_SHIFT` and use those
coordinates. See `docs/city-alignment.csv` for all 51 rows.

The tile convention follows `build_map.py`: scaled-image pyramid, top-left origin, z=4 is native
4096×2560, each lower level halves both dimensions, 256 px tiles with transparent padding on edge
tiles.
