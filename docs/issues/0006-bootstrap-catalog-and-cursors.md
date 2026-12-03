# 0006 — Bootstrap catalog, cursors, and the replica baseline

- Status: proposed
- Blocked by: #3, #5, #9
- Blocks: #4, #7
- Risk: medium — a wrong cursor either replays weeks of diffs or silently skips
  them
- Size: medium, one offline job plus tests

## Why

Nothing can start today. Verified on 2026-12-03:

- no `catalog.json` exists anywhere under `/srv/overpass-radio`;
- `db/blue/replicate_id` does not exist, and `db/blue` has
  `osm_base_version` containing only `\n`;
- the replica directory does not exist;
- the API reports `"timestamp_osm_base": ""`, consistent with a database
  imported without a version.

`minute_worker.run` raises immediately when `db_dir/replicate_id` is missing
(`raise RuntimeError(f"database has no initialized replicate_id: {db_dir}")`),
and `apply-minute.sh` exits 2 for the same reason. The bootstrap has to
establish, consistently:

- a catalog whose `roots` match the objects in the active database;
- a per-slot `replicate_id` that says "the database contains everything up to
  sequence N";
- a replica `replicate_id` that says "N is published";
- a `minute.sequence.state` checkpoint.

## What to build

A one-shot job, `overpass-radio-bootstrap`, that runs in the replicator image
with the `filtered`, `databases`, `planet`, and `state` PVCs mounted. It must be
idempotent, refuse to clobber existing state without `--force`, and support
`--dry-run` that prints the plan and writes nothing.

This is a one-time implementation step, not a recurring job. It exists to move
from the current full-rebuild pipeline to the incremental one exactly once.
Nothing schedules it.

Steps:

1. Read the active slot from `state/active-slot`.
2. Determine the database's data timestamp. Prefer the version recorded in
   `state/snapshot-metadata.json` only if it can be tied to the slot: compare it
   with the PBF header sequence stored in `state/minute.sequence.state`
   (currently `7398186`) and the timestamp `2026-12-02T18:58:40Z`. If the
   active database was rebuilt by a repair since that file was written, the
   two disagree — in that case read `db/<slot>/osm_base_version`; if it is empty
   or unparseable, fail with a clear message telling the operator which repair
   path to use (see "Versionless database" below).
3. Seed `db/<slot>/replicate_id` with the sequence. Do **not** guess it from
   the current upstream sequence: that would skip every diff in between.
4. Build `catalog.json` from the filtered PBF. `radio_overpass/initial_import.py`
   already has `build_catalog(xml_path, output_path, prefix)`, but it needs XML
   (`osmium cat pota_filtered.osm.pbf -o filtered.osm`); the 57 MB PBF expands
   to a large XML, so stream it into a temporary directory on the filtered PVC
   and remove it afterwards. Use the same `roots`/`dependencies`/`refs` shape.
5. Write `replica/replicate_id` equal to the slot cursor, and
   `state/minute.sequence.state` equal to the same number.
6. Write `state/bootstrap.json` with the slot, sequence, timestamp, catalog
   counts, and the source file used, so later issues can prove what happened.
7. Assert the reference precondition (#9) before finishing: exactly one planet
   payload on disk, and `db_sequence <= pbf_sequence` for the slot just seeded.
   A bootstrap that leaves the database ahead of the reference has created the
   corruption #9 exists to prevent, and must fail rather than report success.

### Versionless database

`db/blue` was imported by `update_database` without `--version`. Whether
`update_from_dir --version=<ts>` can adopt such a database is exactly the
question the 0005 rehearsal answers:

- If **yes**: bootstrap only seeds the cursor; the first applied diff sets the
  version and `timestamp_osm_base` becomes non-empty.
- If **no**: bootstrap must instead import the filtered PBF into the standby
  slot with `--version=<pbf header timestamp>`, seed that cursor, cut over to it
  through the existing blue/green procedure, and leave the old slot to be
  rebuilt. Document which branch ran in `state/bootstrap.json`.

Do not implement both branches speculatively; implement the one the rehearsal
proved, and keep the other as an explicit error message.

### Backfill

The catalog and the database must agree. `build_catalog` derives both `roots`
and `dependencies` from the filtered PBF, which is exactly the content of the
imported database, so they agree by construction as long as the PBF used is the
one that was imported. Record the PBF's `osmium fileinfo` timestamp and size in
`bootstrap.json` and refuse to proceed if the PBF on disk is newer than the
database timestamp by more than one repair interval — that means a rebuild ran
after the extract and the operator must say which database is authoritative.

## Acceptance criteria

- `--dry-run` prints the slot, the derived sequence and timestamp, catalog
  counts from the PBF, and the files it would write; it writes nothing.
- A second run without `--force` exits 0 with "already bootstrapped" and changes
  nothing.
- After a real run, `minute_worker` starts without the
  "no initialized replicate_id" error, and `apply-minute.sh` passes its
  precondition.
- `catalog.json` parses and every key in `dependencies` is reachable from
  `roots` through `refs` (this is the invariant 0002 maintains).
- `bootstrap.json` names the PBF file, its header timestamp and sequence, the
  slot, and the catalog counts.
- Running the job with the active database mid-import (a `building-slot` marker
  present) refuses to run.

## Verification

```
kubectl -n overpass-radio create job --from=cronjob/... # or a dedicated manifest
kubectl -n overpass-radio logs job/overpass-radio-bootstrap
kubectl -n overpass-radio exec deploy/overpass-radio-overpass-blue -- sh -c \
  'cat /srv/overpass-radio/db/blue/replicate_id; \
   python3 -c "import json;d=json.load(open(\"/srv/overpass-radio/state/catalog.json\"));\
   print(len(d[\"roots\"]), len(d[\"dependencies\"]))"'
```

Then start the filter with the gate closed, confirm it loads the catalog and
reports the cursor, and only then open the gate.

## Out of scope

- Fetching historical diffs for a long outage. If the gap between the database
  timestamp and the replica baseline is large, that is handled by the repair
  path in #7, not here.
- Downloading a planet payload. Bootstrap consumes whatever single payload is
  already on the PVC, or fails with a message naming #7 mode B.
- Rebuilding the catalog from the database itself. The PBF is the source.

## Open decisions

- Whether bootstrap is a Job manifest in `fleet/` or a documented `kubectl run`.
  Recommendation: a Job manifest with `ttlSecondsAfterFinished`, kept out of the
  kustomization (apply it explicitly, once). It should never run as part of a
  normal apply.
- What to do with the 75-day-old `overpass-radio-replication-minute-recovery`
  Job and its `Completed` pod. Recommendation: delete both after the new path
  is live; they are leftovers from the previous attempt and are not evidence of
  anything current.
