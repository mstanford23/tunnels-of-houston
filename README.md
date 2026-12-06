# Tunnels of Houston

Website and public map data for Tunnels of Houston, the app that gives turn-by-turn walking directions through Houston's downtown tunnels.

Agents: start with [AGENTS.md](AGENTS.md).

Live site: https://mstanford23.github.io/tunnels-of-houston/

## What's here

| Path | What it is |
|---|---|
| `index.html` | Landing page (what the project is, hours, help link, donations) |
| `map-data/index.html` | Download page for the map database, with license and SHA-256 |
| `go/index.html` | Opens for a link shared from the app when the app isn't installed (place, building, route or two buildings) |
| `map-data/houston-tunnels.json` | The routing database the app uses (about 930 KB, about 220 KB gzipped) |
| `favicon.svg`, `apple-touch-icon.png` | Site icons |
| `.nojekyll` | Tells GitHub Pages to serve files as-is |
| `AGENTS.md`, `CLAUDE.md`, `anchor.config.json` | Agent instructions |

## Map database format

One minified JSON object. Top-level keys:

| Key | Contents |
|---|---|
| `meta` | Source, `bbox` `[minLat, minLon, maxLat, maxLon]` covering every graph node, building and POI, hours text, notes, OSM license |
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

1. In the app repo, run `python tools/build_data.py`.
2. Copy the object from `app/data.js` into `map-data/houston-tunnels.json` as minified JSON (`separators=(',', ':')`, `ensure_ascii=False`).
3. Update the SHA-256 on `map-data/index.html`:

```
shasum -a 256 map-data/houston-tunnels.json
```

## License

Map data © OpenStreetMap contributors, under the [Open Database License 1.0](https://opendatacommons.org/licenses/odbl/1-0/). See `LICENSE`.
