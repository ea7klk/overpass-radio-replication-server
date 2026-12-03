# 0002 — Collect orphaned dependencies with refcounts

- Status: proposed
- Depends on: nothing (but coordinate the state shape with 0001)
- Blocks: 0004 (an unbounded database eventually breaks the 100 GiB PVC)
- Risk: medium — deleting a live object is a serving bug; deleting nothing is a
  slow leak
- Size: medium, ~2 files plus tests

## Why

`osc_filter.promote` (line 114 of `radio_overpass/osc_filter.py`) only ever
**adds** dependencies. When a root loses its tag or is deleted upstream, the
filter removes the root (`roots.discard(key)` in `main`) and leaves every node,
way, and relation that only that root needed.

The full-planet rebuild hid this completely: every run started from a fresh
extract, so orphans never survived. With incremental updates they accumulate
forever.

Two consequences:

- the databases PVC grows monotonically. Current blue DB is 29 GB; the orphan
  growth rate is unknown but bounded by dependency churn, which for ham-radio
  objects (often large multipolygons and long ways) is not negligible;
- the catalog and the database disagree with the "only what the filter needs"
  invariant. A query for an id that is no longer reachable can still return an
  object.

## What to build

1. Persist enough information to compute reference counts. The state already
   has `refs: {object_key: [referenced keys]}`. That is the graph; what is
   missing is a reliable root-to-object reachability calculation and a delete
   path for objects that become unreachable.
2. In `osc_filter.py`, after processing a change stream, compute the set of
   objects reachable from `roots` through `refs`. Objects in `dependencies` that
   are no longer reachable must be emitted as deletions in the same OSC that
   removes the root, and dropped from `dependencies` and `refs`.
3. Never delete an object that is itself in `roots`, even if unreachable
   through the graph (a root can be isolated).
4. Deletion elements must be valid for `update_from_dir`. Use or extend
   `deletion_element` (line 85). If the element has no `version` attribute, do
   not emit the delete; keep the object and log a warning, because Overpass
   cannot apply a delete without a version and a failed batch stalls the whole
   replica cursor. Record the deferred object in the state so a later pass can
   retry it.
5. Handle the incomplete-graph case introduced by 0001. `refs` is only populated
   for objects that were actually emitted, so a dependency fetched via public
   Overpass may have children in the state that were never recorded. Treat a
   missing `refs` entry as "unknown, do not traverse"; `merge_remote_state` in
   `replicator.py` populates `refs` from the query result and should be the
   authority for those subtrees.
6. Bound the work. Implement reachability as an incremental refcount map
   persisted in the catalog, plus a full recompute that runs when the catalog is
   loaded from a bootstrap or repair (issue 0006/0007) and on a sizeable time
   interval (default: once per day). A full traversal per minute is acceptable
   only if the catalog stays small; do not assume it does.
7. Keep the delta format compatible with `minute_worker.commit_applied_state`,
   which parses `delta_items` and `delta_state`. Removal events are already
   understood (`op == "remove"`); reuse them for GC'd objects and make sure
   they carry `root: false` so they do not enqueue dependency work.

## Acceptance criteria

- Deleting a root that is the only referrer of a node emits a valid
  `<delete>` for that node in the same published `osmChange`.
- A dependency referenced by two roots is not deleted when one root goes away.
- An object that is itself a root is never collected.
- Applying the same change twice emits nothing the second time (idempotent).
- A dependency without a `version` attribute is retained, not deleted, and the
  condition is logged and recorded.
- The catalog after collection satisfies: every key in `dependencies` is
  reachable from `roots`, and every key in `roots` is a root.
- The suite stays green.

## Verification

```
cd /root/overpass-radio-replication-server
python3 -m unittest tests.test_osc_filter tests.test_minute_worker -v
python3 -m unittest discover -s tests -v
```

Rehearsal, not on the live slot:

```
# in the job pod, with a scratch DB built from the filtered PBF (see 0005)
OVERPASS_DB_DIR=/srv/overpass-radio/db/staging \
  /opt/overpass/bin/update_from_dir --db-dir=/srv/overpass-radio/db/staging \
  --osc-dir=<scratch> --version=<timestamp> --meta=no --flush-size=0
# then query the scratch DB and confirm the object is gone
```

Add a test that builds a small graph (root way -> node, second root way -> same
node), deletes the first root, and asserts the emitted OSC contains exactly the
expected deletes, using `lxml` to parse the output as the other tests do.

## Out of scope

- Pruning Overpass `augmented_diffs/` or any Overpass-internal files.
- Rewriting the database to compact it.
- Removing dependencies that were never reachable (bootstrap state problems);
  that is 0006's job.

## Open decisions

- Default full-recompute interval: daily wall clock, plus on every catalog
  replacement. If the catalog is large enough that a full traversal is
  noticeable, cap the per-batch work and spread the recompute across batches.
- Whether to keep a tombstone list of collected ids for audit. Default: no;
  the retained 24-hour OSC inspection artifacts plus the log line are enough.
