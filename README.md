# Tunnels of Houston

Public map data and app support files for Tunnels of Houston, the app that gives turn-by-turn walking directions through Houston's downtown tunnels.

Agents: start with [AGENTS.md](AGENTS.md).

The website is down for now; only the pages and files the app and its App Store listing use are up.

## What's here

| Path | What it is |
|---|---|
| `index.html` | Bare page with the App Store and privacy policy links |
| `privacy.html` | The app's privacy policy (linked from the App Store) |
| `voice/v1/` | Voice guidance files the app downloads |
| `map-data/index.html` | Download page for the map database, with license and SHA-256 |
| `go/index.html` | Opens for a link shared from the app when the app isn't installed (place, building, route or two buildings) |
| `map-data/houston-tunnels.json` | The routing database the app uses (about 930 KB, about 220 KB gzipped) |
| `map-data/live/v1/manifest.json` | What the app checks for newer map data: `schema`, `rev`, `updated`, `sources`, `file`, `bytes`, `sha256` |
| `map-data/live/v1/tunnels-r<rev>-<sha12>.json` | The file the manifest names (same bytes as `houston-tunnels.json`; never changed once published; the newest 3 are kept) |
| `.github/workflows/check-map-data.yml` | Checks every push and PR: manifest, size, SHA-256, matching revs, safe text |
| `favicon.svg`, `apple-touch-icon.png` | Site icons |
| `.nojekyll` | Tells GitHub Pages to serve files as-is |
| `AGENTS.md`, `CLAUDE.md`, `anchor.config.json` | Agent instructions |

## Map database format

One minified JSON object. Top-level keys:

| Key | Contents |
|---|---|
| `meta` | `schema` (shape version), `rev` (goes up with every data change), `updated` (newest source check) and `sources` (dates of the OpenStreetMap snapshot, places check and tenants check), then source, `bbox` `[minLat, minLon, maxLat, maxLon]` covering every graph node, building and POI, hours text, notes, OSM license |
| `nodes` | `[lon, lat, level]` per graph node (level -1 = tunnel, 0 = street, 1 = skywalk) |
| `edges` | `[from, to, kind, ctx, meters, ...]`; `kind` is `t` tunnel, `s` sidewalk, `p` passage through a building, `k` skywalk, `lobby`, `elevator`, `escalator`, `stairs`, `street_door` |
| `canon` | Tunnel-connected buildings: id, name, address, location, hours |
| `buildings` | OSM building footprints for drawing the map (`c` links to a `canon` id when it has one) |
| `streets` | Street centerlines for drawing the map |
| `conn` | Entrances between street and tunnel level (`ver` = verified) |
| `pois` | Shops, food and services inside the tunnels (`v` = confirmed or likely) |
| `companies` | Office tenants by building |
| `branches` | Named tunnel and skywalk branches with colors |
| `nb` | Graph node to building id lookup |
| `ctx` | Names/labels referenced by `edges[3]` |
| `rules` | Default opening rule (OSM `opening_hours` syntax) |

### Known data issues

- 15 small street-level fragments (188 nodes: Fish Plaza, Bracewell Plaza, Saberioon Plaza, Hess Patio Deck and others) aren't connected to the main graph. No entrances or POIs sit on them.
- 16 building ids still carry a `NEW:` prefix (for example `NEW:hess_tower`). They resolve correctly; renaming them needs the generator so ids stay stable for the app.

## Where the app and generator live

The iPhone app, the Apple Watch app and the data generator are in the private repo [mstanford23/Houston_Tunnels_System_App](https://github.com/mstanford23/Houston_Tunnels_System_App). They aren't copied here.

- `tools/build_data.py` builds `app/data.js` (`window.TUNNEL_DATA = {...}`) from the OSM extracts and research files in `raw/`. `python tools/build_data.py --check` rebuilds in memory and exits 1 if `app/data.js` is out of date.
- `map-data/houston-tunnels.json` in this repo is that same object saved as plain JSON. The generator computes `meta.bbox` to cover every node, building footprint, place and building center, so nothing needs widening after an export.

## Updating the database

The app checks `map-data/live/v1/manifest.json` (at most twice a day) and downloads a newer `rev`, so publishing here updates phones without an App Store release. Apps keep their built-in copy when anything doesn't check out.

Publishing is automatic: when the app's map data changes, a workflow in the app repo runs `tools/publish_data.py` (the build check plus the app's own data checks) and pushes the versioned file, the manifest, `houston-tunnels.json` and the SHA-256, size and date on `map-data/index.html` here. The "Check map data" workflow checks every push and PR, including that the `rev` never goes down and a published file never changes.

`python tools/publish_data.py <path> --check` exits 1 if this site is behind the app's data. Never edit the files in `map-data/live/` by hand.

## License

Map data © OpenStreetMap contributors, under the [Open Database License 1.0](https://opendatacommons.org/licenses/odbl/1-0/). See `LICENSE`.
