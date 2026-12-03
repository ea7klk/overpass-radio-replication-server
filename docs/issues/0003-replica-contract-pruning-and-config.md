# 0003 — Replica directory contract, pruning, and configuration

- Status: proposed
- Blocked by: —
- Blocks: #4, #5, #6, #8, #9
- Risk: low — no serving impact, but everything else keys off these names
- Size: medium, config plus one pruning function and tests

## Why

Three separate problems, all of which must be solved before any worker can run:

1. **The config is incomplete.** `minute_worker.py` requires keys that exist in
   neither `docker/replicator/config.json` nor
   `fleet/overpass-radio/configmap.yaml`:
   `work_dir`, `db_dir`, `catalog_file`, `filtered_replica_dir`, `writer_lock`,
   `poll_seconds`, `retry_initial_seconds`, `retry_max_seconds`, and the
   `dependency_*` keys read by `dependency_worker.py`.
   Note that `retry_seconds` exists but the workers use
   `retry_initial_seconds` / `retry_max_seconds`; a missing key currently
   raises `KeyError` at first use rather than failing at startup.
2. **The replica directory has no pruning.** `minute_worker` prunes only
   `work_dir/pending-deltas` (lines 278–281). Nothing ever removes
   `replica/<AAA>/<BBB>/<CCC>.osc.gz`, so the directory grows at the measured
   ~67 MiB/day — about 24 GB/year against a 25 GiB PVC.
3. **Pruning must be cursor-aware once there are two slots.** `db/blue` and
   `db/green` each carry their own `replicate_id`, and
   `apply_osc_to_db.sh` reads files from its own cursor up to
   `replica/replicate_id`. Deleting a file that the standby still needs stalls
   that slot permanently.

## What to build

### Config

Add to `docker/replicator/config.json`, `config.example.json`, and
`fleet/overpass-radio/configmap.yaml` (keep the three files identical in shape):

```
"work_dir": "/srv/overpass-radio/filtered/work",
"catalog_file": "/srv/overpass-radio/state/catalog.json",
"filtered_replica_dir": "/srv/overpass-radio/filtered/replica",
"writer_lock": "/srv/overpass-radio/state/database-writer.lock",
"poll_seconds": 60,
"retry_initial_seconds": 15,
"retry_max_seconds": 900,
"official_replica_dir": "/srv/overpass-radio/filtered/replica",
"dependency_poll_seconds": 30,
"dependency_query_workers": 4,
"dependency_query_batch_size": 20,
"osc_inspection_dir": "/srv/overpass-radio/filtered/osc-inspection",
"reference_pbf": "/srv/overpass-radio/planet/planet.osm.pbf"
```

Remove these keys, which exist only for the discarded external-query resolver:
`overpass_query_url`, `overpass_query_urls`, `overpass_query_timeout`,
`overpass_query_retries`. Their presence is how a "temporary" fallback gets
reintroduced later.

`reference_pbf` points at the single maintained payload. `planet_pbf` in the
existing config already names the same file — keep one name, not two; rename the
survivor if it reduces confusion.

`db_dir` is deliberately absent from that list: it is per-slot and cannot be a
single static value once the applier runs in both pods. Resolve it from an
environment variable at worker startup, not from the JSON: `OVERPASS_DB_DIR` is already set correctly in the API pods
(issue 0005). For the filter and dependency workers, which do not have a slot,
either add a `--db-dir` argument or read `OVERPASS_DB_DIR` with a documented
fallback. Do not hardcode `db/blue`.

`retry_seconds` stays for `scheduled_rebuild.py`. Do not remove it.

### Validation

Add a `validate_worker_config(config, required_keys)` helper in
`radio_overpass/replicator.py` (or a new small module) that raises one error
listing every missing key, and call it at the top of `minute_worker.run`,
`dependency_worker.run`, and the applier startup path. Startup failure must be
legible in `kubectl logs`, not a traceback on the first diff.

### Pruning

Add a function, suggested signature:

```python
def prune_replica_dir(
    replica_dir: Path,
    cursors: list[int],
    *,
    keep_floor_files: int = 1440 * 7,
    margin_files: int = 60,
) -> int:
```

Rules:

- Lower bound is `min(cursors) - margin_files`; if `cursors` is empty, prune
  nothing.
- Never delete at or above the lower bound.
- Additionally keep at least `keep_floor_files` files counting back from the
  highest cursor, so a repair started today can still backfill a week.
- Delete in sequence order, `<AAA>/<BBB>/<CCC>.osc.gz` and the matching
  `.state.txt`, and remove empty directories afterwards.
- Return the count removed and log one summary line per pass.

Call it from `minute_worker.run` after the publish step, and only while holding
`writer_lock`.

### Two-slot semantics

- `minute_worker` currently reads one DB cursor from `db_dir/replicate_id`.
  With two slots the *published* cursor is the replica `replicate_id`, and the
  staged-ahead limit must be computed against the **minimum** of the slot
  cursors, not the slot the filter happens to have configured. Add an explicit
  `slot_db_dirs: {"blue": "...", "green": "..."}` config entry, or discover
  `db/*/replicate_id`. Whatever you choose, document it in the module docstring
  and make the filter refuse to advance `published` past
  `min(cursors) + max_staged_ahead`.
- A slot with no `replicate_id` (never bootstrapped, being rebuilt) must not
  pin the lower bound at zero forever. Treat "directory absent or marked
  `building-slot`" as "not a consumer" and exclude it from the minimum.

### Status file

Write `state/replica-status.json` atomically on every publish and every prune:

```json
{
  "published": 7398953,
  "cursors": {"blue": 7398953, "green": 7398953},
  "lag_minutes": 0,
  "pending_dependencies": 0,
  "updated_at": "2026-12-03T08:42:04Z"
}
```

This is the input for issue 0008. Do not invent a metrics endpoint.

## Acceptance criteria

- All three config files parse and contain every key required by
  `minute_worker.run` and `dependency_worker.run`; a unit test asserts this by
  loading the files and calling the validator.
- A missing required key produces one readable error naming all missing keys.
- `prune_replica_dir` never deletes at or above `min(cursors) - margin`, even
  when the higher cursor is far ahead.
- `prune_replica_dir` keeps the 7-day floor from the highest cursor.
- Pruning is a no-op when no slot cursor exists.
- `replica-status.json` is written atomically and reflects the minimum cursor.
- Suite stays green.

## Verification

```
cd /root/overpass-radio-replication-server
python3 -m unittest tests.test_minute_worker -v
python3 -m unittest discover -s tests -v
bash -n docker/replicator/*.sh docker/overpass/*.sh
```

Add a config test file, e.g. `tests/test_config.py`, that loads
`docker/replicator/config.json`, `config.example.json`, and the JSON embedded in
`fleet/overpass-radio/configmap.yaml` (parse the YAML as text between the `|`
and the end of the block; do not add a PyYAML dependency).

## Out of scope

- Deploying anything (0004).
- Rewriting README (0008).
- Changing the retention of `osc-inspection` artifacts; it is already 24 hours
  and bounded by `prune_osc_inspection_dir`.

## Open decisions

- Whether `db_dir` comes from an argument or `OVERPASS_DB_DIR`. Recommendation:
  `OVERPASS_DB_DIR` with an explicit `--db-dir` override for one-off runs.
- Replica PVC location. Recommendation: `/srv/overpass-radio/filtered/replica`
  on the existing 25 GiB `overpass-radio-filtered` PVC, not a new PVC — the
  filter and both applier sidecars already need a shared mount and one more
  PVC adds no value. The catalog and its generation marker go on the `state`
  PVC, which every component already mounts; the catalog is a few MB and the
  state volume is 5 GiB.
- Single payload rule (#7) and its enforcement (#9) both need to know where the
  payload lives and what counts as one. Put that answer in this config, not in
  two places: `reference_pbf` names the file, and `planet_payload_glob` (default
  `planet.osm.pbf` in the same directory) defines what a competing payload
  looks like. The planet PVC is 220 GiB and is now required, not optional — it
  is the only reference the system has.
