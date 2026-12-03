# 0014 — Bootstrap and initial load

- Status: proposed
- Blocked by: #10, #11
- Blocks: #15, #18
- Risk: medium — a wrong baseline poisons everything after it
- Size: medium, one-shot loader

## Why

The database starts empty. It has to be filled from the planet PBF in a way
that:

- seeds every retained object with correct geometry and refs;
- seeds `recent_object` and `replication_state` so the ingest can start at the
  right sequence and the resolver has its overlay;
- leaves `way_node` complete enough that the completeness constraint passes for
  every retained way.

This runs **once per deployment**, and again only after a recovery (#15). It is
never scheduled.

## What to build

A one-shot job, `postgis-bootstrap`, in the same image as the ingest.

### Steps

1. Read the PBF header for `osmosis_replication_sequence_number` and
   `osmosis_replication_timestamp`. Refuse to run if there is no sequence
   number — a fresh dump has only a timestamp, and starting from an unknown
   position would silently skip diffs. Message must say to run the PBF
   maintainer (or #15) first to advance it.

2. `osmium tags-filter` the payload to a temporary filtered PBF:

   ```
   osmium tags-filter planet.osm.pbf 'nwr/communication:amateur_radio*' \
     -o filtered.osm.pbf --progress --overwrite
   ```

   Do **not** pass `-R`/`--omit-referenced`; the whole point is that referenced
   objects come along. This run is the one place where "let osmium compute the
   closure" is correct and fast.

3. Load into PostGIS with `osmium export` or a PBF reader, in this order:
   nodes → ways → relations, batching commits. Use `COPY` for throughput, not
   row-by-row inserts.

4. Populate `way_node` and `relation_member` from the filtered PBF. This is the
   reference graph and must be exact — a missing edge is an orphan bug later.

5. Materialise geometry:
   - nodes: generated column, automatic;
   - ways: the guarded `ST_MakeLine` from #11;
   - relations: centroid per the decision in #10.

6. Seed `recent_object` from the filtered PBF. This matters: without it, the
   first diff after bootstrap may reference an object modified just before the
   PBF batch window, and the resolver would have no fresher source than a PBF
   that is already current-at-bootstrap. Seeding costs one write per object and
   closes the gap from the start.

7. Seed `replication_state`:

   ```
   sequence     = PBF header sequence
   timestamp    = PBF header timestamp
   pbf_sequence = same
   ```

   Do not seed from upstream head — that would skip every diff in between.

8. Assert the invariants before declaring success:
   - every retained way has `geom IS NOT NULL` and satisfies the CHECK;
   - no `way_node` row references a node absent from `osm_node`;
   - no `relation_member` row references a missing object;
   - `replication_state` has exactly one row.

   A bootstrap that violates any of these must fail loudly rather than leave a
   database that looks healthy and serves wrong data.

### Idempotency and cost

- `--dry-run` prints counts and the sequence it would seed, writes nothing.
- A second run without `--force` exits 0 with "already bootstrapped".
- Use a schema-swap pattern for re-runs: load into `osm_node_new` etc., then
  rename inside one transaction. A 30-minute load that fails at minute 29 must
  not leave a half-populated system of record.

Estimated cost from measured data: the filtered extract is 57 MB PBF expanding
to ~14,414 roots and ~5.27M node rows; expect single-digit minutes for the load
plus the geometry pass, on the order of the 160 s measured for the last Overpass
import.

## Acceptance criteria

- `--dry-run` writes nothing and reports the PBF sequence, root counts, and the
  sequence it would seed.
- A run from a PBF with no sequence number fails with the documented message.
- After a real run: retained counts match the filtered PBF exactly
  (roots + dependencies), and the four invariants above hold.
- `replication_state.sequence` equals the PBF header sequence, not the upstream
  head.
- Re-running without `--force` is a no-op.
- A deliberately interrupted run leaves the previous database untouched (test
  the schema-swap path).

## Verification

```
python3 -m unittest tests.test_bootstrap -v
python3 -m unittest discover -s tests -v

# after a real run, against the scratch database
psql -c "SELECT count(*) FROM osm_way WHERE geom IS NULL"          -- expect 0
psql -c "SELECT count(*) FROM way_node wn LEFT JOIN osm_node n ON n.id=wn.node_id WHERE n.id IS NULL"  -- expect 0
psql -c "SELECT count(*) FROM relation_member rm WHERE NOT EXISTS (SELECT 1 FROM osm_node n WHERE rm.type='n' AND n.id=rm.ref)"  -- expect 0
psql -c "SELECT sequence, pbf_sequence FROM replication_state"
```

Cross-check the retained count against the known figure for the current
extract: 4,153 root nodes, 3,635 root ways, 6,126 root relations.

## Out of scope

- Recovery from a lost or corrupt database (#15).
- Loading diffs (#10).
- Serving (#13).

## Open decisions

- Whether bootstrap should also import the ~5.27M dependency nodes into
  `osm_node` or keep them only in `way_node`/`recent_object`. Recommendation:
  import them — the completeness constraint, the `ST_MakeLine` join, and the
  fanout analysis all assume node rows exist.
- Whether to seed `recent_object` with the full filtered PBF or only with
  objects modified within retention. Recommendation: full, because the PBF's
  own timestamp is the bootstrap sequence and there is nothing fresher.
