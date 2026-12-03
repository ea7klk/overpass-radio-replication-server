# 0011 — Reference resolution and completeness guarantees

- Status: proposed
- Blocked by: #10
- Blocks: #14, #15
- Risk: **high** — this is where wrong data gets written silently
- Size: medium, resolver module plus the completeness rules

## Why

A diff is a delta. When a tagged way references a node the database has never
seen, that node is in no diff and not in any table. Something must supply it.
That is the resolver.

The resolver is also the place where a subtle bug produces *plausible but wrong*
output, which is worse than an error. The most important part of this issue is
not the lookup — it is the guarantee that incomplete geometry is never stored.

## The trap, measured

When a way's nodes are only partially present, `ST_MakeLine` does not return
NULL. It returns a degenerate linestring built from whatever points it found:

```
unguarded: LINESTRING(11.3100484 48.2013781)  points=1
guarded:   geom_is_null=true
```

That is a valid `LineString` at a valid-looking coordinate, in the wrong place,
with no error. It renders on the map as a misplaced feature. Nothing downstream
can detect it.

Two defences, both required:

1. **Structural** — `osm_way.node_count` plus
   `CHECK (geom IS NULL OR ST_NPoints(geom) = node_count)` (#10). A partial
   build violates the constraint and the transaction aborts.
2. **Query-level** — only materialise a way when the join is complete:

```sql
UPDATE osm_way w SET geom = sub.g
FROM (
  SELECT wn.way_id, ST_MakeLine(n.geom ORDER BY wn.pos) AS g
  FROM way_node wn
  JOIN osm_node n ON n.id = wn.node_id
  WHERE wn.way_id = ANY($1)
  GROUP BY wn.way_id
  HAVING count(*) = (SELECT count(*) FROM way_node x WHERE x.way_id = wn.way_id)
) sub
WHERE w.id = sub.way_id;
```

Ways that fail the `HAVING` clause keep `geom = NULL` and are never served.
A `NULL` geometry is a visible absence; a 1-point line is an invisible lie.

## Resolution order

Strictly in this order, stopping at the first hit:

1. **Retained tables** (`osm_node`/`osm_way`/`osm_relation`).
2. **`recent_object`** — every object touched within retention, whether or not
   it is retained. This is what makes a lagging PBF safe (#12).
3. **The planet PBF** — `osmium getid -r` for objects untouched within the
   retention window, i.e. genuinely old objects.

Stage 2 is load-bearing. Without it, an object created an hour ago and
referenced by a diff would be answered from a PBF that is up to one batch
interval stale, and stale geometry would be written with no way to detect it.

If none of the three has the object, it does not exist or was deleted: record
the fact in `pending_resolution.last_error` and move on. Never invent a
placeholder node.

## Closure walking

Resolving one missing node is not enough — that node may be a member of a way
that is itself a member of a retained relation. Walk transitively:

- from a way: its nodes;
- from a relation: its members, and their members, to a bounded depth (default
  4; relations in this dataset have at most 20 members and nesting is shallow);
- record each resolved object in the appropriate table so the next walk is free.

After any resolution pass, re-materialise affected geometry and assert the
completeness constraint holds. If a retained way still has `geom IS NULL` after
resolution, that is a hard failure: log it, leave the way out of serving, and
surface it in status (#17).

## Deletion and orphan handling

Deleting a retained root must remove the dependencies that only it referenced:

```sql
DELETE FROM osm_node n
WHERE NOT EXISTS (SELECT 1 FROM way_node wn WHERE wn.node_id = n.id)
  AND NOT EXISTS (SELECT 1 FROM relation_member rm
                  WHERE rm.type='n' AND rm.ref = n.id)
  AND NOT EXISTS (SELECT 1 FROM osm_node r WHERE r.id = n.id AND r.tags ?| $prefix_keys);
```

Two rules:

- Never collect an object that is itself retained (has a matching tag), even if
  unreferenced.
- A node shared by two ways is retained while either exists. The fanout
  measurement makes this rare (0.9% of nodes) but not optional.

Deletes must be applied in dependency order: relation members, then way nodes,
then the ways and relations themselves, so the reverse indexes are never
momentarily inconsistent within the transaction.

## Acceptance criteria

- A way whose nodes are all present gets non-NULL geometry with
  `ST_NPoints(geom) = node_count`.
- A way with one missing node gets `geom IS NULL`; the constraint never fires
  because the build is guarded.
- An attempted unguarded build (test that bypasses the guard) is rejected by the
  CHECK constraint.
- Resolution finds an object in retained tables without touching
  `recent_object` or the PBF.
- An object present only in `recent_object` resolves from there and the PBF is
  not read.
- An object absent from both resolves from the PBF.
- An object absent from all three is recorded as unresolvable, and the way it
  belonged to keeps `geom IS NULL`.
- Deleting a retained root removes its exclusive dependencies and leaves shared
  ones.
- Every resolved object becomes free on the next lookup (no repeated PBF reads).

## Verification

```
python3 -m unittest tests.test_resolver -v
python3 -m unittest discover -s tests -v
```

Include a regression test that reproduces the 1-point linestring explicitly:
build a way with one of two nodes present, run the unguarded SQL, assert the
constraint rejects it or the guard returns NULL.

Measure the PBF lookup path once against the real payload:

```
kubectl -n overpass-radio exec <pod> -- \
  osmium getid -r /srv/overpass-radio/planet/planet.osm.pbf n22073115 -o /dev/stdout
```

## Out of scope

- Building the batch PBF updater (#12).
- Serving queries (#13).
- Initial bulk load (#14).

## Open decisions

- Relation geometry. Recommendation: centroid plus bbox, not full collection,
  until a consumer needs more.
- Whether unresolvable references should block serving of the parent. They
  already do, via `geom IS NULL`. Confirm that a NULL-geometry way being
  invisible is the desired behaviour rather than an error surfaced to the
  client.
