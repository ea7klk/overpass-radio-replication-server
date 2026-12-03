# 0013 — Overpass-compatible query shim

- Status: proposed
- Blocked by: #10
- Blocks: #17, #18
- Risk: high — it is the entire public contract; a mismatch breaks the live map
- Size: large, parser plus SQL generation plus compatibility tests

## Why

Two consumers post Overpass QL to `/api/interpreter` and expect Overpass's JSON
envelope. Neither will be changed. The shim must answer them from PostGIS.

This is the only part of the new system that has a hostile requirement: it must
be bug-compatible with a query language it does not implement in general.

## The actual surface

Traced from the deployed consumers, not from documentation.

`hamradiomap` — `hamradiomap-settings` configmap:

```json
"overpassUrl": "https://overpass.ea7klk.es/api/interpreter",
"allowedTagKeys": [
  "communication:amateur_radio:beacon",
  "communication:amateur_radio:callsign",
  "communication:amateur_radio:digipeater",
  "communication:amateur_radio:EcholinkID",
  "communication:amateur_radio:link",
  "communication:amateur_radio:pota",
  "communication:amateur_radio:repeater",
  "communication:amateur_radio:sdr",
  "communication:amateur_radio:sota",
  "communication:amateur_radio:wca",
  "communication:amateur_radio:wwff"
]
```

and its `buildQuery` emits:

```
[out:json][timeout:25];
(
  nwr["<key>"](south,west,north,east);
  ...
);
out count;            // then
out center tags;
```

It reads `data.elements` and asserts `Array.isArray`. It reads a count from
`out count` and rejects unreadable counts.

`pota-api` (Fusio, `api.spainip.es/v1/overpass/interpreter`) was observed
sending `node(s,w,n,e); out 3;`.

So the required grammar is:

- settings block: `[out:json]`, optional `[timeout:N]`
- one or more statements, each optionally inside a `( ... );` union
- selectors: `node|way|relation|nwr` `["key"]` or `["key"="value"]`
  `(bbox)` where bbox is `s,w,n,e`
- output: `out;`, `out N;`, `out count;`, `out center;`, `out tags;`,
  and combinations (`out center tags`, `out body`, `out meta`)

Anything outside that grammar must fail loudly with an Overpass-shaped error,
not silently return empty. Silent empties are how a shim gets a reputation for
"being broken sometimes".

## Response format

Match Overpass exactly:

```json
{
  "version": 0.6,
  "generator": "overpass-radio-postgis-shim 1.0",
  "osm3s": {
    "timestamp_osm_base": "<replication_state.timestamp>",
    "copyright": "The data included in this document is from www.openstreetmap.org. The data is made available under ODbL."
  },
  "elements": [ ... ]
}
```

`timestamp_osm_base` must be populated from `replication_state`. The current
Overpass deployment returns `""` here because its database was imported without
a version; do not copy that defect — but do note that consumers tolerate it, so
a non-empty value is an improvement, not a compatibility risk.

`out count` returns:

```json
{ "version": 0.6, "generator": "...", "osm3s": {...},
  "elements": [ { "type": "count", "id": 0, "tags": { "nodes": "0", "ways": "12", "relations": "0", "total": "12" } } ] }
```

Element shape for `out center tags`:

```json
{ "type": "way", "id": 123, "center": {"lat": 50.9, "lon": 7.1},
  "tags": {"communication:amateur_radio:pota": "DE-0133"},
  "bounds": {"minlat":..,"minlon":..,"maxlat":..,"maxlon":..} }
```

`nodes` carry `lat`/`lon` instead of `center`.

## SQL generation

Never interpolate. Build a parameterised query per selector:

```sql
SELECT id, 'way' AS type, tags,
       ST_Y(ST_Centroid(geom)) AS lat, ST_X(ST_Centroid(geom)) AS lon
FROM osm_way
WHERE geom && ST_MakeEnvelope($1,$2,$3,$4,4326)
  AND tags ? $5                       -- key present
```

Key-presence uses `tags ? $key`; value match uses `tags->>$key = $value`.
Union across selectors with `UNION ALL`. Apply `LIMIT` for `out N`, and for
`out count` run `count(*)` per type before any limit.

Reject a bbox larger than the configured maximum (the consumer already caps at
50,000,000 km², but the shim must not be the weaker of the two). Compute area
server-side and return an Overpass-style error rather than exhausting memory.

`geom IS NULL` rows are excluded everywhere. That is the contract from #11: a
way we could not complete is not served at all.

## Interfaces

- `GET /api/interpreter?data=...` and `POST /api/interpreter` with
  `application/x-www-form-urlencoded`.
- `GET /api/status` returning a short text block, because tooling and the
  existing health checks probe it.
- Health endpoint separate from `/api/interpreter`, so the readiness probe does
  not have to issue a query. (The current probe issues
  `[out:json];node(1);out;` every 10 s; that is 8,640 queries/day of pure
  noise.)

## Acceptance criteria

- The exact `hamradiomap` query for each of the 11 keys returns a JSON body
  whose `elements` is an array with the expected `type`/`id`/`center`/`tags`.
- `out count` returns the `count` element with `nodes`/`ways`/`relations`/`total`
  as strings, matching Overpass.
- `node(s,w,n,e); out 3;` returns at most 3 elements.
- A malformed query returns HTTP 400 with a JSON or HTML error body, never an
  empty `elements` array.
- A bbox over the area cap returns a clear error.
- Ways with `geom IS NULL` never appear.
- Responses are compatible with gzip/Brotli negotiation at the ingress (the
  current deployment compresses; the shim should not assume the client).
- The captured real queries from both consumers, stored as fixtures, all pass.

## Verification

```
python3 -m unittest tests.test_shim_parser tests.test_shim_api -v
python3 -m unittest discover -s tests -v

# against a scratch instance
curl -s -G http://localhost:8080/api/interpreter \
  --data-urlencode 'data=[out:json];nwr["communication:amateur_radio:pota"](50.9,7.0,51.0,7.3);out count;' | jq .
curl -s -G http://localhost:8080/api/interpreter \
  --data-urlencode 'data=[out:json];nwr["communication:amateur_radio:pota"](50.9,7.0,51.0,7.3);out center tags;' | jq '.elements[0]'
```

Record the fixtures from the live Overpass **before** #18 so there is a golden
output to diff against. Do it now, while Overpass is still answering:

```
curl -s -G https://overpass.ea7klk.es/api/interpreter --data-urlencode \
  'data=[out:json];nwr["communication:amateur_radio:pota"](50.9,7.0,51.0,7.3);out count;'
```

Note: the live service currently reports `"timestamp_osm_base": ""` and its
element output for this bbox may be empty because the active database was
rebuilt without a version. Capture the fixtures, but treat an empty
`elements` array as "service broken", not "expected output".

## Out of scope

- Full Overpass QL. If a future consumer needs recursion or `around`, that is a
  new issue — do not grow this parser speculatively.
- Authentication or rate limiting.
- Caching.

## Open decisions

- Language and framework. Recommendation: Python + FastAPI/Starlette, because
  the repository is already Python and the ingest shares the schema types.
  A Go service would be faster but adds a second toolchain for a
  low-traffic endpoint (one non-probe request in three hours, measured).
- Whether to keep `/api/status` minimal or emulate Overpass's full status text.
  Recommendation: minimal plus `timestamp_osm_base` and rates; nothing parses
  the rest.
