# 0010 — PostGIS schema and minute ingest

- Status: proposed
- Blocked by: —
- Blocks: #11, #12, #13, #14, #16, #17
- Risk: high — this is the system of record and its only writer
- Size: large, new module, schema migrations, tests

## Why

Everything downstream — resolution, the shim, bootstrap, recovery — assumes this
schema and this ingest loop. Get the shape wrong and every later issue inherits
the mistake.

The schema is a direct translation of the OSM data model into four tables, plus
two support tables that the old design implemented as JSON files.

## Schema

```sql
CREATE EXTENSION IF NOT EXISTS postgis;

CREATE TABLE osm_node (
  id    bigint PRIMARY KEY,
  lat   double precision NOT NULL,
  lon   double precision NOT NULL,
  tags  jsonb NOT NULL DEFAULT '{}'::jsonb,
  geom  geometry(Point,4326)
        GENERATED ALWAYS AS (ST_SetSRID(ST_MakePoint(lon,lat),4326)) STORED
);
CREATE INDEX osm_node_geom_idx ON osm_node USING GIST (geom);
CREATE INDEX osm_node_tags_idx ON osm_node USING GIN (tags jsonb_path_ops);

CREATE TABLE osm_way (
  id         bigint PRIMARY KEY,
  tags       jsonb NOT NULL DEFAULT '{}'::jsonb,
  node_count int   NOT NULL,           -- see #11: guards partial geometry
  geom       geometry(LineString,4326),
  CONSTRAINT way_geom_complete
    CHECK (geom IS NULL OR ST_NPoints(geom) = node_count)
);
CREATE INDEX osm_way_geom_idx ON osm_way USING GIST (geom);
CREATE INDEX osm_way_tags_idx ON osm_way USING GIN (tags jsonb_path_ops);

CREATE TABLE osm_relation (
  id    bigint PRIMARY KEY,
  tags  jsonb NOT NULL DEFAULT '{}'::jsonb,
  geom  geometry(Geometry,4326)        -- centroid or collected, see open decision
);
CREATE INDEX osm_relation_geom_idx ON osm_relation USING GIST (geom);

-- ordered membership: this table IS the dependency catalog
CREATE TABLE way_node (
  way_id  bigint NOT NULL,
  pos     int    NOT NULL,
  node_id bigint NOT NULL,
  PRIMARY KEY (way_id, pos)
);
CREATE INDEX way_node_node_idx ON way_node (node_id);

CREATE TABLE relation_member (
  rel_id bigint NOT NULL,
  pos    int    NOT NULL,
  type   char(1) NOT NULL,             -- 'n' | 'w' | 'r'
  ref    bigint NOT NULL,
  role   text NOT NULL DEFAULT '',
  PRIMARY KEY (rel_id, pos)
);
CREATE INDEX relation_member_ref_idx ON relation_member (type, ref);

-- every object touched by any diff, retained independently of filtering
CREATE TABLE recent_object (
  key        text   NOT NULL,          -- 'node:123'
  version    int,
  deleted    boolean NOT NULL DEFAULT false,
  changed_at timestamptz NOT NULL,
  payload    jsonb NOT NULL            -- {tags, lat, lon, refs}
);
CREATE INDEX recent_object_key_idx ON recent_object (key, version DESC);
CREATE INDEX recent_object_age_idx ON recent_object (changed_at);

-- the ingest cursor. One row, enforced.
CREATE TABLE replication_state (
  id            boolean PRIMARY KEY DEFAULT true CHECK (id),
  sequence      bigint NOT NULL,
  timestamp     timestamptz NOT NULL,
  pbf_sequence  bigint NOT NULL,
  updated_at    timestamptz NOT NULL DEFAULT now()
);
```

Notes that are not negotiable:

- `way_node` and `relation_member` hold the *reference graph*. The previous
  design kept it as `refs` in a JSON catalog; here it is a table with an index
  in the direction the resolver needs (`node_id`).
- `osm_way.node_count` plus the CHECK constraint is the structural defence
  described in #11. Do not omit it.
- `replication_state.pbf_sequence` is written by #12; the DB must never assume
  they are equal.

## Ingest loop

One process, one writer, no concurrency. Per minute:

1. Read `replication_state.sequence`. Fetch `sequence+1` from
   `https://planet.openstreetmap.org/replication/minute/`. Retry with backoff;
   the feed lags and 404s on the newest sequence are normal.
2. If no object in the diff carries a `communication:amateur_radio*` key, the
   diff still matters for `recent_object` and for dependencies — but it does not
   change membership. Short-circuit the expensive path, still record touched
   objects.
3. In **one transaction**:
   - upsert every node/way/relation present in the diff into `recent_object`;
   - delete retained objects that appear in the diff with `visible="false"`;
   - upsert objects whose tags match the prefix into the retained tables;
   - for retained ways, replace `way_node` rows and set `node_count`;
   - for a retained object that *lost* its matching tag, remove it unless
     another retained object still references it (see #11);
   - enqueue any reference that is not present locally (#11 resolves it);
   - advance `replication_state.sequence` and `timestamp`.
4. Hand the same diff path to the PBF maintainer's queue (#12). Do not let the
   maintainer re-download it.

If step 3 fails, the transaction rolls back and the cursor does not advance.
That is the whole failure model — there is no cursor to get stuck, no partial
write, no dispatcher to stop.

## Closure trigger

When a diff makes an object newly tagged, its transitive dependencies may be
absent. The ingest does not resolve them inline; it enqueues, and #11 drains the
queue. Inline resolution inside the ingest transaction would block the cursor on
a PBF read of unbounded size.

Add a `pending_resolution` table:

```sql
CREATE TABLE pending_resolution (
  key        text PRIMARY KEY,
  first_seen bigint NOT NULL,     -- sequence that introduced it
  attempts   int NOT NULL DEFAULT 0,
  last_error text
);
```

## Acceptance criteria

- The schema applies cleanly to an empty PostGIS 16/3.4 database and to an
  existing one (idempotent migrations).
- A synthetic diff with a tagged way and two untagged nodes produces: the way in
  `osm_way`, its nodes in `osm_node`, its refs in `way_node`, all three in
  `recent_object`, and `node_count = 2`.
- `osm_way.node_count` is set correctly for every retained way.
- A diff with no matching tag still writes `recent_object` rows and still
  advances the cursor.
- A delete in the diff removes the retained row and marks `recent_object`
  deleted, keeping the tombstone for the retention window.
- A failed transaction leaves `replication_state` unchanged; retrying the same
  diff is idempotent.
- Two ingest processes cannot both write: the loop takes a Postgres advisory
  lock (`pg_try_advisory_lock`) and exits if it cannot get it.
- Feed gaps pause and retry rather than skipping a sequence.

## Verification

```
python3 -m unittest tests.test_postgis_ingest -v
python3 -m unittest discover -s tests -v
```

Tests run against a real PostGIS, not a mock — the SQL is the product here. Use
a scratch database created per test run (`CREATE DATABASE test_ingest TEMPLATE
template_postgis`), and skip with a clear message if no server is reachable so
the suite still passes on a laptop without Docker.

Rehearsal against real data: load a handful of real minute diffs into a scratch
database and compare retained object counts against the equivalent output of
`osmium tags-filter` on the same window.

## Out of scope

- Resolving references (#11).
- Any HTTP surface (#13).
- Loading the initial snapshot (#14).

## Open decisions

- `osm_relation.geom`: centroid of collected member geometry, or member-collected
  polygon? Recommendation: store `ST_Centroid(ST_Collect(...))` for the map,
  plus a `bbox geometry(Polygon)` for cheap pruning. Relational geometry is the
  expensive and ambiguous case; keep it simple.
- Whether `recent_object.payload` should hold the raw OSM XML fragment instead
  of normalised JSON. Recommendation: normalised JSON — the resolver needs
  refs and tags, and raw XML would have to be re-parsed on every lookup.
- Whether to partition `recent_object` by day. Recommendation: not until it is
  measurably slow; retention by `changed_at` with an index is enough at
  ~70 MB/day.
