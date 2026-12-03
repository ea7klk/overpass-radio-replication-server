# 0012 — Planet PBF maintainer

- Status: proposed
- Blocked by: #10
- Blocks: #15, #17
- Risk: medium — consumes disk bandwidth and must never corrupt the reference
- Size: medium, batching loop plus the single-payload rule

## Why

The PBF is kept for two jobs only: resolving objects nobody has seen before
(#11), and acting as the independent source for recovery (#15). It is no longer
a delivery mechanism and it is no longer rebuilt on a schedule.

It must still be *current* enough to be useful. But it cannot be updated per
minute — a rewrite is ~35 minutes and ~186 GB of I/O at the current payload
size (see the index). So the maintainer batches.

## Design

### Batching, not streaming

- Accumulate the diff paths handed over by the ingest (#10) — the ingest already
  downloaded them, so the maintainer never fetches from the network.
- Every `PBF_BATCH_INTERVAL` (default `6h`), apply the accumulated window to the
  PBF in one `pyosmium-up-to-date` run and record the new sequence in
  `replication_state.pbf_sequence`.
- `pyosmium-up-to-date` handles the PBF's internal replication header, so the
  sequence survives restarts without an external cursor. Verify this: capture
  `osmosis_replication_sequence_number` before and after a batch and confirm it
  advanced to the newest applied diff.

Prefer `pyosmium-up-to-date --end-id=<target>` over letting it run to the
current upstream head. `--end-id` exists (`pyosmium_up_to_date.py` line 215) and
means the maintained file lands exactly on the batch boundary rather than
wherever upstream happens to be, which keeps `pbf_sequence` a value the database
side can reason about.

### Ordering and the lag invariant

The PBF will be behind the database. That is accepted and made safe by
`recent_object` (#11), under one condition:

> `recent_object` retention must exceed `PBF_BATCH_INTERVAL` plus the worst-case
> batch duration.

Enforce it rather than document it: the maintainer refuses to start when
`retention_hours <= batch_interval_hours + 6`. A configuration that violates the
invariant would silently serve stale geometry, and this is the cheapest possible
place to catch it.

Write `pbf_lag = db_sequence - pbf_sequence` into `replication_state` after each
batch and expose it to status (#17). A lag that grows without bound means the
batches are failing.

### Single payload

Exactly one payload at rest: `planet.osm.pbf` on the `overpass-radio-planet`
PVC. No retained previous dump, no `.incoming` leftovers, no backup copy. A new
download deletes first (#15).

**Transient doubling is unavoidable.** `pyosmium-up-to-date` writes
`mktemp(suffix='-'+fname)` beside the input and `os.replace`s it
(`pyosmium_up_to_date.py` lines 117 and 148). During any batch there are two
files of ~93 GiB. Budget ~190 GiB. On `/dev/md2` (436 GB, 147 GB free today)
this fits, but it is the reason the batch interval is not shorter.

State this plainly in the module docstring so nobody "optimises" it into an
in-place write.

### Resumability

Keep the accumulated diff paths on disk under
`/srv/overpass-radio/filtered/pbf-batch/<sequence>/` until the batch commits.
On restart:

1. Compare `pbf_sequence` with the newest spooled diff.
2. Re-apply anything newer than the PBF header.
3. Delete the spool only after `osmosis_replication_sequence_number` confirms the
   write landed.

A crashed batch must never leave the PBF mid-write — the `os.replace` guarantees
that — and must never lose a diff that the database has already consumed.

## Acceptance criteria

- A batch applies N spooled diffs and leaves the PBF header at exactly the
  newest spooled sequence.
- Killing the maintainer mid-batch leaves a complete, readable PBF at the
  previous sequence (verify with `osmium fileinfo`) and the spool intact.
- Restarting re-applies only the spooled diffs not yet in the header.
- `replication_state.pbf_sequence` matches the PBF header after every batch.
- The maintainer refuses to start when retention does not exceed the batch
  interval by the required margin.
- After a batch, `ls /srv/overpass-radio/planet/*.osm.pbf` shows exactly one
  file and no `tmp*` leftovers.
- No network access: prove it by blocking egress and running a batch from an
  already-spooled window.

## Verification

```
python3 -m unittest tests.test_pbf_maintainer -v
python3 -m unittest discover -s tests -v

# after a real batch
kubectl -n overpass-radio exec <pod> -- \
  osmium fileinfo --json --no-crc /srv/overpass-radio/planet/planet.osm.pbf \
  | grep -o '"osmosis_replication_sequence_number":[0-9]*'
kubectl -n overpass-radio exec <pod> -- \
  sh -c 'ls -la /srv/overpass-radio/planet/*.osm.pbf; df -h /srv/overpass-radio/planet'
```

## Out of scope

- Downloading a fresh dump (#15).
- Deciding what to do when the PBF is lost (#15).
- Any consumer of the PBF (#11).

## Open decisions

- Batch interval. Default 6 h. Shorter means more 35-minute rewrites; longer
  widens the `recent_object` window and lengthens replay after a crash.
- Whether to batch by wall clock or by accumulated diff count. Recommendation:
  wall clock, because the cost is dominated by the file size, which changes
  with time, not with diff count.
- Whether a batch should be skipped when nothing in the window touched a
  retained object. Recommendation: no — the PBF's job is first-sight resolution
  for *future* roots, which needs breadth, not just retained-object churn.
