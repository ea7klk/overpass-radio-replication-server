# 0007 — Demote the CronJob to a weekly repair and refresh path

- Status: proposed
- Depends on: 0004, 0005, 0006
- Blocks: nothing
- Risk: medium — the cutover protocol changes when a catalog is involved
- Size: large, touches `scheduled_rebuild.py`, the Overpass entrypoint, and the
  CronJob manifest

## Why

Once diffs are applied continuously, the CronJob stops being the delivery
mechanism. It should still exist, for four jobs the incremental path cannot do:

- refresh the Planet snapshot from the torrent so a repair has an independent
  source that is not derived from the catalog it is repairing;
- rebuild a slot from a filtered PBF when the database or catalog is corrupt;
- rebuild `catalog.json` and reset the filter baseline;
- re-anchor the cursors after a long outage where the replica directory no
  longer covers the gap.

Today the CronJob is the only path and it runs every four hours. After this
change it runs weekly, and its correctness requirements change: it must hand
over the cursor and the catalog, not just a database.

## What to build

### Schedule and guardrails

- `schedule: "0 3 * * 1"` (Monday 03:00 UTC). Keep `concurrencyPolicy: Forbid`.
- Add `activeDeadlineSeconds: 21600` (6 h). The current job can run longer than
  its schedule interval; a stuck job with `Forbid` silently skips every
  subsequent run, which is how the 2026-12-03 backlog grew.
- Keep `backoffLimit: 0` and the existing uncommitted
  `ttlSecondsAfterFinished: 3600`.
- Keep `successfulJobsHistoryLimit: 1` and `failedJobsHistoryLimit: 3`.

### Repair protocol

The order matters. Implement exactly this:

1. Planet bootstrap (existing init container) refreshes the torrent payload if a
   newer one exists.
2. `pyosmium-up-to-date` catches the Planet PBF up to the current minute
   sequence (existing `run_until_current`). Record the resulting sequence `S2`
   and timestamp in `snapshot-metadata.json` (existing
   `update_planet_metadata`).
3. `osmium tags-filter` produces the filtered PBF (existing
   `extract_filtered`). The filtered PBF inherits the OSM header, so
   `osmium fileinfo` on it yields `S2`; use that, do not recompute.
4. Build `state/catalog.next.json` from the filtered PBF with
   `radio_overpass.initial_import.build_catalog`, and write
   `state/repair-next.json` containing `{"sequence": S2, "timestamp": ...,
   "source_pbf": ..., "catalog": "catalog.next.json"}`. Do **not** replace
   `catalog.json` yet.
5. Import the filtered PBF into the standby slot with
   `import_filtered_pbf` (existing). The standby applier is already stopped by
   the `building-slot` guard from 0005.
6. Seed `db/<standby>/replicate_id` with `S2` after the import completes and
   before clearing `building-slot`. Reuse the helper style in
   `docker/replicator/initial-import.sh` (`seed_replicate_id`), which already
   does the atomic write.
7. Publish `ready-slot` and wait for the cutover (existing `wait_for_cutover`).
8. The swap of `state/catalog.next.json` → `state/catalog.json` must happen in
   the Overpass pod, in `activate_if_ready`, immediately after the active-slot
   `mv` and before `ready-slot` is removed. If `catalog.next.json` is absent,
   skip silently — that is the normal path. Remove `repair-next.json` after a
   successful swap so a later boot does not replay a stale repair. A JSON rename is atomic and the pod is
   already the component that owns the cutover, so the catalog and the active
   database cannot disagree after a crash between the two steps. The CronJob
   must not do this swap.

The CronJob's job ends after `wait_for_cutover` returns. Everything after that
is the entrypoint's responsibility.

### Filter baseline reset

When `catalog.json` changes, the filter must adopt the new baseline rather than
continuing from its working membership:

- `activate_if_ready` writes `state/catalog-generation.json`:
  `{"generation": <monotonic counter or S2>, "sequence": S2, "timestamp": ...}`
  in the same critical section as the catalog rename.
- `minute_worker.run` checks the generation at the top of each loop. On change
  it must:
  - stop publishing;
  - replace `working-membership.json` with the new catalog;
  - set `membership_cursor_file` and `working-membership-replicate-id` to `S2`;
  - advance `replica/replicate_id` to at least `S2` (the new database already
    contains everything up to `S2`, so re-filtering is wrong and skipping is
    correct);
  - log one line with the old and new baseline.
- If the generation changes while a batch is staged but not yet applied, the
  applied cursor will be behind `S2`. The applier's `apply_osc_to_db.sh` reads
  from `db/<slot>/replicate_id`, which is now `S2`, so the stale staged files
  below `S2` are simply ignored. That is correct and must not be "fixed" by
  replaying them.

### Collision rules

- The filter must not prune replica files between `min(active cursor,
  standby baseline)` and the published cursor. While a repair is in progress,
  the standby's *target* baseline `S2` counts as its cursor, not "absent"
  (see 0003). Otherwise files between `S1` and `S2` can be deleted while the
  repair still needs to prove contiguity.
- If a repair starts while the previous repair's `catalog.next.json` still
  exists, the new run overwrites it; log that.
- Two repairs must never overlap (`concurrencyPolicy: Forbid` plus the existing
  `scheduled-rebuild.lock` in `scheduled_rebuild.run_locked`). Keep both.

### Failure handling

- If the job dies before step 4, nothing changed; the next run retries.
- If it dies between 4 and 6, `catalog.next.json` exists but the standby has no
  cursor. The next run overwrites both. No cleanup needed.
- If it dies between 6 and 7, the standby is complete and seeded but not
  published. The next run rebuilds it. Add a startup log line that lists
  leftovers (`catalog.next.json`, `ready-slot`, `building-slot`) so the
  operator can see the state.
- If it dies between 7 and 8, the cutover already happened inside the pod, so
  the catalog swap also happened. Nothing to recover.

## Acceptance criteria

- The CronJob manifest validates with `kubectl apply --dry-run=server`.
- A repair rehearsal (run the job manually with `kubectl create job
  --from=cronjob/...`) on the staging slot produces `catalog.next.json`,
  `state/repair-next.json`, a seeded `db/<standby>/replicate_id`, and a
  completed cutover.
- After the rehearsal, `catalog.json` and `catalog-generation.json` match the
  new slot, `db/<active>/replicate_id` equals the PBF sequence, and the filter
  logs exactly one baseline reset.
- `minute_worker` does not publish while a generation change is pending.
- No replica file below the new baseline is required after the reset; the
  filter's prune keeps everything from `min(S1, S2) - margin` upward.
- The README and `docs/architecture.puml` describe the repair path, not the
  four-hourly rebuild (0008 covers the text; this issue supplies the facts).

## Verification

```
kubectl apply --dry-run=server -k fleet/overpass-radio
kubectl -n overpass-radio create job --from=cronjob/overpass-radio-replication \
  repair-rehearsal-$(date +%s)
kubectl -n overpass-radio logs job/repair-rehearsal-... -c scheduled-rebuild -f
kubectl -n overpass-radio exec deploy/overpass-radio-overpass-blue -- sh -c \
  'cat /srv/overpass-radio/state/catalog-generation.json; \
   cat /srv/overpass-radio/db/blue/replicate_id'
```

Rehearse against the standby, never against the active slot, and only when the
applier for that slot is stopped.

## Out of scope

- Backfilling diffs from upstream when the replica directory does not cover a
  gap. If that is needed, the repair cuts over to the fresh snapshot instead,
  which is exactly what this protocol does.
- Changing the Planet bootstrap or torrent handling.
- Deleting the Planet PVC (an owner decision, see the index).

## Open decisions

- Weekly schedule day and hour. Default: Monday 03:00 UTC, after the weekend's
  edit volume has settled and outside the Monday morning peak.
- Whether to keep `startingDeadlineSeconds: 3600`. Recommendation: keep it; with
  `Forbid` and a 6-hour deadline the job cannot overlap itself.
- Whether the repair should also run when the catalog generation is older than
  N days, even if the schedule is missed. Recommendation: no; the CronJob
  schedule is the contract. Add a status check instead (0008).
