# PostGIS-backed filtered OSM service — plan

Status: **proposed, not implemented.** Written 2026-12-03 against `main` @
`81cbc92`, replacing the earlier Overpass-incremental plan (issues #1–#9,
closed as superseded).

Each numbered brief is self-contained: context, required behaviour, files,
acceptance criteria, verification. Update the `Status:` line as you work and
record evidence in the issue, not in a chat log.

## What is being built

Replace the Overpass database and API with a PostGIS database served by a small
Overpass-QL-compatible shim, keeping the existing public contract at
`https://overpass.ea7klk.es`.

```
planet.osm.org minute/            one feed, ~68 MB/day compressed
        │
        ▼
  ingest (single writer, one cursor)
        │
        ├──► planet PBF  (single payload, updated in batches)
        │        ▲
        │        │ read-only lookups
        ├──► PostGIS DB (updated every minute)
        │        │
        │        └── reference resolution: retained rows -> recent_object -> PBF
        ▼
  pending-queue ──► closure resolver ──► PostGIS
        │
        ▼
  shim /api/interpreter ──► IngressRoute ──► overpass.ea7klk.es
```

Nothing queries a third party. Nothing is rebuilt on a schedule. Recovery is a
manual, documented action.

## The ordering problem, and why it drives the design

A PBF is a sorted, re-encoded container. Updating it means a full rewrite:
`pyosmium-up-to-date` writes `mktemp(suffix='-'+fname)` and `os.replace`s it
(`osmium/tools/pyosmium_up_to_date.py` lines 117 and 148). On the current
93.4 GiB payload that is ~93 GiB read + ~93 GiB written per invocation, measured
at ~2.7 GB/min → roughly 35 minutes per update.

So the PBF **cannot** be updated per minute. At 1440 updates/day it would be
~134 TB of write volume daily.

Therefore:

- the **database** is updated every minute;
- the **PBF** is updated in batches (default: every 6 hours);
- the PBF is consequently **behind** the database between batches.

That inverts the ordering rule from the previous plan (`db_sequence <=
pbf_sequence`). The new rule is:

> The PBF may lag the database, but every object changed within that lag window
> must be readable from somewhere fresher than the PBF.

That "somewhere" is `recent_object` (#11): every object touched by any diff is
stored, regardless of whether it is retained, for a retention period that must
exceed the PBF batch interval. Resolution order is therefore
**retained tables → `recent_object` → PBF**. This is why the design is correct
even though the PBF lags.

## Why PostGIS rather than Overpass

Measured, not asserted.

**The current database is 99% index.** On the live blue/green slot:

```
nodes.map      25.5 GB      all .bin files   ~0.3 GB
ways.map        4.4 GB      everything else  ~0.1 GB
relations.map  76.5 MB      ------
                 30.0 GB total, 29.9 GB of which is .map
```

And `.map` size is driven by ID space, not data. Same object count, different
ID spread, measured on Overpass 0.7.62.11:

```
20,000 nodes, contiguous ids   -> nodes.map =   262,144 bytes
20,000 nodes, stride 100,000   -> nodes.map = 5,242,880,000 bytes
```

**Dependency fanout is trivially low.** Measured over the whole filtered
extract:

```
ways                 153,802
way-node references  5,345,631
distinct nodes       5,267,754   mean fanout 1.015
fanout == 1          5,219,362   (99.1%)
fanout >= 10               661
fanout >= 100               21
```

A node move therefore rebuilds one way in 99.1% of cases. Materialised geometry
is cheap here, which is the opposite of the usual PostGIS-vs-Overpass advice.

**Measured on real data** (PostGIS 3.4, 20,000 real ways, 324,000 real nodes
loaded from the filtered extract):

```
build 20,000 way geometries                 833 ms
move 500 nodes -> 468 affected ways:
    reverse-index lookup                     72 ms
    recompute affected geometry             235 ms
gap detection over 332,712 edges            172 ms
orphan detection                            104 ms
serving query (bbox + centre, GIST)         2.4 ms
```

**And it deletes most of the machinery:** no `replicate_id`, no
`apply_osc_to_db.sh`, no `update_from_dir`, no dispatcher socket, no
`OVERPASS_DB_DIR` resolution trap, no blue/green slot cutover for updates. A
failed batch rolls back in a transaction instead of stalling a cursor.

## Consumer contract that must be preserved

Traced both consumers. There are two, both posting Overpass QL to
`/api/interpreter`.

`hamradiomap` (browser JS), from `hamradiomap-settings`:

```json
"overpassUrl": "https://overpass.ea7klk.es/api/interpreter",
"allowedTagKeys": [11 keys, all communication:amateur_radio:*],
"maxBboxAreaKm2": 50000000, "maxElements": 4000
```

and its query builder emits exactly:

```
[out:json][timeout:25];
(
  nwr["communication:amateur_radio:pota"](s,w,n,e);
  ...one line per selected key...
);
out count;          or          out center tags;
```

`pota-api` (Fusio adapter at `api.spainip.es/v1/overpass/interpreter`) was
observed sending `node(s,w,n,e); out 3;`.

So the shim needs bbox + tag match, `out count`, `out center tags`, `out body`,
and `out` with an explicit limit. No recursion, no `around`, no regex, no set
arithmetic. That is a small, bounded surface — but it is a surface the shim must
match exactly, including the JSON envelope, because the map checks
`Array.isArray(data.elements)`.

## Issues

| # | Title | Blocked by | Blocks |
| --- | --- | --- | --- |
| #10 | PostGIS schema and minute ingest | — | #11, #12, #13, #14, #16, #17 |
| #11 | Reference resolution and completeness guarantees | #10 | #14, #15 |
| #12 | Planet PBF maintainer | #10 | #15, #17 |
| #13 | Overpass-compatible query shim | #10 | #17, #18 |
| #14 | Bootstrap and initial load | #10, #11 | #15, #18 |
| #15 | Recovery: manual PBF re-download and rebuild | #11, #12, #14 | — |
| #16 | Deploy the PostGIS stack in `overpass-radio` | #10 | #18 |
| #17 | Status command and runbook | #10, #12, #13 | #18 |
| #18 | Cut over and decommission Overpass | #13, #14, #16, #17 | — |

```
wave 1   #10
wave 2   #11  #12  #13  #16
wave 3   #14
wave 4   #15  #17
wave 5   #18
```

## Settled decisions

1. **PostGIS is the system of record.** Not a mirror, not a cache.
2. **One ingest writer, one cursor.** Fetch each minute diff once, apply to the
   DB, record touched objects, and hand the same diff to the PBF maintainer.
   Two independent consumers of the same feed would double the downloads and
   destroy ordering guarantees.
3. **The PBF is batched, not minute-updated.** It cannot be otherwise; see
   above.
4. **`recent_object` covers the PBF lag.** Retention must exceed the batch
   interval with margin. Default: 6 h batch, 7 day retention (~500 MB).
5. **Dependency resolution is local**, order: retained → `recent_object` → PBF.
   No external Overpass, ever.
6. **One payload on disk at rest.** A manual re-download deletes before it
   downloads. Transient 2× during a PBF rewrite is unavoidable and budgeted.
7. **Recovery is manual and documented**, never scheduled.
8. **Geometry is materialised, with a completeness guard.** See #11 — this is
   the single most dangerous detail in the design.

## Open decisions for the owner

1. **PBF batch interval.** Default 6 h. Every hour would mean ~35 min of every
   hour spent rewriting 93 GB. Daily would widen the `recent_object` window and
   the post-crash replay. 6 h is the compromise.
2. **Relations.** Roots include 6,126 relations, some with up to 20 members.
   Default: store members and compute centroid/bbox on write. Alternative:
   materialise full relation geometry with `ST_Collect`, which is heavier and
   needs member geometry to exist first.
3. **Retention of `recent_object`.** Default 7 days. Recovery after a manual
   re-download of a 10-day-old dump may need 14 days to cover the gap. Make it
   configurable and set it to 14 days if you plan to recover that way.
4. **Whether the PBF stays at all.** It is needed only for first-sight
   resolution and recovery. If `recent_object` retention were made very long,
   the PBF could be dropped — but then a corrupt DB has no independent source.
   Recommendation: keep it.
5. **Decommissioning timeline.** Overpass stays running until #18 proves the
   shim under real traffic.

## Current cluster state (verified 2026-12-03 13:50Z)

Facts the plan depends on:

- `overpass-radio` namespace, node `spainip-k3s`, `/dev/md2` 436 GB with 147 GB
  free.
- PVCs: planet 220Gi (~160 GB used), filtered 25Gi, databases 100Gi (~30 GB
  used), state 5Gi.
- IngressRoute `overpass-radio` routes `Host(overpass.ea7klk.es)` →
  Service `overpass:80`, TLS via `acmeresolver`. The shim must take over that
  Service name, or the IngressRoute must change; #18 decides.
- No Postgres operator in the cluster. Existing databases are plain
  StatefulSets running `postgis/postgis:16-3.4` with `local-path` PVCs
  (`myota-test/myota-geo-postgres` is the pattern). #16 copies it.
- Default StorageClass `local-path` has `reclaimPolicy: Delete`;
  `retained-local-path` exists and has `Retain`. **Use `retained-local-path` for
  the database PVC** — a mistaken PVC delete must not destroy the system of
  record.
- PostGIS 3.4.3 verified working in this cluster.
- **The current Overpass service is degraded right now:** the active slot
  answers queries but reports `"timestamp_osm_base": ""`, and the green pod's
  database was retired by its own loop after the 12:00Z rebuild. The API still
  returns 200, so the shim's compatibility tests must assert on `elements`
  content, not just status codes.

## Constraints for every issue

- Do not touch the live Overpass path until #18. It is still serving
  `overpass.ea7klk.es`.
- Do not test against the production database. Use a scratch pod and a scratch
  database.
- `fleet/overpass-radio/workloads.yaml` carries an uncommitted
  `ttlSecondsAfterFinished: 3600` change from the 2026-12-03 DiskPressure
  incident. Preserve it.
- Keep `python -m unittest discover -s tests -v` green.
