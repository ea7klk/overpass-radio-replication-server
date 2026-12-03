# 0018 — Cut over and decommission Overpass

- Status: proposed
- Blocked by: #13, #14, #16, #17
- Blocks: —
- Risk: high — this is the only irreversible step in the whole plan
- Size: medium, ingress change plus a soak period

## Why

Everything before this is additive: a new database, a new ingest, a new shim,
all reachable but not on the public path. This issue moves the public hostname
and, only after a soak period, removes the old system.

It is deliberately last, and deliberately reversible until the very end.

## Preconditions — none of these may be skipped

1. The shim reproduces the captured production fixtures for both consumers
   (#13), including the `out count` shape and `elements` array.
2. A soak of at least **7 days** with the shim answering a shadow copy of real
   queries. During the soak, the live path stays on Overpass.
3. `radio-overpass-status` reports exit `0` for 7 consecutive days, including at
   least one full PBF batch cycle.
4. Incomplete ways = 0 and dangling refs = 0, continuously.
5. The rollback procedure has been rehearsed once, and timed.

## Cutover

The ingress currently routes to Service `overpass`:

```
match: Host(`overpass.ea7klk.es`)
services:
- name: overpass
  port: 80
```

Two options; pick one and record why in this issue:

- **A. Repoint the IngressRoute** to the `overpass-shim` Service. One edit,
  instantly revertible. Recommended.
- **B. Rename Services** so `overpass` is the shim and the old one becomes
  `overpass-legacy`. Avoids touching the IngressRoute but renames a live
  object.

Sequence:

1. Confirm the shim answers the real `hamradiomap` query correctly from inside
   the cluster, with production data, immediately before the change.
2. Apply the ingress change.
3. Verify from outside: `curl https://overpass.ea7klk.es/api/interpreter` with
   both consumers' real query shapes.
4. Watch `hamradiomap` in a browser — it is the only interactive consumer.
5. Watch `pota-api` logs for adapter errors.

**Do not stop Overpass.** Its database stays mounted and it keeps running
(unrouted) for the soak week. The rollback is the reverse ingress edit.

## Soak after cutover

One week with the shim serving production. During it:

- keep the Overpass deployment running but unreachable;
- keep the old CronJob disabled — it was removed in the previous plan and must
  not be resurrected;
- compare a sample of shim responses against answers obtained from public
  Overpass for the same bboxes, as an independent check that the data is right,
  not just present.

That last point is the one genuinely new risk of this design: with no external
queries anywhere in the system, nothing outside can disagree with us. A weekly
manual spot-check against a third-party Overpass is the only remaining
independent verification. Put it in the runbook.

## Decommission — only after the soak

In this order, each reversible until the next:

1. Delete the Overpass Deployments (`blue`, `green`) and their Service.
2. Delete the `overpass-radio-databases` PVC (100Gi). **This is the
   irreversible one.** Confirm the shim has served correctly for a week first.
3. Decide the fate of the `filtered` PVC. It holds the diff spool and the shim
   does not need it; the ingest and maintainer do. Keep it.
4. Keep `overpass-radio-planet` — it is the reference (#12, #15).
5. Remove Overpass-specific code: `radio_overpass/minute_worker.py`,
   `osc_filter.py`, `dependency_worker.py`, `build_catalog`, the official-helper
   paths in `replicator.py`, `docker/overpass/*`, `apply-minute.sh`,
   `initial-import.sh`, `rebuild-entrypoint.sh`, `scheduled-rebuild*`, and the
   `overpass` Docker target.
6. Remove the CronJob manifest if any remains, and the `initial-import`,
   `initial-staging` and `full-pbf` entrypoints from the `Dockerfile`.
7. Archive `docs/architecture.puml` and `docs/storage.puml`, or replace them.

Do steps 5–7 as their own commit, after the PVC deletion, so the rollback path
still exists in git while the data is still there.

## Acceptance criteria

- Preconditions documented and met, with dates and evidence, in this issue.
- After cutover, both consumers work from outside the cluster without config
  changes on their side.
- Rollback takes under 5 minutes and has been performed in rehearsal.
- The 7-day soak produces no consumer-visible errors.
- Post-soak, the live database answers with `timestamp_osm_base` populated and
  a plausible `elements` array for a known-populated bbox.
- Decommission leaves `postgis`, `postgis-ingest`, `postgis-pbf-maintainer`,
  `overpass-shim` and the `planet`/`filtered` PVCs; nothing else in the
  namespace.
- Repository no longer contains Overpass worker code, and the test suite still
  passes after its removal.

## Verification

```
# before
curl -s -G https://overpass.ea7klk.es/api/interpreter \
  --data-urlencode 'data=[out:json];nwr["communication:amateur_radio:pota"](50.9,7.0,51.0,7.3);out count;' | jq .

kubectl -n overpass-radio get ingressroute overpass-radio -o yaml

# after
curl -s -G https://overpass.ea7klk.es/api/interpreter \
  --data-urlencode 'data=[out:json];nwr["communication:amateur_radio:pota"](50.9,7.0,51.0,7.3);out count;' | jq .

python3 -m radio_overpass.status --json
python3 -m unittest discover -s tests -v
```

## Out of scope

- Building any of the components.
- Changing consumer configuration. If a consumer needs a change, that is a
  finding that belongs in #13, not here.

## Open decisions

- Option A vs B for the ingress change. Recommendation: A, one reversible edit.
- Whether to keep Overpass as a permanently-available shadow. Recommendation:
  no. It costs 30 GB of disk and a CronJob's worth of confusion for a system
  nothing uses. The spot-check against public Overpass covers the verification
  need.
- Whether the 7-day soak is long enough. If either consumer has a low-traffic
  seasonal pattern, extend until the map has been used at least a few dozen
  times.
