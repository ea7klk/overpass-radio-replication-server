# 0001 — Close references gained by roots that are already known

- Status: proposed
- Blocked by: —
- Blocks: #4
- Risk: **high** — with no periodic re-filter, a closure bug is permanent
- Size: small, ~2 files plus tests

## Why

`osmium tags-filter` on the Planet PBF guaranteed closure: every object
referenced by a matching object was included in the extract. The incremental
path has to reproduce that guarantee from diffs, and currently does not for one
class of change.

A diff is a delta, not a state. When a tagged way is edited to reference a node
that has not been touched in years, the node is in no minute file. Something
must fetch it. `dependency_worker` does fetch it — but only for roots the
catalog has just discovered.

Concretely, in `radio_overpass/minute_worker.py`:

- `commit_applied_state` (around line 245) scans the deltas between the old and
  new cursor and collects `newly_seen` **only** when
  `item.get("op") == "add" and item.get("root")` (line 258). That is "this
  object became a root", not "this root needs a new object".
- The dependency replay loop in `stage_change` (line 151 onwards) only
  re-filters when `common.gzip_contains(downloaded.path, ids_path)` is true,
  i.e. when the referenced id appears in the same diff. It does not cover the
  case where the reference is absent from the diff entirely.
- Meanwhile `osc_filter.promote` (line 114) records the reference in the
  membership `dependencies` set, so the catalog claims to know it while the
  database may not contain it.

Net effect: an existing root gains a reference to an untouched object, the
catalog records it, nothing fetches it, and Overpass serves a way whose node is
missing permanently, because there is no longer any scheduled re-filter to
re-derive the correct set (#7).

## Why this is now blocking rather than defensive

There used to be a four-hourly full re-filter that repaired any closure gap
implicitly. That is being removed (#7): the planet PBF is now maintained
continuously with minute diffs and never rebuilt on a schedule. Nothing
downstream will ever re-derive the correct object set.

So a closure gap is no longer a temporary inconsistency that the next run fixes.
It is permanent, and it surfaces as a way whose node is simply absent from the
database for every query after that point. Issues #1 and #2 are prerequisites for
enabling the incremental path, not follow-ups.

## What to build

Make "this diff introduced a reference we cannot resolve locally" a first-class
event that reaches the dependency queue, regardless of whether the root is new.

1. In `radio_overpass/osc_filter.py`, when an emitted element (root or retained
   dependency) has references that are neither in `refs` nor present in this
   change stream, record them explicitly in the delta as pending references.
   The existing state shape is `{"roots": [...], "dependencies": [...],
   "refs": {...}}`; add a `"pending"` mapping of `object_key -> [referrer keys]`
   so 0002 can avoid collecting them.
2. In `radio_overpass/minute_worker.py`, extend `commit_applied_state` to queue a
   dependency task for every root that has pending references in any delta
   between `old_cursor + 1` and `sequence`, not only for `op == "add"` roots.
   Reuse `common.atomic_json(queue_path(queue_dir, root_key), {...})`; the
   payload must stay `{"root": ..., "sequence": ...}` because
   `dependency_worker.load_task` validates exactly that shape.
3. Queue entries must be idempotent: re-observing the same gap must rewrite the
   same file with the earliest sequence, never create a second entry, and must
   not resurrect an entry for a root that is no longer in `catalog.roots`
   (`dependency_worker.run` already discards those).
4. When `dependency_worker` resolves a root, it must clear the pending entry
   for that root from the catalog as well as applying the OSC. Touch
   `refresh_batch` in `radio_overpass/dependency_worker.py`, around line 107,
   where `common.merge_remote_state` is called.

Do not block the publish on the dependency fetch. `dependency_worker` calls
public Overpass, which can be slow or down; the filtered batch must still be
applied. The accepted behaviour is eventual closure, bounded by the queue
draining, with the outstanding work visible in the catalog `pending` map.

## Acceptance criteria

- A diff that modifies an existing root to add a reference to an object absent
  from the diff produces a dependency queue file for that root after
  `commit_applied_state` runs.
- The same gap observed twice produces one queue file, not two.
- A root that is already known and gains no new reference produces no queue
  file (no queue churn on every edit).
- `pending` is persisted in the catalog and removed once the dependency batch
  for that root is applied.
- The OSC published to the replica directory is unchanged in structure: still
  a valid `osmChange` with `create`/`modify`/`delete` groups.
- `python -m unittest discover -s tests -v` stays green.

## Verification

```
cd /root/overpass-radio-replication-server
python3 -m unittest tests.test_osc_filter tests.test_minute_worker -v
python3 -m unittest discover -s tests -v     # 47 + new tests, all OK
```

Add tests to `tests/test_osc_filter.py` and `tests/test_minute_worker.py`.
Follow the existing fixture style in those files: they write real gzipped OSC
files into `tempfile.TemporaryDirectory()` and call `stage_change` /
`commit_applied_state` directly. Do not add `osmium` imports; the suite must run
without it.

## Out of scope

- Fetching the missing objects. That stays in `dependency_worker`.
- Orphan removal (0002).
- Any change to what is published to `replica/`.

## Open decisions

- If the reference PBF is unavailable (repair in progress, #7 mode B deletes it
  before downloading), `pending` grows. Default behaviour: keep retrying with the
  existing backoff in `dependency_worker.run` and expose the backlog count in
  `state/replica-status.json` (#3/#8). Do not stop publishing — the filter only
  touches diffs and the replica directory, and pausing it widens the outage
  without protecting anything.
- Whether `pending` should also be backfilled on a repair. Recommendation: yes —
  #7 rebuilds the catalog and database from the PBF, which closes every gap by
  construction, so the repair clears `pending` as a side effect rather than
  replaying the queue.
