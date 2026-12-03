# 0017 — Status command and runbook

- Status: proposed
- Blocked by: #10, #12, #13
- Blocks: #18
- Risk: low
- Size: medium, one CLI plus documentation

## Why

The new system has fewer moving parts than the old one, but its failure modes
are different and none of them are visible from `kubectl get pods`. An operator
needs one command that answers "is this healthy, and if not, where".

The old design's status signals were spread across four cursors, two log files
and an Overpass socket. The new ones are all in one database plus three files.

## `radio-overpass-status`

Python module in the image, `python -m radio_overpass.status`, read-only.

### Inputs

- PostGIS: `replication_state`, counts, constraint violations, `pending_resolution`
- `state/catalog`-equivalent is gone — the catalog is `way_node`/`relation_member`
- `state/recovery.json` (#15)
- `state/replica-status.json`-equivalent is gone; the shim's readiness instead

### Output

```
upstream            7399004  2026-12-03T13:47:56Z
db sequence         7399004   lag 0m
pbf sequence        7398953   lag 51m   (batch 6h, last ok 12:00Z)
recent_object       7d window, 1,284,331 rows, oldest 2026-11-26
retained            nodes 4,153  ways 3,635  relations 6,126
incomplete ways     0            <- geom IS NULL among retained
dangling refs       0            <- way_node/relation_member with no target
pending resolution  0            oldest 0m
bootstrap           complete  sequence 7398953  2026-12-02T18:58:40Z
recovery            none (last 2026-12-01T09:00Z, complete)
shim                healthy  2/2 ready
```

Exit codes:

- `0` healthy: db lag within `--max-lag-minutes` (default 30), zero incomplete
  ways, zero dangling refs, pbf lag within the batch interval plus margin;
- `1` degraded: db lag high, pbf lag exceeding 2× the interval, or
  `pending_resolution` older than the threshold;
- `2` broken: no `replication_state`, any incomplete retained way, any dangling
  reference, or a shim with no ready replicas.

The two "broken" conditions are the ones that matter. An incomplete way is a
data defect that will be served wrong or not at all; a dangling reference means
the reference graph and the object tables disagree. Both must be loud.

### `--json`

Same data, machine-readable, for a probe or a textfile exporter. No Prometheus
dependency in this repo.

## Runbook

`docs/runbook.md`, one section per failure, each with symptom, confirming
command, safe action, and the unsafe action to avoid.

Required sections:

- **Ingest stopped.** Check `INGEST_ENABLED`, advisory lock contention, and
  feed reachability. Safe: restart. Unsafe: deleting or editing the
  `replication_state` row — it is the only cursor.
- **Ingest lagging.** The feed is behind or a batch is slow. Safe: wait.
  Unsafe: skipping a sequence; the diff is never re-served.
- **PBF batch failing.** Check disk free before anything else — a batch needs
  ~190 GiB peak. Safe: free space, retry. Unsafe: deleting the spool, which
  loses diffs the database has already consumed.
- **Incomplete ways > 0.** A reference could not be resolved. Safe: inspect
  `pending_resolution.last_error`, re-run resolution. Unsafe: setting
  `geom` by hand, or relaxing the `CHECK` constraint.
- **Dangling references.** `way_node`/`relation_member` point at rows that do
  not exist. Safe: re-run resolution. Unsafe: deleting the reference rows to
  make the check pass.
- **Shim returning empty for a populated bbox.** Check `geom IS NULL` counts
  first, then the SQL. Safe: rollback to Overpass (#18's procedure). Unsafe:
  serving `NULL`-geometry rows to raise the count.
- **Recovery interrupted.** Read `state/recovery.json`. Safe: re-run the same
  mode, it is resumable. Unsafe: starting a rebuild before the payload has been
  caught forward.
- **Rollback to Overpass.** Keep the Overpass deployment intact and its DB
  untouched until #18 has run for a week. Rollback is an ingress edit, nothing
  more. Record the exact steps.

## README rewrite

Replace the reproduction-heavy README with:

- the diagram from the index;
- the invariants: closure with a completeness guard, one payload, resolution
  order;
- why the PBF lags and why that is safe;
- the manual operations: bootstrap, recovery, repair — all explicitly not
  scheduled;
- "how to check" pointing at `radio-overpass-status`;
- the rollback paragraph.

Delete the sections describing pyosmium rebuilds, blue/green cutover and
`apply_osc_to_db.sh`; they will be false once #18 lands.

## Acceptance criteria

- Status output matches the format above for a healthy database.
- Each of the three exit codes is reachable and tested with fixtures.
- Every runbook section has a command and a safe/unsafe action.
- The README describes only the new system and does not mention a CronJob.
- The runbook never instructs anyone to fall back to public Overpass.

## Verification

```
python3 -m unittest tests.test_status -v
python3 -m unittest discover -s tests -v
python3 -m radio_overpass.status --config docker/replicator/config.json   # offline: exit 2
```

## Out of scope

- Alerting integration.
- Dashboards.
- Historical metrics.

## Open decisions

- Whether the pbf lag warning threshold should be 2× the batch interval or
  interval + margin. Recommendation: 2×, because one failed batch is routine and
  two in a row is not.
- Whether to keep `/api/status` on the shim separate from this CLI.
  Recommendation: keep both; the CLI is for humans and probes, `/api/status` is
  for the Overpass-compatible tooling that may probe it.
