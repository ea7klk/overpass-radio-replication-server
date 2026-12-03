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
path used to hide, remove external queries entirely, and turn the periodic
rebuild into an operator-initiated repair.

## Target architecture

```
planet.osm.org minute/          (unfiltered diffs, ~67 MiB/day, the only feed)
        │
        ├──────────────────────────────► planet PVC
        │                                planet.osm.pbf   <- ONE payload, never
        │                                 │                  downloaded on a
        │                                 │                  schedule
        │                                 ▼
        │                            pyosmium-up-to-date (continuous, no history)
        │                                 │
        ▼                                 │
minute-filter Deployment                  │ reference for closure
  minute_worker.py                        │
  osc_filter.py                           │
        │                                 │
        │  filtered replica               │
        ▼                                 │
  filtered PVC                            │
  replica/<AAA>/<BBB>/<CCC>.osc.gz        │
  replica/replicate_id                    │
        │                                 │
        ├──────────────► dependency resolver (local `osmium getid -r`)
        │                    applies closure OSC via update_from_dir
        ▼
  applier sidecar in each API pod
  (apply_osc_to_db.sh -> update_from_dir)
        │
        ▼
  db/<slot>/replicate_id   (per-slot cursor)

NO CronJob. NO scheduled re-filter. NO external Overpass queries.
Repair is an operator action (#7), not a schedule.
```

The planet PBF is now load-bearing: it is the only reference the system has.
That is why #9 exists — one payload, and the database never ahead of it.

Three invariants the design must preserve:

1. **Closure.** The database must contain every node/way/relation referenced by
   a retained root, transitively. `osmium tags-filter` guaranteed this
   implicitly; the incremental path has to do it explicitly (#1, #2, #4).
2. **Contiguity.** The replica directory must hold every file between the
   lowest slot cursor and the published cursor. Pruning must respect the
   minimum cursor, not the maximum (#3).
3. **Reference ordering.** `db_sequence <= pbf_sequence`, always (#9). A
   reference behind the database answers questions about the past and writes
   stale geometry that nothing will ever correct.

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

Mirrored as native GitHub dependencies (`addBlockedBy`). If this table and the
issues disagree, the issues are right.

| Issue | Blocked by | Blocks |
| --- | --- | --- |
| #1 reference closure | — | #4 |
| #2 orphan collection | — | #4 |
| #3 replica contract | — | #4, #5, #6, #8, #9 |
| #4 filter + local resolver | #1, #2, #3, #6, #9 | #7 |
| #5 applier sidecar | #3 | #6, #7, #8 |
| #6 bootstrap | #3, #5, #9 | #4, #7 |
| #7 on-demand repair | #4, #5, #6, #9 | #8 |
| #8 status + runbook | #3, #5, #7, #9 | — |
| #9 reference integrity gate | #3 | #4, #6, #7, #8 |

Topological order:

```
wave 1   #1  #2  #3              independent, parallel
wave 2   #5  #9                 need #3
wave 3   #6                     needs #3, #5, #9
wave 4   #4                     needs #1, #2, #3, #6, #9
wave 5   #7                     needs #4, #5, #6, #9
wave 6   #8                     needs #3, #5, #7, #9
```

Edges that are easy to misread:

- **#6 blocks #4** only for live enablement. #4 can be built and deployed with
  `MINUTE_FILTER_ENABLED=0` before a baseline exists; it cannot be *closed*,
  because its acceptance criteria need a bootstrapped catalog and cursor.
- **#1 and #2 are unordered against each other** but share the catalog state
  shape (`pending` from #1, refcounts from #2). Land them in either order, in
  one branch, or agree the schema in one thread on #1 before starting #2.
- **#9 blocks #4 and #7** because both read the reference. It does *not* block
  #5, which writes the database the gate reads.

#1 and #2 are prerequisites, not follow-ups. With the periodic re-filter gone,
a closure bug is permanent rather than self-healing.

## Rollout

1. Merge #1–#3. No behaviour change in the cluster; tests only.
2. Rehearse #5 on `db/staging` with `OVERPASS_APPLIER_ENABLED=0` in the live
   pods. Prove `update_from_dir` can advance a DB built from the current
   filtered PBF and that `replicate_id` advances. The versionless-database
   answer decides whether #6 takes its alternate branch.
3. Merge #9 and confirm the integrity check passes against the current single
   payload.
4. Run #6 bootstrap once: build the catalog, seed `replicate_id` for both slots,
   create the replica directory, assert the ordering precondition.
5. Deploy #4 with the filter **paused** (`MINUTE_FILTER_ENABLED=0` or replicas
   0). Verify config loads and the resolver idles cleanly with no egress.
6. Enable the filter. Watch `state/replica-status.json` until `published`
   reaches upstream and stops moving.
7. Enable the applier on the active slot. Verify queries reflect a known change
   and `db/<slot>/replicate_id` advances.
8. Enable the applier on the standby slot.
9. Remove the CronJob and apply #7's repair Job manifest by hand, once, to prove
   it works. Do not schedule it.

Rollback at any stage: scale the filter and resolver Deployments to 0, set
`OVERPASS_APPLIER_ENABLED=0`, restart the API pods. Until step 9 the existing
CronJob is untouched and remains a working fallback. After step 9 the fallback
is #7 mode A.

## Decisions — settled

These are no longer open; the issues implement them.

1. **Dependency source: local planet PBF.** Decided. External Overpass queries
   are removed, not merely made optional (#4). Measured load is ~77 references
   per day across ~6 radio edits, all resolvable locally in milliseconds. The
   cost is losing an independent second opinion on catalog correctness, which is
   why #1 and #2 are prerequisites.
2. **No scheduled repair, no scheduled planet swap.** Decided (#7). A fresh dump
   has no sequence number, so swapping one in puts the reference behind the
   database and writes stale geometry that nothing repairs once the re-filter is
   gone.
3. **One planet payload on disk at rest.** Decided (#7, enforced by #9). Mode B
   deletes before it downloads. During any PBF merge there are transiently two
   files because pyosmium uses `mktemp` + `os.replace`; that is a property of the
   file format, not a retained copy, and it needs ~190 GiB peak.
4. **Planet PVC is required.** It is the only reference. 220 GiB stands.
5. **Standby maintenance: apply minutes to both slots continuously.** A stale
   standby is a slow cutover, not a serving risk, but a standby that must first
   replay a week of diffs is worse than one that is current.

## Decisions still open

1. **Transient 2× disk during merges.** Accept it, or stop updating the PBF
   altogether? Recommendation: accept and budget; the alternative contradicts
   continuous reference maintenance. Flagged in #7.
2. **Replica retention.** Default: prune below `min(cursors) - 60` files and keep
   a 7-day floor for short-gap repair without re-downloading. 7 days ≈ 460 MiB.
3. **Whether mode B falls back to the retained replica window** for gaps shorter
   than retention, instead of a full re-download. Recommendation: yes — it avoids
   deleting the payload for a short outage.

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
