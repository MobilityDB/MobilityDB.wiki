# Getting Started with Temporal Point Clouds

Hands-on tutorial for working with MobilityDB's `tpcpatch` type — the temporal extension of [pgPointCloud](https://pgpointcloud.github.io/pointcloud/)'s `pcpatch`. Aimed at someone with a drone LiDAR [LAS](https://www.ogc.org/standards/las) / [LAZ](https://laszip.org/) file (or a photogrammetry [PLY](https://en.wikipedia.org/wiki/PLY_(file_format)) / LAZ from [Pix4D](https://www.pix4d.com/), [RealityCapture](https://www.capturingreality.com/), [Metashape](https://www.agisoft.com/), [OpenDroneMap](https://opendronemap.org/)) in hand who wants to ingest, query, filter, and re-export through [Potree](https://potree.org/) or [PDAL](https://pdal.io/).

> **Two drone workflows, one stack.** The pipeline below describes the LiDAR path. For drone photogrammetry, swap the pcid (XYZ + Intensity → XYZ + RGB) and source format (LAS → PLY / LAZ / COPC); everything else — `tpcpatch` ingest, MobilityDB temporal query, PCL filters, Potree export — is identical. See `contrib/pdal/examples/drone_photogrammetry_ingest.{sql,json}` for the photogrammetry counterpart of step 2.

The depth-first reference for the type system itself is [Generalizing pgPointCloud types in MobilityDB](Generalizing-pgPointCloud-types-in-MobilityDB). This page is task-oriented: it walks you through the working stack end to end without explaining type internals.

## Prerequisites

You need:

* PostgreSQL 17.x with `postgis` and `pointcloud` available (binaries on disk).
* A MobilityDB build configured with `-DPOINTCLOUD=ON` so the generated `mobilitydb.control` declares `requires = 'postgis, pointcloud'` (see the [Building](Building-MobilityDB-and-MEOS) page).
* [PDAL](https://pdal.io/) ≥ 2.6 on `PATH`.
* Optional: [PCL](https://pointclouds.org/) (Point Cloud Library) ≥ 1.12 + `mobilitydb_pcl` (declares `requires = 'pointcloud, mobilitydb'`) if you want SQL-callable filters / registration.

Once binaries are installed, enabling the database is a single `CASCADE`:

```sql
CREATE EXTENSION mobilitydb CASCADE;
-- NOTICE:  installing required extension "postgis"
-- NOTICE:  installing required extension "pointcloud"
CREATE EXTENSION mobilitydb_pcl;     -- optional, for the PCL bridge
CREATE EXTENSION mobilitydb_datagen; -- optional, only needed for the regression test corpus
```

If your build is `-DPOINTCLOUD=OFF`, only PostGIS is pulled in and the temporal pgPointCloud types are absent — there is no separate "lite mode" to switch into at runtime, the choice is at build time.

To verify in five seconds, run the end-to-end demo:

```bash
contrib/demo/end_to_end.sh <yourdb>
```

If every step prints `PASS`, you're set up.

## 1. Register a pcid that matches your sensor

`tpcpatch` carries pgPointCloud `pcpatch` values; every patch is bound to a pcid that defines its dim layout (X/Y/Z, optional Intensity / Classification / Red/Green/Blue, scales, offsets, …). Inspect your LAS / LAZ file:

```bash
pdal info /path/to/drone.laz --schema | jq '.schema.dimensions[] | {name, size, type}'
```

Then register a matching pcid. A starter for the common UAV LAS-1.4 dim set is in [`contrib/pdal/examples/drone_lidar_ingest.sql`](https://github.com/MobilityDB/MobilityDB/blob/master/contrib/pdal/examples/drone_lidar_ingest.sql) — adjust the `<pc:offset>` and `<pc:scale>` to match your file. The `<pc:srid>` should be the EPSG code your scanner wrote (`pdal info --metadata` lists it).

## 2. Ingest one LAS file into a `tpcpatch` row

Before kicking off the real ingest, run the pre-flight script — it catches the common first-flight failure modes (missing extension, missing pcid, wrong column type, etc.) in under a second:

```bash
psql -d <yourdb> -v pcid=500 -v target_table=drone_traj -v target_column=traj -f contrib/pdal/examples/preflight.sql
```

Each check prints PASS on its own line; the script aborts on the first FAIL with an actionable error message and prints the registered pcid's dim list so you can compare it against `pdal info /path/to/your.laz --schema`.

Edit [`contrib/pdal/examples/drone_lidar_ingest.json`](https://github.com/MobilityDB/MobilityDB/blob/master/contrib/pdal/examples/drone_lidar_ingest.json) to point at your `.laz` path and your DB connection. Then:

```bash
PDAL_DRIVER_PATH=$(pwd)/contrib/pdal/build/reader:$(pwd)/contrib/pdal/build/writer \
  pdal pipeline contrib/pdal/examples/drone_lidar_ingest.json
```

The pipeline is `readers.las → filters.assign(time_t = …) → filters.sort → writers.tpcpatch`. One LAS file produces one `tpcpatch` row in `drone_traj`. Verify:

For large scans, set `"compression": "dimensional"` on `writers.tpcpatch` to shrink the SQL `INSERT` payload by roughly 3× over the wire (e.g. 1000 XYZ points: 24026 → 7616 hex chars). On-disk `tpcpatch` storage is normalised to PC_NONE either way, so this only saves PDAL ↔ Postgres transport.


```sql
SELECT id, numInstants(traj), numPoints(traj),
       startTimestamp(traj), endTimestamp(traj),
       extent(traj)
FROM drone_traj;
```

The `extent` column is a `TPCBox` (3D bounding box + time span + pcid).

## 3. Query

The query surface mirrors MobilityDB's other temporal types:

```sql
-- Time-restricted slice
SELECT numInstants(atTime(traj, tstzspan '[2024-04-29 10:00:00+00, 2024-04-29 10:00:30+00]'))
FROM drone_traj;

-- Spatial-temporal restriction (TPCBox-fine: per-point pruning)
SELECT numPoints(atTpcboxFine(traj,
  tpcbox_zt(149000, 168000, 0, 150000, 169000, 200,
    tstzspan '[2024-04-29 10:00:00+00, 2024-04-29 10:01:00+00]', 500, 0)))
FROM drone_traj;

-- Polygon clip (per-point)
SELECT atGeometry(traj, ST_GeomFromText('POLYGON((...))', 31370))
FROM drone_traj;

-- Predicate
SELECT eIntersects(traj, ST_GeomFromText('POLYGON((...))', 31370))
FROM drone_traj;

-- Per-point SRF: emit one row per (timestamp, pcpoint) pair
SELECT t, PC_Get(p, 'X'), PC_Get(p, 'Y'), PC_Get(p, 'Z')
FROM drone_traj, LATERAL points(traj) AS (t timestamptz, p pcpoint)
LIMIT 10;
```

GiST and SP-GiST indexes on `traj` accelerate spatial-temporal predicates:

```sql
CREATE INDEX drone_traj_gist ON drone_traj USING gist(traj);
```

## 4. Filter through PCL (optional)

`contrib/pcl/` ships three SQL-callable PCL filters that operate per-instant. Each picks the PCL point type from the schema's dim set: `PointXYZ` for X/Y/Z, `PointXYZI` for X/Y/Z+Intensity, `PointXYZRGB` for X/Y/Z+RGB.

```sql
-- 5 cm voxel-grid down-sample one instant
SELECT PC_NumPoints(pcpatch_voxel_grid(valueN(traj, 1), 0.05))
FROM drone_traj;

-- Drop statistical outliers (k=50, 1.0×stddev)
SELECT PC_NumPoints(pcpatch_sor(valueN(traj, 1), 50, 1.0))
FROM drone_traj;

-- ICP between two consecutive instants
WITH p AS (
  SELECT pcpatch_icp(valueN(traj, 1), valueN(traj, 2)) AS r
  FROM drone_traj
)
SELECT r[1] AS tx, r[2] AS ty, r[3] AS tz,
       r[4] AS qw, r[5] AS qx, r[6] AS qy, r[7] AS qz,
       r[8] AS fitness
FROM p;
```

To compose ICP into a MobilityDB pose:

```sql
SELECT pose_make_3d(r[1], r[2], r[3], r[4], r[5], r[6], r[7], 31370)
FROM (SELECT pcpatch_icp(...) AS r FROM ...) p;
```

### 4b. QC the ingest with `tdensity`

```sql
-- Per-instant density (points per square unit of the per-patch bbox).
-- A sudden drop flags a patchy reconstruction or sensor dropout.
SELECT tdensity(traj) FROM drone_traj WHERE id = 42;
-- {120.5@2024-04-29 10:00:00+00, 118.7@2024-04-29 10:00:01+00, ...}
```

`tnpoints` and `tdensity` walk every instant of every tpcpatch row in the aggregate, so they compose with `GROUP BY` (e.g. one density tfloat per flight, or one per administrative district) and with `atGeometry` (density only inside a bridge-deck or road-corridor polygon).

### 4a. Photogrammetry-specific use cases

Once a survey is in `tpcpatch`, repeat-survey change detection becomes a one-query operation. Two drone flights over the same site, weeks apart, both ingested as separate `tpcpatch` rows:

```sql
-- Rigid alignment between this month's survey and last month's,
-- restricted to the bridge-deck polygon. Returns the transform that
-- best maps survey_2 onto survey_1; large translations or non-trivial
-- rotation flags structural settlement.
SELECT pcpatch_icp(
  valueN(atGeometry(s1.cloud, ST_GeomFromText('POLYGON((...))', 31370)), 1),
  valueN(atGeometry(s2.cloud, ST_GeomFromText('POLYGON((...))', 31370)), 1),
  100, 0.5
)
FROM drone_photo_surveys s1, drone_photo_surveys s2
WHERE s1.site_name = 'Pont-de-Marchovelette'
  AND s2.site_name = 'Pont-de-Marchovelette'
  AND s1.survey_date = '2024-03-15'
  AND s2.survey_date = '2024-04-29';
```

For non-planar / vegetated surfaces (e.g. road-corridor surveys with surrounding tree canopy) prefer `pcpatch_gicp` over `pcpatch_icp` — the Mahalanobis cost over per-point local covariances is markedly more robust on those scenes.

## 5. Export to Potree / FastPoints

Two export templates ship side-by-side:

- **Real-time sliding-window** — for digital-twin / immersive-rendering use cases that visualize the most recent `[t-W, t]` of incoming data. Use [`contrib/pdal/examples/potree_export.json`](https://github.com/MobilityDB/MobilityDB/blob/master/contrib/pdal/examples/potree_export.json) (architecture in [`potree_export.md`](https://github.com/MobilityDB/MobilityDB/blob/master/contrib/pdal/examples/potree_export.md)).
- **Longitudinal / heritage** — for repeat-survey heritage or archaeology workflows that publish one static [Potree](https://potree.org/) site per scan campaign. Use [`contrib/pdal/examples/panorama_export.json`](https://github.com/MobilityDB/MobilityDB/blob/master/contrib/pdal/examples/panorama_export.json) (architecture in [`panorama_export.md`](https://github.com/MobilityDB/MobilityDB/blob/master/contrib/pdal/examples/panorama_export.md)).

Both pipelines run a SQL query that emits per-instant `(timestamp, pcpatch, pcid)` rows, decode through `readers.tpcpatch`, and emit a LAS 1.4 file ready for `PotreeConverter`:

```bash
PotreeConverter /tmp/window.las -o /var/www/potree/<scene_id> --overwrite
```

## 6. End-to-end demo

[`contrib/demo/end_to_end.sh`](https://github.com/MobilityDB/MobilityDB/blob/master/contrib/demo/end_to_end.sh) is the ground truth: a single shell script that exercises every layer (registration → ingest → query → PCL filter → ICP → PDAL export). It prints `PASS` per step and aborts on first `FAIL`. Use it both as a smoke test after a fresh build and as a recipe to copy from when wiring your own workflow.

## 7. Sizing and post-ingest maintenance

After a multi-million-point ingest, two operational questions matter:

### How big will `drone_traj` get?

Per-point on-disk footprint depends on the pcid's dim list. For the LiDAR template (pcid 500 — XYZ int32 + Intensity uint16 + Classification uint8): **15 bytes per point + alignment**, i.e. ~16 B/pt of point data. Per-pcpatch overhead is ~100 bytes (SERIALIZED_PATCH header + per-dim stats). Per-instant `tpcpatch` wrapper is another ~32 bytes.

The dominant term depends on how many points per timestamp. **Microsecond-unique GpsTime** (the LAS default) gives 1 point per instant — at that ratio the ~130 B/instant overhead dwarfs the 16 B point data. **Bucket time** with `filters.assign 'time_t = (GpsTime / 0.1)::bigint * 100000'` (100 ms buckets) before `writers.tpcpatch` and the overhead drops by ~10000×; a 100 ms bucket holds ~10000 points at typical UAV scan rates so per-instant overhead becomes ~13 ppb.

Quick formula for a survey of `N_pts` points with `B` average points per bucket:

| Component | Bytes |
|---|---|
| Point data (LiDAR pcid) | `16 × N_pts` |
| Pcpatch overhead | `~100 × (N_pts / B)` |
| Tpcpatch instant wrapper | `~32 × (N_pts / B)` |

Inspect actual table size:

```sql
SELECT pg_size_pretty(pg_total_relation_size('drone_traj'));
SELECT id, numInstants(traj), numPoints(traj),
       pg_size_pretty(pg_column_size(traj)::bigint) AS row_size
FROM drone_traj ORDER BY id;
```

For a 100M-point flight bucketed to 100 ms (~10000 pts/instant): point data ≈ 1.6 GB, instant overhead ≈ 1.3 MB. Without bucketing the same flight balloons by 100 GB+ of overhead alone.

### Maintenance after ingest

```sql
VACUUM ANALYZE drone_traj;
CREATE INDEX IF NOT EXISTS drone_traj_gist ON drone_traj USING gist(traj);
```

`ANALYZE` is what teaches the planner the row-count and tpcbox distribution so spatial-temporal predicates pick the GiST scan over a sequential scan. Run it after every bulk ingest. The GiST index is recommended for any table with >100 rows that you intend to query by polygon clip or time window.

For very large tables (>10 M rows of `tpcpatch`), the `mobilitydb_index.tpcbox_fanout` GUC tunes the GiST page-fill factor — leave at default unless profiling shows a hot spot.

## Where to go next

* [Generalizing pgPointCloud types in MobilityDB](Generalizing-pgPointCloud-types-in-MobilityDB) — type system internals, why the chosen design, the `tpcbox`-vs-`stbox` decision.
* [MobilityDB and Potree: Brussels Collaborations](MobilityDB-and-Potree-Brussels-Collaborations) — connection points to FARI CAVE and LISA / PANORAMA.
* [Design note — should `tpcbox` collapse into `stbox + pcid`?](Design-note-stbox-vs-tpcbox) — why `tpcbox` is a separate type.
* [`contrib/pcl/test/regression.sql`](https://github.com/MobilityDB/MobilityDB/blob/master/contrib/pcl/test/regression.sql) — 12-case fixture covering every PCL filter on every supported dim set, plus normal-recovery on a planar grid.

If you hit something that's not covered here, the bug is in this page — please open an issue.
