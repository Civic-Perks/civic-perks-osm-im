# Isle of Man — OpenStreetMap places and cities

The named places and the cities of **Isle of Man** (IM), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 9,092 places in 1 part(s) of this repository
- 1,353 cities, towns, villages and hamlets in 1 file(s) under `cities/`
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **1 city**, **4 towns** and 1,348 smaller settlements, 1,353 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| Douglas | city | 54.1498 | -4.4779 |
| Castletown | town | 54.0733 | -4.6532 |
| Onchan | town | 54.1749 | -4.4554 |
| Peel | town | 54.2229 | -4.6957 |
| Ramsey | town | 54.3217 | -4.3825 |

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
