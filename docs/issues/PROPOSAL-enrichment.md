# Enrichment of newly arriving tagged elements — investigation and proposal

Status: **proposal, not implemented.** 2026-12-03.

Scope: the Overpass database is assumed to stay and to be updated minutely. The
open problem is exactly one — when a tagged element arrives in a diff and
references objects the database does not have, how do we *detect* that and
*resolve* it, using the least possible local disk.

This supersedes the PostGIS plan in #10–#18 for the resolution question only.
The storage decision is left open in §7.

---

## 1. What the problem actually is

A minutely diff is a delta. When a tagged way is modified, the diff contains the
way with its full `nd` list — but the nodes it references are only present if
they also changed in that same minute. Objects touched years ago are not there.

Measured on three real radio-tagged modifications from the live feed:

| sequence | type | refs | already local | needed enriching |
| --- | --- | --- | --- | --- |
| 7397922 | way | 9 | 0 | 9 |
| 7398871 | way | 28 | 28 | 0 |
| 7397816 | relation | 15 members | 0 | 15 |

**76% of references were already local** (28 of 37 in the way cases). The
enrichment need is real but it is the minority case, and it is bounded: a
handful of objects per edit, not per diff.

Two operations have to be separated, because they have completely different cost
profiles:

- **TEST** — "which of these refs do I lack?" Runs on every diff, must be
  sub-millisecond.
- **RESOLVE** — "give me these specific objects." Runs rarely, can be a network
  call.

Conflating them is what makes systems like this slow. The test happens thousands
of times a minute; the resolve happens a few times a day.

---

## 2. What was measured

### 2.1 The local Overpass instance is an excellent test oracle

```
$ curl -s -G http://127.0.0.1/api/interpreter --data-urlencode \
  'data=[out:json];(node(id:22073115,1);way(id:2556770););out ids;'

{"elements":[{"type":"node","id":22073115},{"type":"way","id":2556770}]}
TIME 0.031634s  SIZE 343
```

Note `node id 1` was correctly omitted — it does not exist. So a single batched
query answers "which of these 50 ids do I have" in **31 ms**, with **zero
network**, **zero rate limit**, and **zero additional disk**. The database that
must exist anyway is itself the authoritative existence test.

### 2.2 The OSM API resolves complete closures in one request

```
GET /api/0.6/way/2556770/full
  -> HTTP 200, 1,978 B, 4 nodes + 1 way, all refs resolved: True

GET /api/0.6/relation/15580003/full
  -> HTTP 200, 111,945 B, 537 nodes + 15 ways + 1 relation

GET /api/0.6/relation/2308446/full
  -> HTTP 200, 2,093,111 B, 8000 nodes + 648 ways + 1 relation
```

`/full` walks the closure **server-side**. For a way it is one small request.
For a relation it is the entire recursive membership. This removes the need for
any client-side graph walk — the thing that made `dependency_worker` complicated.

Latency measured over 5 sequential calls: **110–126 ms**.

Batch endpoints also work and are useful for loose refs:

```
GET /api/0.6/nodes?nodes=<500 ids>   -> HTTP 200, 95,141 B, 500 nodes
GET /api/0.6/ways?ways=<ids>          -> HTTP 200, 2,550 B, 2 ways
```

### 2.3 Public Overpass is not usable for automation

```
https://overpass-api.de/api/interpreter  -> HTTP 502
  "This Overpass API server is currently at capacity.
   All query workers are busy and the request queue is full."
  "For heavy or automated use, run a local Overpass API instance"
```

Repeated over multiple attempts. `overpass.private.coffee` returned an HTML
error body for the relation query.

**Conclusion: do not build the resolver on public Overpass.** It is
intermittently unavailable by design, and it explicitly directs automated users
elsewhere. The OSM API — which exists for exactly this purpose — is reliable and
faster.

### 2.4 Resolution rate is trivial

Measured from the live feed over 1,760 sampled minutes (~29 h):

```
minute diffs containing any radio change   8 of 1760   (0.45%)
radio-tagged objects touched               8           (6-7 per day)
references needing enrichment              ~2 per day
```

Against OSM's stated limit of 2 concurrent connections and a requirement for a
identifying User-Agent, this is nothing. The design should be judged on
correctness and disk, not throughput.

---

## 3. Design: a two-tier known-set

The central idea: **the database holds the data; a small in-memory id set answers
"is this a dependency?" without touching anything.**

### 3.1 The known set

The filter loop sees every object in every diff (~1,500–9,700 objects per
minute) and must decide, for each, whether it matters. That decision is a set
membership test over the ids currently in the database:

```
nodes       5,267,754
ways          153,802
relations       6,542
              ─────────
               5.4M ids
```

Held as a sorted `uint64` array per type: **43 MB of RAM, 0 bytes of disk**. Or
as a bloom filter with a 1% false-positive rate: **~6 MB**, where a false
positive costs one unnecessary fetch — harmless.

The set is derived from the database at startup and updated as objects are
added/removed. Nothing new is persisted.

### 3.2 Why the set is safe to trust and how it self-heals

The set is an optimisation, not the authority. The authority is the local
Overpass DB, queried in 31 ms via `out ids` (§2.1). Run that batched check:

- on every diff containing a tagged object, for that object's refs;
- as a periodic audit over recently enriched objects.

Any divergence between set and DB is corrected by the audit, and because the
audit is local and cheap there is no reason not to run it often.

---

## 4. The enrichment loop

Per minute, for each tagged object `O` in the diff:

```
1. refs = O's references (nd refs for ways, members for relations)
2. MISSING = [r for r in refs if r not in known_set]      # in-memory, instant
3. if MISSING:
       resolved = resolve(MISSING, O)                     # network, rare
       emit resolved as a synthetic OSC *before* O        # ordering matters
       known_set.update(resolved)
4. apply O
```

### 4.1 Resolution strategy by object type

| `O` is | refs are | resolve with | cost |
| --- | --- | --- | --- |
| node | none | nothing | — |
| way | nodes | `GET /nodes?nodes=<up to 500>` | one request, ~95 KB for 500 |
| way (many missing) | nodes | `GET /way/{id}/full` | one request, whole way |
| relation | ways, nodes, relations | `GET /relation/{id}/full` | one request, full closure |

For a relation, `/full` is the clear winner even though it can be 2 MB: it
replaces a hand-written recursive walk and cannot get the traversal order wrong.

### 4.2 Ordering is not optional

Resolved dependencies must be applied **before** the object that references them,
in type order (nodes → ways → relations). Otherwise there is a window in which
`update_from_dir` writes a way whose nodes do not exist, which is precisely the
dangling-reference defect this whole design is trying to avoid.

Emit a single synthetic `osmChange` containing:

```xml
<osmChange>
  <create>  ...resolved nodes...  </created in nodes group>
  <modify>  ...resolved ways...   </modify>
  ...then the original tagged object in its normal group...
</osmChange>
```

and hand it to `update_from_dir` as one file, so the batch is atomic.

### 4.3 Failure handling

| situation | behaviour |
| --- | --- |
| OSM API 429 / 5xx | exponential backoff, retry; the diff stays queued, cursor does not advance |
| object genuinely deleted upstream | record as unresolvable, drop the reference, log once |
| ref exists but is a way/relation, not a node | recurse once via `/full`, bounded depth 4 |
| a ref never resolves after N attempts | apply `O` with the reference removed **and flag the object incomplete** rather than serving a broken geometry |

The last case is the one that needs a decision — see §6.

---

## 5. Dependents, not just dependencies

The question says "dependents", which can mean two directions:

- **dependencies** (outgoing): what `O` references. Needed for geometry. Covered
  above.
- **dependents** (incoming): what references `O`. Needed when a *dependency*
  changes and we must update the objects that use it.

For the second, the filtered Overpass DB answers directly:

```
way(bn:<node_id>);out ids;      # ways containing this node
relation(bw:<way_id>);out ids;  # relations containing this way
```

Because the database is filtered to our objects, this is cheap, and it is how a
node move propagates to its parent ways and then to relations. Add a propagation
step:

```
for each changed dependency d:
    parents = query dependents of d
    for each parent p in parents: re-emit p (and its own dependents, depth 2)
```

Bounded depth: node → way → relation. Empirically the fanout is tiny — 99.1% of
nodes belong to exactly one way (measured over the whole extract), so this loop
is almost always one hop.

---

## 6. The decision that matters: incomplete objects

If a reference cannot be resolved (deleted upstream, API down past the retry
budget), you have three choices:

1. **Drop the tagged object** until it resolves. The feature disappears from the
   map, then returns. Clean data, visible gap.
2. **Serve it with the missing reference omitted.** The geometry is wrong —
   possibly a 1-point line or a way that ends in mid-air — with no indication.
   This is the failure mode that is invisible to consumers.
3. **Serve the last known good geometry**, flagged stale. The feature lags but
   never lies.

Recommendation: **3, falling back to 1**. Never 2. The earlier PostGIS work
established that partial geometry is not detectable by consumers, so it must
never be stored.

---

## 7. Storage options compared

All figures from measurement; no estimates except where flagged.

| Option | Extra disk | Reference source | Notes |
| --- | --- | --- | --- |
| **A. DB only** | **0 B** | local Overpass `out ids` + OSM API | smallest; relies on network for first sight |
| **B. A + filtered PBF** | **57 MB** | local PBF for objects in the extract, API for the rest | offline-capable for most lookups |
| **C. B + 7-day diff spool** | **~540 MB** | + covers everything changed recently | near-total offline resolution |
| **D. Full planet PBF** | **93.4 GB** | complete offline | the current design; 170× option C |

The Overpass DB itself (30 GB) is common to all options and is not counted.

**Option A is viable and is the minimal answer.** Its only dependency is the OSM
API for genuinely unseen objects — measured at ~2 requests/day, 110 ms each.

**Option C is the recommended default**: 540 MB buys near-total offline
resolution and removes the network from the critical path, at 0.6% of the disk
the planet PBF costs.

### 7.1 A note on the 30 GB database

Measured earlier: that database is **29.9 GB of `.map` index and 0.3 GB of
data**, and `.map` size is driven by ID space rather than content (20,000 nodes
with contiguous ids → 262 KB; the same 20,000 strided across the id space →
5.2 GB).

So if "minimal database size" is also in scope, the same filtering logic in a
schema keyed by OSM id — PostGIS, SQLite, or anything with a real index —
lands at **1–3 GB** for the identical content. Keeping Overpass costs 10–30×
the disk for the same data. That is a separate decision from enrichment; it is
called out here because the user is optimising disk.

---

## 8. What would be built

Five components, none large:

1. **KnownSet** — sorted id arrays per type, built from the DB at startup,
   updated on apply. 43 MB RAM, no disk. (`known_set.py`)
2. **GapDetector** — extract refs from a parsed diff, diff against KnownSet,
   produce the missing list. Pure function, fully testable. (`gaps.py`)
3. **Resolver** — OSM API client: `/nodes`, `/ways`, `/relation/{id}/full`, with
   backoff, a identifying User-Agent, and a 2-connection cap. (`resolve.py`)
4. **OscComposer** — merge resolved objects into the original diff in type
   order, emit one atomic `osmChange`. (`compose.py`)
5. **Propagator** — for changed dependencies, find dependents via
   `way(bn:)`/`relation(bw:)` and re-emit them, depth 2. (`propagate.py`)

Plus the audit: a periodic batched `out ids` check that KnownSet matches the DB.

---

## 9. Open questions for the owner

1. **Storage option** — A (0 B), B (57 MB), C (540 MB, recommended), or D
   (93.4 GB, current)?
2. **Incomplete objects** — stale-then-drop (§6, recommended) or something else?
3. **Is the 30 GB Overpass DB in scope?** If yes, the same design against a
   properly-keyed schema is 1–3 GB and the enrichment logic is unchanged.
4. **Offline requirement** — must enrichment work with no internet, or is the
   OSM API acceptable? This is the difference between option A and option C.

Answer 1 and 4 and the issue set can be rewritten against them.
