# 0008 — Status command, runbook, and README rewrite

- Status: proposed
- Depends on: 0003 (status file), 0005 (applier status), 0007 (repair protocol)
- Blocks: nothing
- Risk: low
- Size: medium, docs plus one small CLI

## Why

The current README describes a four-hourly full rebuild. After this work it
describes the wrong system, and the operational knowledge — what to check when
replication stops, what each cursor means, how to run a repair — lives only in
the issue files and in whoever did the work.

There is also no way to answer "is replication healthy?" without reading four
logs and two files by hand.

## What to build

### `radio-overpass-status`

A small Python module in the replicator image, `radio_overpass/status.py`,
invoked as `python -m radio_overpass.status --config /etc/overpass-radio.json`.
It reads state only; it never writes.

Output, one line per fact, human-readable and `--json` for scripts:

```
upstream       7398953  2026-12-03T07:59:27Z
published      7398953
slot blue      7398953  lag 0
slot green     7398901  lag 52
staged ahead   0
pending deps   0
catalog        12483 roots  48211 dependencies  generation 7398953
replica        7398200..7398953  754 files  34.1 MiB
applier blue   running (pid 412)
applier green  running (pid 398)
repair         none (last 2026-11-30T19:04:00Z, complete)
```

Exit codes for a future CronJob or probe:

- `0` healthy: published within `--max-lag-minutes` (default 30) of upstream,
  both appliers running, no cursor ahead of published;
- `1` degraded: lag above the threshold, or one slot stalled, or pending
  dependencies older than the threshold;
- `2` broken: no published cursor, missing catalog, or a cursor ahead of
  published (the corruption case).

Inputs to read, all already produced by earlier issues:

- `state/replica-status.json` (0003);
- `state/catalog-generation.json` (0007);
- `state/applier-<slot>.status` (0005);
- `state/bootstrap.json` (0006);
- `replica/replicate_id` and the upstream `state.txt`;
- `db/<slot>/replicate_id`.

Do not add a Prometheus dependency to this repo. If the cluster wants metrics,
the exit code and `--json` are enough to wrap in an exporter later.

### Runbook

`docs/runbook.md`, with one section per failure mode. Each section states the
symptom, the command that confirms it, the safe action, and the unsafe action to
avoid.

Required sections:

- **Filter not publishing.** Check `minute-filter` logs for
  `database has no initialized replicate_id`, a full replica directory
  (prune not running), or an upstream fetch failure. Safe action: restart the
  Deployment. Unsafe: deleting `replica/replicate_id`, which strands every
  applier.
- **Applier not advancing.** Check `db/<slot>/apply_osc_to_db.log` and
  `state/applier-<slot>.status`. Common causes: `OVERPASS_DB_DIR` not set to the
  slot (the helper resolves `db/live` and exits), a missing `.state.txt` beside
  a published `.osc.gz`, or a malformed delete without a version. Safe action:
  restart the pod. Unsafe: editing `replicate_id` by hand in either direction.
- **Cursor ahead of published.** Indicates a partial publish. Safe action:
  identify the highest sequence that exists in the replica directory with both
  `.osc.gz` and `.state.txt`, and reset `replica/replicate_id` to it while the
  appliers are stopped. Never advance a DB cursor to match a published cursor.
- **Disk pressure.** The steady state is now small: databases ~30 GB, replica
  under 1 GB, filtered PBF 57 MB. If `df` on `/dev/md2` is above 80%, something
  is not pruning; check `state/replica-status.json` and the filter logs. The
  Planet PVC (160 GB) is the largest consumer and is only needed by the weekly
  repair.
- **Repair run failed.** Read which step it reached (0007 lists the four
  failure points). Safe action: re-run. Unsafe: manually flipping `active-slot`.
- **Cutover stuck.** `ready-slot` set but the API pod not activating. Check the
  readiness probe and `state/building-slot`; the standby applier must be
  stopped while it is building.
- **Public Overpass unavailable.** The dependency queue grows; the filter keeps
  publishing. Safe: wait. Unsafe: disabling the dependency worker and letting
  the queue grow silently past a week.
- **Rollback.** Scale minute-filter and dependencies to 0, set
  `OVERPASS_APPLIER_ENABLED=0` on both API Deployments, restart them, and
  restore the four-hourly CronJob schedule from git. State files are left in
  place; a later re-enable resumes from the cursors.

### README rewrite

Replace the "Scheduled pipeline" and "Blue/green cutover" sections with the new
architecture. Keep the persistent volume section, updated with the replica
directory. Required content:

- one paragraph on the invariants: closure and contiguity;
- the data flow (the index file has a version of it);
- the CronJob as the weekly repair, with its four responsibilities;
- the manual steps that are now needed (bootstrap, first enable, rehearsal);
- a "How to check" section pointing at `radio-overpass-status`;
- the rollback paragraph from the runbook.

Update `docs/architecture.puml` and `docs/storage.puml` to match. They are
rendered by the public PlantUML server per `docs/plantuml.md`; keep them valid.

## Acceptance criteria

- `radio-overpass-status` produces the human and `--json` forms, and its exit
  codes match the three documented states.
- It reads only the files listed above; a missing file is reported as a
  specific line, not a traceback.
- `docs/runbook.md` covers every section listed, each with a command and a
  safe/unsafe action.
- README no longer claims a four-hourly rebuild, and every command in it has
  been run at least once.
- The PlantUML files still render (validate with the public server or a local
  `plantuml` if available).

## Verification

```
python3 -m unittest discover -s tests -v
python3 -m radio_overpass.status --config docker/replicator/config.json   # offline: reports missing state, exit 2
bash -n docker/replicator/*.sh docker/overpass/*.sh
```

Add `tests/test_status.py` covering the healthy, degraded, and broken cases
using temporary state files. No cluster access in tests.

## Out of scope

- Alerting integration. If the cluster's monitoring needs it, wrap the exit code
  in a CronJob or a textfile exporter outside this repo.
- Rewriting `docs/plantuml.md`.
- Historical metrics or dashboards.

## Open decisions

- Where the status command runs. Recommendation: `kubectl exec` into the
  replicator pod, plus an optional CronJob running it with `--json` and a
  failure threshold.
- Whether the runbook is one file or one per failure mode. Recommendation: one
  file; it is read under pressure and a single page beats navigation.
