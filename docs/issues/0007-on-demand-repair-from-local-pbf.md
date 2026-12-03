# 0007 — On-demand repair from the local reference PBF

- Status: proposed
- Blocked by: #4, #5, #6, #9
- Blocks: #8
- Risk: medium — a botched repair is the only thing that can still lose data
- Size: large, rewrites `scheduled_rebuild.py` and removes the swap protocol

## Why

The CronJob is currently two things at once: the delivery mechanism and the
periodic re-filter. Both go away.

- Delivery becomes continuous minute diffs (#4, #5).
- The periodic re-filter exists only to reconcile the database with a freshly
  swapped planet PBF. With no scheduled swap there is nothing to reconcile, so
  the re-filter has no job to do.

What remains is **repair**: an explicit, operator-initiated action taken when
something is already wrong. It is not a schedule. It runs when a human decides
it should, and never on its own.

## What was decided, and why

An earlier draft of this issue kept a weekly planet swap. That is now rejected.
The reasoning, kept here so it is not reintroduced:

A fresh planet dump carries only a timestamp, not a sequence number:

```
fresh dump   : osmosis_replication_timestamp=2026-11-23T01:00:04Z
live PVC PBF : osmosis_replication_sequence_number=7398953
             : osmosis_replication_timestamp=2026-12-03T07:59:27Z
```

So swapping a dump in puts the reference **behind** the live database by
however old the dump is — today, ten days. During the catch-up the reference is
older than the data being resolved against it. Object X modified on Nov 25 is
at version 5 in the database and version 3 in the freshly swapped PBF. On Dec 5
something references X, the resolver returns the Nov 23 geometry, and that
version is written into the database. Either `update_from_dir` rejects the
version regression and stalls the cursor for every later diff, or it accepts and
X silently reverts to stale geometry forever — the Nov 25 diff is long past and
will never be replayed.

The periodic re-filter was the only thing repairing that. Removing the re-filter
without removing the swap would have made the corruption permanent.

## What to build

### Remove the schedule

- Delete the `schedule`, `concurrencyPolicy`, `startingDeadlineSeconds`, and job
  history fields from the CronJob. Replace the object with a plain `batch/v1`
  `Job` that has **no** owner and is **not** listed in
  `fleet/overpass-radio/kustomization.yaml`. It must never be created by a
  `kubectl apply -k`.
- Keep the existing uncommitted `ttlSecondsAfterFinished: 3600` on it.
- `scheduled_rebuild.py` keeps its name only if that is less churn than renaming
  it; the module becomes `repair_rebuild.py` if you rename, and the entrypoint
  in `Dockerfile` and `docker/replicator/scheduled-rebuild-entrypoint.sh`
  follow.

### Two repair modes

Mode A is the default and needs no network.

**A. `--rebuild-from-local`** — the reference PBF on the PVC is already current,
only the database or the catalog is wrong:

1. Verify `db_sequence <= pbf_sequence` (issue #9). Refuse otherwise; that
   ordering violation means the PBF must be refreshed first (mode B).
2. `osmium tags-filter` the local planet PBF to the filtered PBF.
3. Import into the standby slot with `update_database --version=<pbf header
   timestamp>`. Importing *with* a version is what makes a slot updatable; the
   current `db/blue` has an empty `osm_base_version` because it was imported
   without one (see #5's rehearsal and #6).
4. Rebuild `state/catalog.json` from the filtered PBF with
   `radio_overpass.initial_import.build_catalog`.
5. Seed `db/<standby>/replicate_id` with the PBF's sequence.
6. Publish `ready-slot`, wait for cutover, and swap the catalog inside the
   Overpass pod in `activate_if_ready`, exactly as before.
7. Reset the filter baseline through the catalog-generation mechanism below.

This is the repair you will actually run. It costs one import (~160 s measured
on 2026-12-03) plus the tag-filter pass, and it restores full closure by
construction because the filtered PBF is closed.

**B. `--refresh-from-upstream`** — the reference PBF itself is unusable: corrupt,
or more than 90 days stale so the diffs you would need are outside retention.

This is destructive and must be gated behind an explicit
`--i-understand-this-deletes-the-reference` flag, because of the single-payload
rule below.

1. Stop the filter and the dependency resolver. Record `db_sequence`.
2. Delete the old payload. (Single-payload rule, below.)
3. Download the newest dump into the payload path.
4. Run `pyosmium-up-to-date` until `pbf_sequence >= db_sequence`. **This step is
   mandatory and may not be skipped.** It is what prevents the backward-swap
   corruption described above.
5. Then run mode A.

Step 4 can be long: a dump that is ten days behind needs ~14,400 minute diffs.
That is normal and is why mode B is not on a schedule.

### Single payload on disk

Exactly one planet PBF payload may exist on the volume at rest. Concretely:

- One file, `planet.osm.pbf`, plus its metadata. `planet-bootstrap.sh` already
  deletes other `*.osm.pbf` after a swap; that behaviour stays and is reinforced
  by #9's startup check.
- No retained previous dump, no `.incoming` leftovers after a completed run, no
  backup copy. `--refresh-from-upstream` deletes before it downloads.
- **Consequence, stated plainly:** between deleting the old payload and
  finishing step 4, the reference does not exist. The API keeps serving from the
  database, but the dependency resolver has nothing to resolve against. It must
  queue and wait rather than fail; #4 owns that behaviour. If the download
  fails, you are left with no reference until a retry succeeds — the database is
  untouched, but repairs and new-reference resolution are blocked.
- The alternative — download beside the old file and swap at the end — would be
  safer for availability and is explicitly **not** wanted. Do not reintroduce it
  without an owner decision.

**This rule is about retained payloads, not about transient files.** A PBF merge
cannot be done in place: `pyosmium-up-to-date` creates `mktemp(suffix='-' +
fname)` next to the input (`osmium/tools/pyosmium_up_to_date.py` line 117) and
`os.replace`s it at line 148. During any merge there are therefore two files, at
~93 GiB each. Budget ~190 GiB peak on the volume; the current `/dev/md2` has
436 GB with 151 GB free, which is sufficient but not generous. If a future
requirement is strictly "never more than one PBF file at any instant", the only
way to meet it is to stop updating the PBF altogether — which contradicts
continuous reference maintenance. Flag it as an owner decision rather than
silently accepting 2× peaks.

### Catalog generation reset

Repair replaces the catalog, and the filter must adopt the new baseline rather
than carrying on with its working membership:

- `activate_if_ready` writes `state/catalog-generation.json`
  (`{"generation": <sequence>, "sequence": S, "timestamp": ...}`) in the same
  critical section as the catalog rename, immediately after the active-slot
  `mv` and before `ready-slot` is removed. A JSON rename is atomic, so the
  catalog and the active database cannot disagree after a crash between them.
- The repair job does **not** swap the catalog; the Overpass pod does.
- `minute_worker.run` checks the generation each loop. On change it stops
  publishing, replaces `working-membership.json`, sets the membership cursors to
  `S`, advances `replica/replicate_id` to at least `S`, and logs one line with
  the old and new baseline.
- A staged-but-unapplied batch below `S` is ignored by the applier, whose cursor
  is now `S`. That is correct; do not "fix" it by replaying.

### Failure handling

- Dies before the import: nothing changed, re-run.
- Dies mid-import: the `building-slot` marker keeps the standby pod from
  touching the half-built directory (#5). Re-run; the slot is recreated.
- Dies after `ready-slot` but before cutover: the standby pod activates on its
  own, as today.
- Dies during a mode-B download: no reference exists. Re-run mode B. The
  database is unaffected.

## Acceptance criteria

- No `CronJob` object remains in `fleet/`; `kubectl apply -k fleet/overpass-radio`
  creates no repair workload.
- `kubectl create job --from=...` is not possible; the repair Job is applied
  from its own manifest, by name, on purpose.
- Mode A on the standby produces: new filtered PBF, imported slot with
  `osm_base_version` set, rebuilt catalog, `db/<slot>/replicate_id` equal to the
  PBF sequence, completed cutover, and exactly one filter log line announcing the
  baseline reset.
- Mode B refuses to run without its acknowledgement flag.
- After any repair, `ls /srv/overpass-radio/planet/*.osm.pbf` lists exactly one
  file, and `planet-download.json` describes that file.
- No path in the code downloads a planet dump on a schedule.
- The README and `docs/architecture.puml` describe repair as operator-initiated
  (#8 does the text; this issue supplies the facts).

## Verification

```
grep -rn "schedule" fleet/overpass-radio/ ; echo "expect no CronJob schedule"
kubectl apply --dry-run=server -f fleet/overpass-radio/repair-job.yaml
kubectl apply --dry-run=server -k fleet/overpass-radio

# rehearsal: mode A against db/staging, appliers stopped
kubectl -n overpass-radio exec deploy/overpass-radio-overpass-green -- sh -c \
  'ls /srv/overpass-radio/planet/*.osm.pbf | wc -l; \
   cat /srv/overpass-radio/state/catalog-generation.json'
```

## Out of scope

- The resolver itself (#4) and the ordering gate (#9).
- Bootstrapping a first catalog (#6).
- Deleting the Planet PVC. It is now required, not optional, because it is the
  only reference.

## Open decisions

- Transient 2× disk during merges. Recommendation: accept it and budget for it;
  the alternative is not updating the PBF. Confirm if that reading is wrong.
- Whether mode B should also be able to fall back to the 7-day replica floor
  instead of a full re-download when the gap is small. Recommendation: yes for
  gaps under the retained window — it avoids deleting the payload at all for a
  short outage.
