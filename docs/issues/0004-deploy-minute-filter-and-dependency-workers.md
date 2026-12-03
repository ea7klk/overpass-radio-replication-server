# 0004 — Deploy the minute filter and dependency worker

- Status: proposed
- Blocked by: #1, #2, #3, #6, #9
  (`#6` blocks only the live enablement step; `#4` can be built and deployed
  with `MINUTE_FILTER_ENABLED=0` beforehand)
- Blocks: #7
- Risk: medium — starts writing state that the applier will act on
- Size: large, fleet manifests plus replacing the dependency resolver

## Why

`fleet/overpass-radio/workloads.yaml` contains only the two API Deployments and
the CronJob. The workers exist in the image and are selectable through
`docker/replicator/entrypoint.sh` (`WORKER_MODE` in
`minute-filter|dependencies|minute-applier|initial-import`) but no workload has
ever set `WORKER_MODE`. Nothing publishes filtered diffs today.

## What to build

Two Deployments in `fleet/overpass-radio/workloads.yaml`, same namespace,
nodeSelector, imagePullSecrets, and `automountServiceAccountToken: false` as the
existing workloads.

### `overpass-radio-minute-filter`

- `replicas: 1`, `strategy: Recreate` (two writers would corrupt the cursor).
- image `ghcr.io/ea7klk/overpass-radio-replicator:<next tag>`.
- `command: [/usr/local/bin/radio-overpass-entrypoint]`,
  `env: WORKER_MODE=minute-filter`, `CONFIG_PATH=/etc/overpass-radio.json`.
- Mounts:
  - `filtered` PVC at `/srv/overpass-radio/filtered` (replica directory);
  - `state` PVC at `/srv/overpass-radio/state`;
  - a `work` directory. Either a subdirectory of `filtered` or a new small PVC.
    Do not put it on the `planet` PVC.
  - config from the existing ConfigMap, `subPath: overpass-radio.json`.
- No `planet` mount. The filter never reads the Planet PBF.
- Resources: requests `cpu: 100m`, `memory: 512Mi`; limits `memory: 2Gi`
  (the filter holds one minute diff plus its replay passes in memory; minutes
  are small, but `--size=10000` is irrelevant here — that is pyosmium).
- Liveness: there is no HTTP endpoint. Use a process check, e.g.
  `pgrep -f "radio_overpass.minute_worker"`, with a generous
  `initialDelaySeconds` (60) and `failureThreshold` (6).
- `env` gate `MINUTE_FILTER_ENABLED` checked at the top of
  `minute_worker.main`: when set to `0`, log one line and exit 0. This lets the
  Deployment exist during rollout without publishing anything. Default `1`.

### `overpass-radio-dependencies`

- Same shape, `WORKER_MODE=dependencies`, `env` gate
  `DEPENDENCY_WORKER_ENABLED` with the same semantics.
- Mounts: `filtered` and `state` as above, **plus the `databases` PVC**, because
  `dependency_worker.apply_osc_without_stopping_dispatcher` writes the closure
  OSC straight into the database with `update_from_dir --db-dir=<slot>`. Without
  that mount the worker can build the shell of a fix but cannot apply it.
- Mounts the **`planet` PVC read-only** at `/srv/overpass-radio/planet`.
  This is the reference it resolves against.
- **No egress at all.** The resolver never makes an outbound request. Give the
  Deployment no network dependency and drop `overpass_query_urls` from the
  config entirely.
- Resources: requests `cpu: 200m`, `memory: 1Gi`; limits `memory: 4Gi`. A
  relation closure walk holds geometry in memory for the duration of one root,
  which is heavier than the HTTP version was.

### Replace external queries with local resolution

`radio_overpass/dependency_worker.py` currently resolves a root by POSTing the
`(._;>>;)(._;<<;)(._;>>;)` closure query to a public Overpass endpoint
(`replicator.query_overpass`). Replace that with a local read of the planet PBF.

Required behaviour:

- For each queued root, obtain the root plus its full reference closure from
  `/srv/overpass-radio/planet/planet.osm.pbf` with `osmium getid -r`. Resolve in
  two directions, as the query did: descendants (what the root references,
  transitively) and ancestors (what references the root), then descendants of
  those again.
- Keep the existing queue/apply split: build the OSC, then apply it through
  `apply_osc_without_stopping_dispatcher` so the dispatcher is never stopped.
- **Staleness is bounded by #9, not by this issue.** Before reading, assert
  `db_sequence <= pbf_sequence`. If it does not hold, do not resolve; log and
  back off. Returning data from a PBF that is behind the database is the
  corruption path #9 exists to prevent.
- If the payload is absent entirely (#7 mode B deletes it before downloading),
  the resolver must queue and sleep, not fail. A missing reference is a
  temporary state during repair.
- Drop `query_overpass`, `overpass_query`, `QUERY_ENDPOINT_NEXT`,
  `QUERY_ENDPOINT_LOCK`, `overpass_query_urls`, `overpass_query_timeout`, and
  `overpass_query_retries`. Leaving them in place invites a later "temporary"
  fallback that re-introduces the third-party dependency.
- Keep `save_compressed_inspection`: the retained OSC artifacts are the only
  audit trail for closure decisions.

### Two-slot corrections

Three further corrections are required once there are two slots:

1. `cursors_caught_up` (around line 88) reads a single
   `config["db_dir"]`. It must consider every slot in `slot_db_dirs` that is not
   currently marked `building-slot`, and require all of them to have reached the
   queued sequence before applying. Otherwise the closure lands in one slot and
   the other serves a dangling reference until the next repair.
2. `refresh_batch` applies with a wall-clock timestamp
   (`datetime.now(timezone.utc).strftime(...)`). Use the timestamp of the queued
   sequence from the replica `.state.txt` instead. `update_from_dir --version=`
   sets the database's reported `timestamp_osm_base`; a wall-clock value makes
   the database claim to be newer than the cursor it is actually at, which
   confuses the status command (0008) and any later forensics.
3. The same batch must be applied to each slot, not just one. Iterate the slots
   under the `writer_lock`, skip any with a `building-slot` marker, and fail the
   batch if any eligible slot fails, so the queue entry is retried rather than
   silently dropped.

### Shared requirements

- Both Deployments must survive a node reboot: all state is on PVCs, no emptyDir
  for anything that must persist.
- Both take the same `writer_lock` before mutating the catalog. Verify the lock
  path resolves to the same file for both; a lock on a per-pod filesystem is a
  no-op and would let the two workers interleave catalog writes.
- Do not put both containers in one pod as a shortcut; they are independently
  restartable and have different failure modes.
- Keep `ttlSecondsAfterFinished: 3600` on the repair Job. It is an existing
  uncommitted change from the 2026-12-03 incident; preserve it even though #7
  converts the CronJob into an explicitly applied Job.

## Acceptance criteria

- `kubectl apply --dry-run=server -k fleet/overpass-radio` accepts the manifests.
- With the gates set to `0`, both pods become Ready and log exactly one
  "disabled" line; no replica files are written.
- With `MINUTE_FILTER_ENABLED=1` and a bootstrapped catalog and cursor (0006),
  the filter publishes files and advances `replica/replicate_id`.
- With `DEPENDENCY_WORKER_ENABLED=1` and an empty queue, the worker logs the
  idle line every `dependency_idle_log_interval_seconds` and does not spin.
- A queued root whose closure is applied lands in **both** slots; stopping one
  slot's applier and rebuilding it does not lose the closure permanently.
- The resolver makes **no outbound network connections**; prove it by running
  it with egress blocked and confirming a queued root still resolves.
- With the planet payload temporarily removed, the resolver logs and retries
  instead of crashing or resolving from anything stale.
- `kubectl rollout restart deploy/overpass-radio-minute-filter` does not corrupt
  the replica directory: after restart, `replica/replicate_id` is unchanged or
  advances by whole sequences, and no partial `.osc.gz` exists (all writes go
  through `gzip_atomic`).
- No `CrashLoopBackOff` during a 10-minute observation window.

## Verification

```
kubectl apply --dry-run=server -k fleet/overpass-radio
kubectl -n overpass-radio get deploy,pods
kubectl -n overpass-radio logs deploy/overpass-radio-minute-filter --tail=50
kubectl -n overpass-radio logs deploy/overpass-radio-dependencies --tail=50
kubectl -n overpass-radio exec deploy/overpass-radio-minute-filter -- \
  sh -c 'cat /srv/overpass-radio/filtered/replica/replicate_id; \
         ls /srv/overpass-radio/filtered/replica | head'
```

```
# local resolution works with no network
kubectl -n overpass-radio exec deploy/overpass-radio-dependencies -- \
  osmium getid -r /srv/overpass-radio/planet/planet.osm.pbf n22073115 -o /dev/stdout | head
kubectl -n overpass-radio logs deploy/overpass-radio-dependencies --tail=50 | \
  grep -i "overpass.api\|https://" ; echo "expect no matches"
```

Deploy with gates at `0` first. Flip them only after 0003, 0005, #9 and 0006 are
in place and the rehearsal in 0005 has passed.

## Out of scope

- The applier (0005).
- Bootstrap of catalog and cursors (0006).
- Removing or converting the CronJob (#7).

## Open decisions

- Whether the `work` directory lives on the filtered PVC or a dedicated small
  PVC. Recommendation: subdirectory of the filtered PVC; pending deltas are
  pruned by the worker and the volume is already shared by the filter and the
  applier hosts.
- Two dependency workers for throughput, or one? Recommendation: one until the
  queue is observed to lag. Measured on the live feed over 1,760 minutes, the
  closure workload is ~77 references/day across ~6 radio-tagged edits/day, so
  one worker is ample.
- Keep any resolver at all? Considered and rejected: a diff cannot carry objects
  it does not mention, so the reference must be read from somewhere. The PBF is
  local, current, and free.
