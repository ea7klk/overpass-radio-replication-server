# Work issues — incremental filtered replication

Status of everything in this directory: **proposed, not implemented.**
Written 2026-12-03 against `main` @ `a2acb5c`.

Each numbered file is a self-contained work brief: context, required behaviour,
exact files and functions, acceptance criteria, and the commands that prove it.
An implementer with no prior conversation should be able to execute one issue
without re-deriving the design. Update the `Status:` line of the issue you work
on, and put the verification evidence there — not in a chat log.

## Problem being solved

The pipeline currently rebuilds the filtered database from the full Planet PBF
on every CronJob run. Each run pays:

- a full 93.4 GiB PBF rewrite by `pyosmium-up-to-date` through a temp file
  (`mktemp` in `osmium/tools/pyosmium_up_to_date.py`, line 117, then
  `os.replace` at line 148) — peak disk usage is planet + temp ≈ 187 GiB;
- a full `osmium tags-filter` pass over the same 93.4 GiB;
- a full Overpass import into the inactive slot.

Measured on the 2026-12-03 08:00Z run:

- 767 minute diffs downloaded, 35.9 MiB total, in 69 s (`08:00:57`–`08:02:06`);
- merge of those diffs into the PBF took `08:02:06`–`~08:38` (36 min);
- temp file reached 73.1 GiB at `08:29Z` with 83 GiB free on `/dev/md2`.

The disk cost is proportional to the size of the planet, not to the size of the
change. The 767 diffs that actually mattered were 35.9 MiB. At the observed
rate that is ~67 MiB/day, so a month of raw diffs is ~2 GB against a 93.4 GiB
rewrite per run.

The repository already contains the incremental machinery
(`minute_worker.py`, `osc_filter.py`, `dependency_worker.py`,
`replicator.apply_with_official_helper`, `docker/replicator/apply-minute.sh`,
`docker/replicator/entrypoint.sh` worker modes). It was never deployed:
`git log -S WORKER_MODE -- fleet` is empty, and `fleet/` contains only the
CronJob plus the two API Deployments. It went dormant on 2026-09-18 in
`e584bc7` ("Replace replication worker with scheduled Planet rebuilds").

The issues below revive it, close two correctness gaps that the full-planet
path used to hide, and demote the CronJob to a repair/refresh path.

## Target architecture

```
planet.osm.org minute/  (only external dependency, ~67 MiB/day)
        │
        ▼
minute-filter Deployment            filtered PVC + state PVC
  minute_worker.py      ──────────►  replica/<AAA>/<BBB>/<CCC>.osc.gz + .state.txt
  osc_filter.py                     replica/replicate_id   (published cursor)
  state/catalog.json                (roots + dependencies + refs)
        │                                  │
        │                                  ▼
        │                          applier sidecar in each API pod
        │                          (apply_osc_to_db.sh → update_from_dir)
        │                                  │
        │                                  ▼
        │                          db/<slot>/replicate_id  (per-slot cursor)
        ▼
dependency-worker Deployment  ──► public Overpass query for new roots,
   (closure for references not present in any diff)  applied via update_from_dir

CronJob overpass-radio-replication  ──► weekly repair: refresh Planet torrent,
   rebuild a slot from a filtered PBF, rebuild catalog, seed cursors, cut over.
```

Two invariants the design must preserve:

1. **Closure.** The database must contain every node/way/relation referenced by
   a retained root, transitively, plus everything needed to resolve it.
   `osmium tags-filter` guaranteed this implicitly; the incremental path has to
   do it explicitly (issues 0001, 0002, 0004).
2. **Contiguity.** The replica directory must hold every file between the
   lowest slot cursor and the published cursor. Pruning must respect the
   minimum cursor, not the maximum (issue 0003).

## Current state, verified 2026-12-03

Checked with `kubectl` against namespace `overpass-radio` on `spainip-k3s`:

- CronJob `overpass-radio-replication`, schedule `0 */4 * * *`, last runs:
  `29937300` Complete (60 m), `29937540` Failed, `29937780` Failed,
  `29938020` Running (started 08:00:48Z).
- Node had `DiskPressure=True` until `08:11:50Z`; now `False`.
  Jobs `29937540` and `29937780` failed with `BackoffLimitExceeded` and their
  pods are gone, so the exact container error is unrecoverable from the API.
- Active slot is `blue`; `db/blue` is 29 GB, has `osm3s_osm_base` socket and
  `osm_base_version` containing only `\n` (no data version).
- `db/blue/replicate_id` **does not exist**. `db/blue/augmented_diffs/` does
  not exist (created by `apply_osc_to_db.sh` on first run).
- The API answers `[out:json];node(1);out;` with `"timestamp_osm_base": ""`,
  consistent with the missing data version.
- No `catalog.json` anywhere under `/srv/overpass-radio`.
- The filtered PVC contains only `pota_filtered.osm.pbf` (57 MB).
  The replica directory does not exist.
- PVC sizes: planet 220Gi (in use ~160 G), filtered 25Gi, databases 100Gi,
  state 5Gi. All on `/dev/md2`, 436 G total.
- `/opt/overpass/bin/` contains `apply_osc_to_db.sh`, `update_from_dir`,
  `update_database`, `migrate_database`.
- `dispatcher --show-dir` **ignores `--db-dir`** in this image and resolves from
  `OVERPASS_DB_DIR`. Verified: the pod env has
  `OVERPASS_DB_DIR=/srv/overpass-radio/db/live` (baked in the Dockerfile), and
  `OVERPASS_DB_DIR=/srv/overpass-radio/db/blue dispatcher --show-dir` prints
  `/srv/overpass-radio/db/blue/`. This is load-bearing for issue 0005.
- Local test baseline: `python3 -m unittest discover -s tests` → 47 tests, OK,
  with `lxml` installed and `osmium` **not** installed.

## Issue graph

These are mirrored as native GitHub dependencies (`addBlockedBy`), so the
"blocked by" list on each issue and the table below are the same graph. If they
ever disagree, this table is wrong and the issues are right.

| Issue | Blocked by | Blocks |
| --- | --- | --- |
| #1 reference closure | — | #4 |
| #2 orphan collection | — | #4 |
| #3 replica contract | — | #4, #5, #6, #8 |
| #4 filter + dependency workers | #1, #2, #3, #6 | #7 |
| #5 applier sidecar | #3 | #6, #7, #8 |
| #6 bootstrap | #3, #5 | #4, #7 |
| #7 CronJob repair | #4, #5, #6 | #8 |
| #8 status + runbook | #3, #5, #7 | — |

Topological order, which is also the merge order:

```
wave 1   #1  #2  #3          independent, parallel
wave 2   #5                 needs #3
wave 3   #6                 needs #3, #5
wave 4   #4                 needs #1, #2, #3, #6
wave 5   #7                 needs #4, #5, #6
wave 6   #8                 needs #3, #5, #7
```

Two edges are easy to get wrong:

- **`#6` blocks `#4`**, but only the live enablement. `#4` can be built and
  deployed with `MINUTE_FILTER_ENABLED=0` before the baseline exists; it cannot
  be *closed*, because its acceptance criteria require a bootstrapped catalog
  and cursor.
- **`#1` and `#2` are not ordered against each other**, but they share the
  catalog state shape (`pending` from `#1`, refcounts from `#2`). Land them in
  either order, in one branch, or coordinate the schema in one comment thread on
  `#1` before starting `#2`.

`#5` is the riskiest manifest change because it adds a container to the serving
pods, but it leaves the `overpass` container untouched. It must be rehearsed
against `db/staging` before the gate is opened on the active slot.

## Rollout

1. Merge 0001–0003. No behaviour change in the cluster; tests only.
2. Rehearse 0005 on `db/staging` with `OVERPASS_APPLIER_ENABLED=0` in the live
   pods. Prove `update_from_dir` can advance a DB built from the current
   filtered PBF and that `replicate_id` advances.
3. Run 0006 bootstrap: build `catalog.json`, seed `replicate_id` for both slots,
   create the replica directory.
4. Deploy 0004 with the filter **paused** (`MINUTE_FILTER_ENABLED=0` or replicas
   0). Verify config loads and the dependency worker idles cleanly.
5. Enable the filter. Watch `state/replica-status.json` until `published`
   reaches upstream and stops moving.
6. Enable the applier on the active slot. Verify queries reflect a known change
   and `db/<slot>/replicate_id` advances.
7. Enable the applier on the standby slot.
8. Reschedule the CronJob to weekly (0007).

Rollback at any stage: scale the filter and dependency Deployments to 0, set
`OVERPASS_APPLIER_ENABLED=0`, restart the API pods. The existing CronJob path is
untouched until 0007 and remains the fallback.

## Decisions the owner must make

These are called out again in the individual issues. Defaults are the
recommendation; change them before implementation if you disagree.

1. **Dependency source.** Default: public Overpass query per new root (existing
   `dependency_worker`). Alternative: keep a read-only local Planet PBF as a
   lookup base. The public query is simpler and already implemented; the local
   PBF removes a third-party dependency and rate limits.
2. **CronJob schedule after 0007.** Default: weekly, `0 3 * * 1` (Monday 03:00
   UTC). It is the repair path, not the delivery path.
3. **Standby maintenance.** Default: apply minutes to both slots continuously.
   Alternative: leave the standby stale and rebuild it on demand at cutover
   (loses the "replacement is always ready" property).
4. **Replica retention.** Default: prune below `min(cursors) - 60` files and
   keep a 7-day floor for repair backfill. 7 days ≈ 460 MiB.
5. **Planet PVC after the switch.** Default: keep it, 220Gi, used only by the
   weekly repair. Alternative: drop to ~120 GiB and stop refreshing the planet
   snapshot, doing repairs from the filtered PBF alone (loses the ability to
   repair a corrupted catalog from an independent source).

## Constraints for every issue

- Do not modify or delete the active database to test something. Use
  `db/staging` or a scratch directory.
- Do not commit secrets. `secrets/` and `*.apikey` at the workspace root are
  out of scope.
- `fleet/overpass-radio/workloads.yaml` already carries an uncommitted
  `ttlSecondsAfterFinished: 3600` change from the 2026-12-03 DiskPressure
  incident. Preserve it; do not revert or reformat that file wholesale.
- Keep `python -m unittest discover -s tests -v` green. It runs without
  `osmium` installed; do not add imports of `osmium` to modules under test.
