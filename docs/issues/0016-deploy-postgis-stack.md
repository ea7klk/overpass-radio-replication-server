# 0016 — Deploy the PostGIS stack in `overpass-radio`

- Status: proposed
- Blocked by: #10
- Blocks: #18
- Risk: medium — a new persistent store with a destructive default StorageClass nearby
- Size: medium, manifests plus a scratch verification

## Why

The database, the ingest, the maintainer and the shim all need to run somewhere
that is not a scratch pod. This issue creates that stack, with the storage
choices that make it safe to operate.

## Components

All in namespace `overpass-radio`, node `spainip-k3s`, following the existing
workload conventions (`imagePullSecrets: registry-credentials`,
`automountServiceAccountToken: false`, nodeSelector on hostname).

### `postgis` StatefulSet

Model it on `myota-test/myota-geo-postgres`, which is the working pattern in
this cluster: `postgis/postgis:16-3.4`, a plain StatefulSet, `local-path`-style
PVC, no operator installed.

**Use `retained-local-path`, not `local-path`.** The default StorageClass here
has `reclaimPolicy: Delete`, and this database is the system of record. A
mistaken `kubectl delete pvc` must not destroy it. Verified in the cluster:

```
NAME                  PROVISIONER             RECLAIMPOLICY
local-path (default)  rancher.io/local-path   Delete
retained-local-path   rancher.io/local-path   Retain
```

- 50Gi request. Measured geometry volume suggests far less is needed
  (5.35M way-node references, ~86 MB of coordinates), but leave room for
  `recent_object` history, indexes, WAL and autovacuum headroom.
- Credentials from a Sealed Secret, not a ConfigMap. `registry-credentials`
  shows Sealed Secrets are in use.
- `shared_buffers` and `work_mem` tuned for a 436 GB node with a small working
  set; the serving queries are bbox + GIST.
- Do **not** mount the `databases` PVC. The Overpass slots stay untouched until
  #18.

### `postgis-ingest` Deployment

- `replicas: 1`, `strategy: Recreate`. Two writers would violate the
  single-cursor rule; the advisory lock in #10 is the backstop, not the plan.
- Same image as the PBF maintainer.
- Mounts: `planet` (read-write, for the batch rewrite), `filtered`
  (read-write, for the diff spool).
- Egress to `planet.openstreetmap.org` only.
- Gate `INGEST_ENABLED` so the Deployment can exist before the database is
  bootstrapped. Default `0` at first apply.

### `postgis-pbf-maintainer` Deployment

- `replicas: 1`, `strategy: Recreate`.
- Mounts: `planet` read-write, `filtered` read-write (shared diff spool).
- No egress. It consumes what the ingest spooled (#12).
- Gate `PBF_MAINTAINER_ENABLED`.

### `overpass-shim` Deployment

- `replicas: 2` once proven, `1` to start.
- No PVC mounts; it only reads PostGIS over the network.
- Resources: requests `cpu: 100m`, `memory: 128Mi`; limits `memory: 512Mi`.
- Readiness on `/healthz`, not on a query. The current Overpass probe issues
  `[out:json];node(1);out;` every 10 s — 8,640 pointless queries/day.

### Service naming and the ingress

The live IngressRoute routes `Host(overpass.ea7klk.es)` to Service `overpass`
port 80:

```
kubectl -n overpass-radio get ingressroute overpass-radio -o yaml
  routes:
  - kind: Rule
    match: Host(`overpass.ea7klk.es`)
    services:
    - name: overpass
      port: 80
```

Do **not** repoint that Service in this issue. Create a second Service
`overpass-shim` for testing, and leave the cutover to #18. Anything else risks
taking the live map down during a deployment issue.

## Verification without disturbing production

- `kubectl apply --dry-run=server -k fleet/overpass-radio` accepts the manifests.
- With all three gates at `0`, all pods reach Ready and log one disabled line.
- The PostGIS pod answers `select postgis_version()` and survives a
  `kubectl delete pod` (StatefulSet recreates it, data intact).
- The PVC is bound from `retained-local-path`; verify with
  `kubectl get pvc -o jsonpath='{.spec.storageClassName}'`.
- The shim Service answers `/healthz` on a cluster-internal path.
- No manifest references the live `overpass` Service.

## Acceptance criteria

- Manifests validate and apply cleanly in the `overpass-radio` namespace.
- The database PVC uses `retained-local-path`.
- Credentials come from a Sealed Secret; no plaintext password in git or in a
  ConfigMap.
- Each Deployment has an enable gate and is `replicas: 1` except the shim.
- The existing Overpass Deployments, CronJob and Service are untouched by this
  issue.
- `ttlSecondsAfterFinished: 3600` on the existing repair workload is preserved
  (it is an uncommitted local change from the 2026-12-03 incident).

## Verification

```
kubectl apply --dry-run=server -k fleet/overpass-radio
kubectl -n overpass-radio get sts,deploy,pvc
kubectl -n overpass-radio exec sts/postgis -- psql -U postgres -tAc 'select postgis_version()'
kubectl -n overpass-radio get ingressroute overpass-radio -o yaml | grep -A4 services
```

## Out of scope

- Loading data (#14).
- Cutting traffic over (#18).
- Removing Overpass (#18).

## Open decisions

- PVC size. Recommendation: 50Gi. The measured data volume is small; the
  headroom is for `recent_object` retention and index bloat.
- Whether to run Postgres on the same node as the PBF. It must be the same node
  anyway (local-path PVCs are node-bound, and the nodeSelector pins everything
  to `spainip-k3s`), so this is really a question of whether the stack should
  move to its own node later. Recommendation: stay, and revisit if disk
  pressure recurs.
- Whether the shim needs a HorizontalPodAutoscaler. Recommendation: no. Traffic
  is one non-probe request per three hours.
