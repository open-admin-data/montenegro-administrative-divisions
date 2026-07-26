# Montenegro Administrative Divisions / Crna Gora



## Overview

| Item | Details |
|------|---------|
| Municipality | 21 |
| Locality | 179 |
| Coordinates | ✅ Included (all levels) |
| Formats | JSON, NDJSON, CSV |
| License | CC-BY-4.0 |
| Last Updated | 2026-07-26 |
| Website | [openadmindata.org/me](https://openadmindata.org/me/) |
| API | [openadmindata.org/api/me](https://openadmindata.org/api/me/) |

## Browse by Municipality

| # | Municipality | Localitys | Link |
|---|----|----|------|
| 1 | Bar | 9 | [Browse](divisions/bar-me01/) |
| 2 | Ulcinj | 1 | [Browse](divisions/ulcinj-me02/) |
| 3 | Budva | 6 | [Browse](divisions/budva-me03/) |
| 4 | Cetinje | 14 | [Browse](divisions/cetinje-me04/) |
| 5 | Rožaje | 0 | [Browse](divisions/rozaje-me05/) |
| 6 | Plav | 1 | [Browse](divisions/plav-me06/) |
| 7 | Herceg Novi | 3 | [Browse](divisions/herceg-novi-me07/) |
| 8 | Kotor | 8 | [Browse](divisions/kotor-me08/) |
| 9 | Andrijevica | 1 | [Browse](divisions/andrijevica-me09/) |
| 10 | Berane | 0 | [Browse](divisions/berane-me10/) |
| 11 | Bijelo Polje | 1 | [Browse](divisions/bijelo-polje-me11/) |
| 12 | Danilovgrad | 27 | [Browse](divisions/danilovgrad-me12/) |
| 13 | Kolašin | 4 | [Browse](divisions/kolasin-me13/) |
| 14 | Mojkovac | 1 | [Browse](divisions/mojkovac-me14/) |
| 15 | Nikšic | 10 | [Browse](divisions/niksic-me15/) |
| 16 | Plužine | 5 | [Browse](divisions/pluzine-me16/) |
| 17 | Pljevlja | 21 | [Browse](divisions/pljevlja-me17/) |
| 18 | Podgorica | 32 | [Browse](divisions/podgorica-me18/) |
| 19 | Tivat | 7 | [Browse](divisions/tivat-me19/) |
| 20 | Å avnik | 15 | [Browse](divisions/a-avnik-me20/) |
| 21 | Žabljak | 13 | [Browse](divisions/zabljak-me21/) |

## Data Files

| File | Format | Description |
|------|--------|-------------|
| [all-municipality.json](data/all-municipality.json) | JSON | All 21 municipality records |
| [all-locality.json](data/all-locality.json) | JSON | All 179 locality records |
| [all-flat.json](data/all-flat.json) | JSON | Levels 1-1 flat array |
| [all-flat.ndjson](data/all-flat.ndjson) | NDJSON | Streaming format |
| [all-flat.csv](data/all-flat.csv) | CSV | Spreadsheet format |
| [hierarchy.json](data/hierarchy.json) | JSON | Nested tree |
| [schema.json](data/schema.json) | JSON Schema | Data schema |

## Quick Start

### Python

```python
import json

with open("data/all-municipality.json", "r", encoding="utf-8") as f:
    data = json.load(f)

for r in data:
    print(f"{r['name']['local']} ({r['name']['en']}) — {r['children_count']['locality']} localitys")
```

### JavaScript

```javascript
import { readFileSync } from "fs";

const data = JSON.parse(readFileSync("data/all-municipality.json", "utf-8"));
console.log(`Total: ${data.length} municipalitys`);
```

## Schema

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Unique identifier |
| `level` | integer | 1=municipality, 2=locality |
| `level_name` | object | Level label (local + English) |
| `name.local` | string | Name in local script |
| `name.en` | string | English name |
| `name.slug` | string | URL-safe slug |
| `parent` | object/null | Parent division reference |
| `ancestors` | array | Full ancestor chain |
| `children_count` | object | Count of children per level |
| `zip_codes` | array | Postal codes (where available) |
| `geo.lat` | string | Latitude (WGS84) |
| `geo.lon` | string | Longitude (WGS84) |

Full schema: [data/schema.json](data/schema.json)

## Hierarchy Browse

```
divisions/{municipality-slug}/
```

Localitys are listed inline in each municipality's README.

## AI Integration

- [llms.txt](docs/llms.txt) — Quick reference for AI agents
- [llms-full.txt](docs/llms-full.txt) — Summary with per-municipality links
- [Per-municipality data](docs/llms-full/) — Full data by municipality

## Citation

```
Montenegro Administrative Divisions Dataset (CC-BY-4.0)
URL: https://github.com/open-admin-data/montenegro-administrative-divisions
```

See [CITATION.cff](CITATION.cff) for machine-readable citation.

## License

- **Data**: [CC-BY-4.0](LICENSE)

## Related

- [Open Admin Data](https://openadmindata.org) — Browse, search and explore administrative divisions for every country
- [open-admin-data](https://github.com/open-admin-data) — GitHub organization with all country repos
- [ListBase](https://www.listbase.org) — Structured reference data for every country
