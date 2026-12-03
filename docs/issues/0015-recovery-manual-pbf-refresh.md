# 0015 — Recovery: manual PBF re-download and rebuild

- Status: proposed
- Blocked by: #11, #12, #14
- Blocks: —
- Risk: medium — destructive, but the only path out of a lost reference
- Size: medium, one documented procedure plus its automation

## Why

The PBF is the only independent source of truth. The database is derived from
it. If either is lost or corrupt, there must be a documented way back that does
not depend on a schedule, does not depend on the database being trustworthy, and
does not leave two payloads on disk.

Recovery is a **manual** operation. It is never scheduled, never automatic, and
never triggered by a health check that could flap.

## When to use it

Exactly three cases:

1. The PBF is corrupt (`osmium fileinfo` fails, or a batch left it unreadable).
2. The PBF is so far behind that the `recent_object` window no longer covers the
   gap, so first-sight resolution would return stale data.
3. The database is corrupt and must be rebuilt from an independent source.

If the database is merely *behind* — a failed ingest, a crashed batch — that is
not recovery. Replay from the retained diffs. Recovery is for when the
reference or the store is gone.

## The single-payload rule constrains the order

One payload at rest. A re-download therefore deletes before it downloads:

```
1. stop the ingest and the PBF maintainer
2. record the current db sequence, for the record only
3. delete /srv/overpass-radio/planet/planet.osm.pbf
4. download the newest dump into place
5. advance the PBF with minute diffs until its sequence >= the highest sequence
   the database can prove it applied   (see below)
6. rebuild the database from the PBF   (#14)
7. resume the ingest at the PBF sequence
```

Between steps 3 and 4 the reference does not exist. The database keeps serving
(#13 reads only PostGIS), but first-sight resolution has nothing to fall back to,
so the resolver must queue and wait rather than fail. That is #11's contract.

**This is a stated cost, not an oversight.** Downloading beside the old payload
and swapping at the end would be safer for availability and would violate the
one-payload rule. It was explicitly rejected. If availability during recovery
becomes more important than the disk rule, that is an owner decision and must be
recorded here before the procedure changes.

## Step 5 is the one that gets skipped, and it must not be

A fresh dump carries only a timestamp:

```
fresh dump : osmosis_replication_timestamp=2026-11-23T01:00:04Z
             (no osmosis_replication_sequence_number)
```

The current payload carries both:

```
osmosis_replication_sequence_number=7398953
osmosis_replication_timestamp=2026-12-03T07:59:27Z
```

If the rebuild (step 6) starts from the dump as downloaded, the database is
rebuilt at the dump's date and every object modified in between is temporarily
absent — which is fine if the rebuild is the only consumer, but leaves the
resolver answering from a PBF that is behind the data. Advancing the PBF first
(step 5) removes the ambiguity entirely and costs a bounded amount of time: a
ten-day gap is ~14,400 minute diffs, which `pyosmium-up-to-date` streams at the
rate the feed serves them.

Since step 6 rebuilds the database from the same PBF, "the highest sequence the
database can prove it applied" reduces to: advance until the PBF is at the
sequence recorded in step 2, or until upstream head, whichever is later. Then
rebuild.

## Automation vs procedure

Implement `radio_overpass.recovery` with:

```
--refresh-pbf        perform steps 3-5, resumable, refuses without --yes-delete
--rebuild-db         perform step 6 by invoking the #14 bootstrap with --force
--status             report what state a partial recovery is in
```

Every mode must be resumable: a download that dies at 80% resumes with `aria2c
--continue`, and a rebuild that dies leaves the previous database intact via
#14's schema-swap.

Write `state/recovery.json` at each transition so an operator who walks away
mid-recovery can see where it stopped:

```json
{"phase": "downloading", "started_at": "...", "target_sequence": 7398953,
 "downloaded_bytes": 62123456789, "note": "payload deleted; no reference until complete"}
```

## Acceptance criteria

- `--refresh-pbf` refuses to run without `--yes-delete` and says what it will
  delete.
- A refusal prints the current payload path, size, and sequence.
- After a completed recovery, exactly one payload exists and its header sequence
  is >= the pre-recovery database sequence.
- `--rebuild-db` on a live-consistent database produces the same retained counts
  as a fresh bootstrap.
- Killing `--refresh-pbf` mid-download and re-running resumes rather than
  restarting from zero.
- `--status` correctly reports each interrupted phase.
- Nothing invokes recovery on a timer; prove it by grepping the manifests.

## Verification

```
python3 -m unittest tests.test_recovery -v
python3 -m unittest discover -s tests -v

# rehearsal, end to end, on the scratch stack
radio_overpass.recovery --refresh-pbf --yes-delete --dry-run
radio_overpass.recovery --status
```

Rehearse against a **scratch payload file** (a small regional extract) rather
than the real 93 GB planet — the procedure is about ordering and resumability,
not about bandwidth. Only the final acceptance run should touch the real
payload, and only with the ingest stopped.

## Out of scope

- Detecting the need for recovery automatically. #17 surfaces the signals;
  a human decides.
- Recovering without network access. A lost PBF means a re-download, by
  definition.
- Backfilling diffs from upstream when the replica window does not cover the
  gap — recovery replaces the gap with a fresh baseline instead.

## Open decisions

- Whether `--rebuild-db` should be a separate command or a flag on bootstrap.
  Recommendation: separate entry point, shared implementation, because the
  operator intent is different and the audit trail should show which one ran.
- The 14-day `recent_object` retention mentioned in the index. If recovery is
  expected to be rare, 7 days is enough; if the dump is regularly more than a
  week old when a recovery happens, raise it. This is a configuration decision
  that should be recorded here once made.
