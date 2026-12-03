# 0019 — Shrink the Overpass database with lz4 map compression

- Status: **operational step COMPLETE 2026-12-03 17:06Z.** Code change committed
  (`fac2475`); image build and deploy still pending, so the CronJob stays
  suspended until it ships.
- Blocked by: —
- Blocks: —
- Risk: medium — requires a full reimport and a cutover, and is silently undone by any later uncompressed rebuild
- Size: small code change, one operational rebuild

## Why

The Overpass database is 30 GB, of which **29.9 GB is `.map` index and 0.3 GB is
actual data**:

```
nodes.map      25.5 GB
ways.map        4.4 GB
relations.map  76.5 MB
                ------
                30.0 GB   (99.1% .map)
all .bin files  ~0.3 GB   (the real content)
```

And `.map` size is a function of **ID space**, not of content. Measured on the
live database:

```
max node id      14,185,019,282
nodes.map size   25,544,884,224 bytes
bytes per id     1.801
```

We hold 5.27M nodes across a 14.2-billion-ID range — 0.037% occupancy — and
Overpass writes every empty slot. Sampling the first 2 MB and 64 KB at offset
12 GB of `nodes.map` showed **all zeros**, yet the file is fully allocated.

`--map-compression-method=lz4` compresses those runs. Because they are zeros,
the ratio is high.

## Measured

Synthetic database, 20,000 nodes spread across a realistic global ID range
(14.2e9, matching the live `max node id`):

```
default                        5,242,880,000 B   (5.24 GB)
--map-compression-method=lz4     655,360,000 B   (0.655 GB)
                               ─────────────────
                                 8.0x smaller
```

## What the flag does and does not do

**Does:** compresses `.map` files with lz4, at import time only.

**Does not:**
- compress `.bin` files. Tested `--compression-method=gz` alongside: 627 MB vs
  628 MB. No measurable gain, because `.bin` is only 0.3 GB of the 30 GB.
  Do not set it.
- apply to an existing database. There is no in-place migration. A **full
  reimport** is required, followed by a blue/green cutover.

## Interaction with `update_from_dir`

`update_from_dir` does **not** accept `--map-compression-method`:

```
$ update_from_dir --db-dir=... --osc-dir=... --map-compression-method=lz4
Unkown argument: --map-compression-method=lz4
```

It works anyway, because the compression method is recorded in the database and
read back by the updater. Verified on a scratch lz4 database:

```
$ update_from_dir --db-dir=<lz4 db> --osc-dir=... --version=... --flush-size=0
Update complete.
$ osm3s_query --db-dir=<lz4 db> "[out:xml];node(id:700001,999999999);out;"
  <node id="700001" lat="9.0000000" lon="9.0000000"/>     <- modified
  <node id="999999999" lat="8.0000000" lon="8.0000000"/>  <- created
$ stat -c %s nodes.map
655,425,536                                             <- still compressed
```

So minutely/diff-based updating of an lz4 database is fine. The method is fixed
at import and cannot drift.

## The trap that makes this a code change, not a flag

`scheduled_rebuild.py` rebuilds the whole database every four hours
(`schedule: "0 */4 * * *"`). Its import path does not pass the compression flag:

```python
# radio_overpass/replicator.py, _update_database
command = [update_binary, f"--db-dir={db_dir}"]
if config.get("meta_mode"):
    command.append(config["meta_mode"])
```

Applying lz4 by hand without this change means **the next scheduled rebuild
replaces the compressed database with an uncompressed one**, silently, at the
next 4-hour boundary. That is worse than not doing it, because the size
regression would appear unexplained.

Therefore the change has two halves and both are required:

1. **Operational** — rebuild now with the flag, cut over. Done first so the
   benefit is immediate.
2. **Code** — propagate `map_compression_method` from config into the import
   command so every future rebuild preserves it. Requires an image build and
   deploy.

Until (2) is deployed, the CronJob **must stay suspended**, or it will undo (1).

## What to build

### Code

- Add `"map_compression_method": "lz4"` to `docker/replicator/config.json`,
  `config.example.json`, and the JSON embedded in
  `fleet/overpass-radio/configmap.yaml`. Keep all three in step.
- In `radio_overpass/replicator.py::_update_database`, append
  `--map-compression-method=<value>` when the key is set and non-empty. The
  flag only applies to `update_database`, never to `update_from_dir`.
- Validate the value against the accepted set (`no`, `gz`, `lz4`) and fail at
  startup on anything else, rather than letting `update_database` fail 2 minutes
  into an import.
- Add a startup assertion: read the existing database's compression and log it
  once, so a rebuild that would change it is visible before it happens.

### Operational procedure (performed 2026-12-03)

```
1. suspend the CronJob                    kubectl -n overpass-radio patch cronjob \
                                            overpass-radio-replication -p '{"spec":{"suspend":true}}'
2. write state/building-slot = <inactive>  so the standby pod does not touch the slot
3. extract filtered PBF to XML             osmium cat pota_filtered.osm.pbf -o filtered.osm
4. import into the inactive slot           update_database --db-dir=db/<slot> --meta=no \
                                             --map-compression-method=lz4
5. seed db/<slot>/replicate_id             from the filtered PBF header sequence
6. publish state/ready-slot = <slot>       the standby pod activates on its own
7. verify                                  size, query correctness, active-slot flips
8. old slot retires                        its directory is deleted, space reclaimed
```

Steps 2 and 6 use the existing marker protocol from
`docker/overpass/entrypoint.sh`; do not shortcut it.

## Result (2026-12-03)

Applied to the live system.

```
before   green slot   29 GB
after    blue slot   3.8 GB      (7.6x smaller)
node PVC 264 G used -> 240 G used, 175 G free
import time 92 s (1.26 GB XML -> compressed DB)
```

Files after:

```
nodes.map       3,193,831,424
ways.map          549,814,272
relations.map       9,568,256
nodes.bin          60,850,176
```

Data verified identical to the uncompressed database before retirement:

```
                       compressed (blue)   uncompressed (green, live)
DE bbox (50.9..51.0)   5 relations         5 relations
wide bbox 35..60N      887 total           887 total
                       (2 nodes, 446 ways, 439 relations)
```

The map compression does not surface as lz4 frame magic at a fixed offset;
Overpass uses its own block encoding and pads empty blocks with `0xff`.
Attempting to detect it by scanning for `04224d18` gives a false negative.
The size delta is the reliable signal.

`osm3s.timestamp_osm_base` is still empty. That is **pre-existing**, not a
regression: the import path has never passed `--version=`, so the database has
no recorded data version. Out of scope here; noted because it makes the
`osm_base` field useless for freshness checks.

## Acceptance criteria

- The active slot's database uses lz4 and is materially smaller than 30 GB.
- Total `/srv/overpass-radio/db` usage after the old slot retires is under 10 GB.
- A query against the new slot returns the same results as the old one for a
  known bbox — compare `out count` before and after.
- `db/<slot>/replicate_id` equals the filtered PBF sequence.
- `active-slot` names the new slot and `ready-slot`/`building-slot` are absent.
- The CronJob is suspended, and the reason is recorded here.
- The code change is committed so a later image build makes future rebuilds
  keep the compression.

## Verification

```
# size
kubectl -n overpass-radio exec deploy/overpass-radio-overpass-<slot> -- \
  sh -c 'du -sh /srv/overpass-radio/db/*; ls -l /srv/overpass-radio/db/$(cat /srv/overpass-radio/state/active-slot)/nodes.map'

# compression actually present (lz4 frame magic appears in a populated region)
kubectl -n overpass-radio exec deploy/overpass-radio-overpass-<slot> -- \
  sh -c 'od -An -tx1 -N2097152 /srv/overpass-radio/db/<slot>/nodes.map | tr -d " \n" | grep -c 04224d18'

# correctness
curl -s -G https://overpass.ea7klk.es/api/interpreter --data-urlencode \
  'data=[out:json];nwr["communication:amateur_radio:pota"](50.9,7.0,51.0,7.3);out count;'
```

## Out of scope

- Replacing Overpass with a differently keyed schema (the 1-3 GB option). That is
  a separate decision; this issue only reduces the current engine's footprint.
- Compressing `.bin` files, which was measured to gain nothing here.
- Changing the CronJob schedule.

## Open decisions

- Whether to keep the CronJob suspended permanently once diff-based updating is
  in place. That depends on the enrichment/update design, which is being
  analysed separately. Until then: suspended.
- Whether to also set `--compression-method` once `.bin` becomes a meaningful
  fraction of the database. Currently it is 1% and compression gains nothing.
