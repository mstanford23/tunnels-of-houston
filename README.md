# Tunnels of Houston

Static site and offline map database for Houston's downtown pedestrian tunnel system.

Live site: https://mstanford23.github.io/tunnels-of-houston/

## What's here

| Path | What it is |
|---|---|
| `index.html` | Landing page (what the project is, hours, help link, donations) |
| `map-data/index.html` | Download page for the map database, with license and SHA-256 |
| `map-data/houston-tunnels.json` | The offline routing database (about 930 KB, about 220 KB gzipped) |
| `favicon.svg`, `apple-touch-icon.png` | Site icons |
| `.nojekyll` | Tells GitHub Pages to serve files as-is |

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
- The script that builds this JSON isn't in this repo yet.

## Updating the database

After replacing `map-data/houston-tunnels.json`, update the SHA-256 on `map-data/index.html`:

```
shasum -a 256 map-data/houston-tunnels.json
```

## License

Map data © OpenStreetMap contributors, under the [Open Database License 1.0](https://opendatacommons.org/licenses/odbl/1-0/). See `LICENSE`.
