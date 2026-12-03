# 0005 — Run the applier as a sidecar next to the dispatcher

- Status: proposed
- Depends on: 0003 (config keys, replica path)
- Blocks: 0006 live validation, 0007
- Risk: medium — touches the API pods, but not the serving process
- Size: medium, one shell supervisor rewrite plus manifest changes

## Why

`docker/replicator/apply-minute.sh` is a thin supervisor around the official
`/opt/overpass/bin/apply_osc_to_db.sh`, and the entrypoint already exposes it as
`WORKER_MODE=minute-applier`. It has never been deployed. It has to run against
the live database, which creates two constraints that are not obvious.

### Constraint 1: the slot is selected by an environment variable, not a flag

`apply_osc_to_db.sh` computes `DB_DIR=$($EXEC_DIR/dispatcher --show-dir)` with
**no arguments**, and reads the sequence bounds from
`$DB_DIR/replicate_id` and `$REPLICATE_DIR/replicate_id`. In this image
`dispatcher --show-dir` ignores `--db-dir` and resolves the socket directory from
`OVERPASS_DB_DIR`. Verified on the running pods:

```
$ /opt/overpass/bin/dispatcher --db-dir=/srv/overpass-radio/db/blue --show-dir
File_Error No such file or directory 2 /srv/overpass-radio/db/live//osm3s_osm_base
$ OVERPASS_DB_DIR=/srv/overpass-radio/db/blue /opt/overpass/bin/dispatcher --show-dir
/srv/overpass-radio/db/blue/
```

The image bakes `OVERPASS_DB_DIR=/srv/overpass-radio/db/live` in the Dockerfile,
so without an override the helper looks for a database that does not exist and
the applier dies at startup.

### Constraint 2: the socket is on the shared PVC, so a sidecar works

The dispatcher creates `<db_dir>/osm3s_osm_base` on the `databases` PVC
(`srw-rw-rw-`, verified in `db/blue`). Because it is a filesystem socket on a
shared volume, any container that mounts that volume at the same path can reach
it. Verified across pods, which is stronger than a sidecar needs to be:

```
$ kubectl -n overpass-radio exec deploy/overpass-radio-overpass-green -- \
    sh -c 'OVERPASS_DB_DIR=/srv/overpass-radio/db/blue dispatcher --show-dir'
/srv/overpass-radio/db/blue/
```

So the applier does **not** need to run inside the serving container. Running it
as a sidecar in the replicator image is preferred: no change to the Overpass
image, the serving process is untouched, the applier can be Python (status file,
structured logging), and a crash cannot affect Apache or the dispatcher.

## What to build

### Sidecar, not in-container

Add a second container to both API Deployments in
`fleet/overpass-radio/workloads.yaml`:

```
- name: minute-applier
  image: ghcr.io/ea7klk/overpass-radio-replicator:<next tag>
  command: [/usr/local/bin/radio-overpass-entrypoint]
  env:
  - name: WORKER_MODE
    value: minute-applier
  - name: CONFIG_PATH
    value: /etc/overpass-radio.json
  - name: OVERPASS_DB_DIR
    value: /srv/overpass-radio/db/blue      # green in the other Deployment
  - name: FILTERED_REPLICA_DIR
    value: /srv/overpass-radio/filtered/replica
  - name: OVERPASS_APPLIER_ENABLED
    value: "0"                                # flip to 1 after the rehearsal
  volumeMounts:                               # databases, filtered, config
```

The `replicator` image already provides everything the helper needs
(`/opt/overpass/bin` is copied into it, see the `COPY --from=overpass-prebuilt`
line in the `replicator` stage) and already has Python.

Keep the existing `overpass` container byte-identical. Do not add the replica
PVC to it; only the sidecar needs it.

### Gate and guard loop

Rewrite `docker/replicator/apply-minute.sh` into a supervisor loop with these
states. It must remain valid under `bash -n` and keep `set -eu`.

1. If `OVERPASS_APPLIER_ENABLED` is not `1`: log once and `exec sleep infinity`.
   An exiting sidecar would restart forever and show as `CrashLoopBackOff`,
   which pollutes the pod status. Sleeping keeps the pod stable and the gate
   visible.
2. Wait for `$OVERPASS_DB_DIR/osm3s_osm_base` to exist. On a cold start the
   dispatcher may not have created it yet; a hard dependency here would race.
3. Wait while `$(cat "$OVERPASS_BUILDING_SLOT_FILE")` equals `$OVERPASS_SLOT`.
   During a repair import the slot directory is deleted and recreated; running
   against it would either fail or write a cursor into a database that is about
   to be replaced. Poll every 5 s.
4. Require `$OVERPASS_DB_DIR/replicate_id` and
   `$FILTERED_REPLICA_DIR/replicate_id`. If either is missing, log the path and
   sleep 30 s, then retry. Do not exit.
5. Run `apply_osc_to_db.sh "$FILTERED_REPLICA_DIR" auto --meta=no`, tailing
   `$OVERPASS_DB_DIR/apply_osc_to_db.log`. Fix the existing bug: the script sets
   `log_file="$db_dir/apply_osc_to_db.log"` with
   `db_dir="${OVERPASS_DB_DIR:-/srv/overpass-radio/db}"`, which for a slot is
   `.../db`, not `.../db/blue`. The helper writes to the slot directory, so the
   tail currently follows a file nobody writes and the applier's progress never
   reaches `kubectl logs`.
6. On helper exit, log the status, sleep with bounded backoff (5 s, 10 s, 20 s,
   capped at 60 s), reset the backoff after 10 minutes of successful running,
   and go back to step 2. `apply_osc_to_db.sh` handles SIGTERM itself (removes
   its temp directory, exits 15); propagate that as a clean stop.
7. Write `state/applier-$OVERPASS_SLOT.status` on every transition:
   `{"running": true|false, "pid": ..., "reason": "...", "updated_at": "..."}`.
   Issue 0008 reads it.

`apply-minute.sh` cannot know `$OVERPASS_SLOT` today; the sidecar sets it from
the Deployment, and the entrypoint mode passes it through. Keep the variable
optional for local runs and fall back to the directory basename.

### Why not in-container

Evaluated and rejected: it requires copying the shell supervisor and the
official helper's runtime dependencies into the Overpass image, and a helper
crash would share the serving container's lifecycle. The socket is reachable
without that. Keep the in-container variant documented in a comment as the
fallback if a future image moves the socket somewhere that is not on the PVC.

### Rehearsal before enabling

Do this on `db/staging`, which is currently empty, and not on the live slot:

1. Import the current filtered PBF into `db/staging` with
   `/opt/overpass/bin/update_database --db-dir=/srv/overpass-radio/db/staging
   --meta=no --version=<timestamp from the PBF header>`. `update_database`
   accepts `--version` (confirmed from its usage output). The live `db/blue` has
   an empty `osm_base_version` because it was imported without one; this
   rehearsal determines whether a versionless database accepts updates, and the
   answer changes 0006.
2. Start a dispatcher on staging (`--osm-base --db-dir=.../staging`) in a
   scratch pod that mounts the databases PVC.
3. Seed `db/staging/replicate_id` with the PBF sequence.
4. Publish two known sequences into a scratch replica directory.
5. Run the sidecar image with `OVERPASS_DB_DIR=/srv/overpass-radio/db/staging`
   and `FILTERED_REPLICA_DIR=<scratch replica>`.
6. Confirm `db/staging/replicate_id` advanced, `apply_osc_to_db.log` shows
   "update complete", and a query against the staging dispatcher reflects the
   change.

Record the outcome in this issue's Status line before flipping the gate on the
live pods. If step 1 shows that a versionless database cannot be updated, stop
and escalate: the live slot must be rebuilt with `--version=` once (0006's
alternate branch) before incremental updates can start.

## Acceptance criteria

- The `overpass` container in both Deployments is unchanged; `kubectl diff`
  shows only the added sidecar, volumes, and mounts.
- With `OVERPASS_APPLIER_ENABLED=0`, the sidecar is Running (not restarting) and
  logs one disabled line.
- With the gate at `1`, each sidecar advances its own slot's `replicate_id` and
  neither writes the other slot's cursor.
- Setting `building-slot` to a slot stops that slot's helper within 10 s and
  leaves the other slot running.
- Killing the sidecar's helper process produces a backoff restart and eventually
  a healthy state, with each restart visible in the pod logs.
- `SIGTERM` to the pod leaves no `update_from_dir`, `apply_osc_to_db.sh`, or
  `/tmp/osm-3s_update_*` behind.
- The staging rehearsal succeeds and its outcome — including whether a
  versionless database accepts updates — is recorded here.

## Verification

```
bash -n docker/replicator/apply-minute.sh docker/replicator/entrypoint.sh
python3 -m unittest discover -s tests -v
kubectl apply --dry-run=server -k fleet/overpass-radio

kubectl -n overpass-radio get pod -l app.kubernetes.io/name=overpass-radio-api \
  -o jsonpath='{range .items[*]}{.metadata.name}{" "}{range .status.containerStatuses[*]}{.name}={.ready} {.restartCount}{" "}{end}{"\n"}{end}'
kubectl -n overpass-radio exec deploy/overpass-radio-overpass-blue -c minute-applier -- \
  sh -c 'cat /srv/overpass-radio/state/applier-blue.status; \
         tail -20 /srv/overpass-radio/db/blue/apply_osc_to_db.log'
```

Live enablement is explicit: flip `OVERPASS_APPLIER_ENABLED` to `1` on the
active slot, observe for one hour, then on the standby.

## Out of scope

- Publishing filtered diffs (0004).
- Bootstrapping cursors (0006).
- Modifying `apply_osc_to_db.sh`. It ships with the Overpass image; treat it as
  read-only.

## Open decisions

- Sidecar vs in-container. Recommendation: sidecar, for the reasons above; the
  cross-pod socket test makes it viable without touching the serving container.
- Enable both slots at once, or the active slot first? Recommendation: active
  first. A stale standby is not a serving risk; the active slot is.
- Shared process namespace. Not needed and not recommended: it would let the
  sidecar see the dispatcher process, but adds no capability beyond the socket,
  and complicates signal handling.
