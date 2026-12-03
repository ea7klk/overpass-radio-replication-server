# 0009 — Enforce reference integrity: one payload, and database never ahead of PBF

- Status: proposed
- Blocked by: #3
- Blocks: #4, #6, #7, #8
- Risk: medium — a false positive blocks replication; a false negative corrupts data
- Size: small, one module plus tests and a startup call site

## Why

The design now has a single point of truth that everything else reads: the local
planet PBF. Two properties of it are load-bearing and neither is currently
checked anywhere.

**1. Exactly one payload.** #7 establishes that one planet PBF exists at rest.
Nothing enforces it. `planet-bootstrap.sh` deletes stray `*.osm.pbf` only on the
path that completes a swap; a crashed run, a manual `aria2c`, or a half-finished
mode-B repair can leave two, and then "the reference" is ambiguous.

**2. The database must never be ahead of the reference.** A diff is a delta. When
a tagged way gains a reference to an object the filter has never seen, the
resolver (#4) answers it from the PBF. If the database has applied diffs the PBF
has not, the PBF describes an older world than the database:

- object X at version 5 in the DB, version 3 in the PBF;
- the resolver emits the version-3 geometry;
- `update_from_dir` either rejects the regression — stalling the cursor for
  every subsequent diff — or accepts it and X reverts permanently.

There is no scheduled re-filter any more to repair that, so it is terminal. This
is the same failure mode that made the weekly swap unsafe (#7), just arriving
through a different door.

## What to build

### `radio_overpass/reference_integrity.py`

Two functions, both pure enough to unit test without a cluster:

```python
def check_single_payload(planet_dir: Path) -> None:
    """Raise unless exactly one *.osm.pbf exists in planet_dir."""

def check_ordering(db_sequence: int, pbf_sequence: int, *, slack: int = 0) -> None:
    """Raise unless db_sequence <= pbf_sequence + slack."""
```

Details that matter:

- `check_single_payload` counts `*.osm.pbf` **excluding** the `mktemp` pattern
  pyosmium creates (`tmp??????-planet.osm.pbf`). A merge in progress is a
  legitimate second file; it is transient and it is not a competing reference.
  Match pyosmium's actual naming (`mktemp(suffix='-' + fname)`, i.e. random
  prefix, dash, original name) rather than guessing. Everything else counts as a
  violation, including `planet-261123.osm.pbf`-style retained dumps.
- `check_ordering` reads `osmosis_replication_sequence_number` from the PBF
  header via `osmium fileinfo --json --no-crc`, and `replicate_id` from each
  slot. A PBF with **no** sequence number (a freshly downloaded dump) is not a
  pass: treat it as "unknown, ordering cannot be proven" and refuse to serve
  dependency resolution from it until `pyosmium-up-to-date` has advanced it once
  and written the sequence. That is precisely the state mode B is in mid-repair.
- `slack` exists for one case only: the PBF may legitimately lag by the diffs
  currently being staged. Default 0; if you use it, justify it in a comment.

### Where it runs

- **Dependency resolver startup and each batch** (#4): both checks before
  touching the PBF. On failure, log one actionable line and back off — do not
  exit, because a sleeping resolver that retries is better than a CrashLoop that
  hides the cause.
- **Applier and filter startup** (#5, only the ordering check, read-only): a
  filter that is outrunning the reference should say so loudly even though it
  does not itself read the PBF.
- **Repair** (#7): before mode A, and again after mode B's catch-up. Mode B is
  *required* to run long enough to satisfy the ordering check before mode A
  starts.

### Reporting

Write `state/reference-integrity.json` on every check:

```json
{
  "payload": "/srv/overpass-radio/planet/planet.osm.pbf",
  "payload_count": 1,
  "pbf_sequence": 7398953,
  "pbf_timestamp": "2026-12-03T07:59:27Z",
  "db_sequences": {"blue": 7398953, "green": 7398901},
  "worst_lag": 0,
  "ok": true,
  "checked_at": "2026-12-03T11:45:00Z"
}
```

#8's status command reads this instead of re-deriving it.

## Acceptance criteria

- One payload plus no temp file passes; one payload plus a live pyosmium temp
  passes; two payloads fail with both paths named.
- `db_sequence == pbf_sequence` passes; `db_sequence > pbf_sequence` fails and
  names the violating slot and the difference.
- A PBF with no sequence number fails ordering with a message saying it must be
  advanced at least once.
- The checks run without a cluster in unit tests: build tiny PBFs with `osmium`
  or ship fixtures, and read the sequence from a header written by
  `osmium cat --output-header`.
- The resolver does not exit on violation; it logs, backs off, and retries.
- `state/reference-integrity.json` is written atomically.
- Suite stays green.

## Verification

```
cd /root/overpass-radio-replication-server
python3 -m unittest tests.test_reference_integrity -v
python3 -m unittest discover -s tests -v

# manual: prove the ordering check against the real files
kubectl -n overpass-radio exec deploy/overpass-radio-overpass-green -- sh -c \
  'osmium fileinfo --json --no-crc /srv/overpass-radio/planet/planet.osm.pbf \
   | grep -o "osmosis_replication_sequence_number[^,]*"; \
   ls /srv/overpass-radio/planet/*.osm.pbf'
```

## Out of scope

- Fixing a violation. Detecting is this issue; #7 repairs.
- Pruning or scheduling.
- Any change to `planet-bootstrap.sh`'s swap path beyond leaving it alone.

## Open decisions

- Whether a violation should pause the filter as well as the resolver.
  Recommendation: no — the filter only reads diffs and writes the replica
  directory; stopping it widens the outage without protecting anything.
- Whether to keep historical `reference-integrity.json` samples. Recommendation:
  overwrite; #8's status command only needs the current state.
