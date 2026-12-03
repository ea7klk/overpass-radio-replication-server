# 0004 — Deploy the minute filter and dependency worker

- Status: proposed
- Blocked by: #1, #2, #3, #6
  (`#6` blocks only the live enablement step; `#4` can be built and deployed
  with `MINUTE_FILTER_ENABLED=0` beforehand)
- Blocks: #7
- Risk: medium — starts writing state that the applier will act on
- Size: medium, fleet manifests plus a small entrypoint change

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
- Needs egress to public Overpass over HTTPS.
- Resources: requests `cpu: 50m`, `memory: 256Mi`; limits `memory: 1Gi`.
- Configure `dependency_query_urls` from 0003. A single endpoint is a single
  point of failure; two are listed in the config.

Three corrections are required in `radio_overpass/dependency_worker.py` once
there are two slots:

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
- Keep `ttlSecondsAfterFinished: 3600` on the CronJob. It is an existing
  uncommitted change in this file from the 2026-12-03 incident; preserve it.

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

Deploy with gates at `0` first. Flip them only after 0003, 0005, and 0006 are
in place and the rehearsal in 0005 has passed.

## Out of scope

- The applier (0005).
- Bootstrap of catalog and cursors (0006).
- Any change to the CronJob schedule (0007).

## Open decisions

- Whether the `work` directory lives on the filtered PVC or a dedicated small
  PVC. Recommendation: subdirectory of the filtered PVC; pending deltas are
  pruned by the worker and the volume is already shared by the filter and the
  applier hosts.
- Two dependency workers for throughput, or one? Recommendation: one until the
  queue is observed to lag; the queue is only new roots and pending references.
