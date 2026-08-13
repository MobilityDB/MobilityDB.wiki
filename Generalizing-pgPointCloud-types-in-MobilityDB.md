# Generalizing pgPointCloud types in MobilityDB

This page is for MobilityDB users who want to understand how MobilityDB handles **drone LiDAR and photogrammetric point clouds** — without first having to read the [pgPointCloud](https://pgpointcloud.github.io/pointcloud/) documentation. The idea is simple: every concept maps onto something you already know from `tgeompoint` / `geomset` / `stbox`.

A separate "For contributors" section at the bottom captures the implementation hazards — skip it on first read.

## TL;DR for MobilityDB users

If you already know `tgeompoint`, the mental model is one substitution:

> An instant of `tgeompoint` is **one** sensor reading at a timestamp. An instant of `tpcpatch` is **a whole batch** (a "patch") of sensor readings at a timestamp.

A drone scanner emits ~100 000 points per second. Storing each as its own `tgeompoint` instant works mathematically but explodes the per-instant overhead. `tpcpatch` keeps every point but groups them into per-timestamp clusters that pgPointCloud already knows how to compress.

## A 30-second crash course on point clouds

A **point cloud** is a set of (X, Y, Z) measurements with optional attributes per point — Intensity (laser return strength), GpsTime, Classification (ground / building / vegetation), Red/Green/Blue. Drone scanners produce them in the millions per minute.

Two file formats matter for typical drone-survey workflows:

- [**LAS**](https://www.ogc.org/standards/las) / [**LAZ**](https://laszip.org/) — what UAV laser scanners emit directly. Compact binary with a fixed dim layout.
- [**PLY**](https://en.wikipedia.org/wiki/PLY_(file_format)) / [**COPC**](https://copc.io/) — what photogrammetry tools ([Pix4D](https://www.pix4d.com/), [RealityCapture](https://www.capturingreality.com/), [Metashape](https://www.agisoft.com/), [OpenDroneMap](https://opendronemap.org/)) emit after [Structure-from-Motion / Multi-View Stereo](https://en.wikipedia.org/wiki/Structure_from_motion). Same XYZ + color, different container.

[**pgPointCloud**](https://pgpointcloud.github.io/pointcloud/) is the PostgreSQL extension that stores point clouds as native types. **MobilityDB lifts those types into the temporal world** the same way it lifts [PostGIS](https://postgis.net/) geometries into `tgeompoint`.

Two ecosystem libraries also matter, both bridged by MobilityDB's `contrib/` add-ons described later on this page:

- [**PDAL**](https://pdal.io/) (Point Data Abstraction Library) — a point-cloud ETL framework. Pipelines are described as JSON: a `reader` (e.g. `readers.las` to open a LAS file) feeds zero or more `filters` (e.g. `filters.assign` to derive a new dim), feeds a `writer` (e.g. `writers.las`, `writers.text`, or `writers.tpcpatch`). MobilityDB ships native `readers.tpcpatch` / `writers.tpcpatch` PDAL plugins under `contrib/pdal/`.
- [**PCL**](https://pointclouds.org/) (Point Cloud Library) — a C++ library of 3D-geometry algorithms. The ones relevant to MobilityDB: **registration** (compute the rigid transform that best aligns two overlapping point clouds — used for repeat-survey change detection), **filtering** (down-sampling via a regular voxel grid; statistical-outlier removal), **feature extraction** (per-point surface normals + curvature, the input to Poisson mesh reconstruction and shading). MobilityDB ships SQL bindings to those algorithms under `contrib/pcl/` as the optional `mobilitydb_pcl` extension.

## The mapping you already know

| PostGIS / pgPointCloud | MobilityDB set | MobilityDB temporal |
|---|---|---|
| `geometry` | `geomset` | `tgeompoint` |
| `pcpoint` (one point with named dims) | `pcpointset` | `tpcpoint` |
| `pcpatch` (a cluster of pcpoints) | `pcpatchset` | `tpcpatch` |

**`pcpoint`** ↔ a `geometry(Point)` that also carries Intensity / Classification / GpsTime / etc. dims.
**`pcpatch`** ↔ a `geometry(MultiPoint)` whose points all share the same dim layout.
**`tpcpoint`** ↔ a `tgeompoint` where each instant carries Intensity / GpsTime in addition to X/Y/Z.
**`tpcpatch`** ↔ a `tgeompoint`-shape value where each instant is a whole patch instead of a single point.

The bounding box for both temporal types is **`TPCBox`**: 3D + time bbox plus a `pcid`. Treat it like `stbox` plus the schema id.

### What is a `pcid`?

A pcid is a **schema id** — an integer that identifies the dim layout of every `pcpoint` / `pcpatch` value. It plays the same role for point clouds that **SRID** plays for geometry: it pins the value to a known interpretation (which dims are X / Y / Z / Intensity / RGB / …, in what byte order, with what scale and offset). Schemas are registered in the `pointcloud_formats` table; see [`contrib/pdal/examples/drone_lidar_ingest.sql`](https://github.com/MobilityDB/MobilityDB/blob/master/contrib/pdal/examples/drone_lidar_ingest.sql) and [`drone_photogrammetry_ingest.sql`](https://github.com/MobilityDB/MobilityDB/blob/master/contrib/pdal/examples/drone_photogrammetry_ingest.sql) for ready-to-edit templates.

A `tpcpatch` whose pcid is 500 (the LiDAR template) carries different dims from one whose pcid is 700 (the photogrammetry template). Mixing pcids in a single `tpcpatch` is rejected at construction.

## A worked example

```sql
DROP TABLE IF EXISTS Pings;
CREATE TABLE Pings(VehicleID int, P pcpoint, T timestamptz);
INSERT INTO Pings
SELECT 1,
       PC_MakePoint(1, ARRAY[x, y, z, intensity]),
       '2026-01-01 08:00:00+00' + (gs - 1) * interval '0.1 second'
FROM   generate_series(1, 100) gs,
       LATERAL (SELECT 4.35 + random()*0.01 x, 50.85 + random()*0.01 y,
                       random()*100 z, random()*255 intensity) c;

DROP TABLE IF EXISTS Patches;
CREATE TABLE Patches(VehicleID int, Patch pcpatch, T timestamptz);
INSERT INTO Patches
SELECT VehicleID, PC_Patch(P), date_trunc('second', T)
FROM   Pings GROUP BY VehicleID, date_trunc('second', T);

DROP TABLE IF EXISTS Trajectories;
CREATE TABLE Trajectories(VehicleID int, Traj tpcpatch);
INSERT INTO Trajectories
SELECT VehicleID, tpcpatchSeq(array_agg(tpcpatch(Patch, T) ORDER BY T))
FROM   Patches GROUP BY VehicleID;
```

Reading this top-to-bottom: 100 individual `pcpoint` measurements (one every 100 ms) → grouped by second into `pcpatch` clusters → lifted into one `tpcpatch` per vehicle. The shape of the lift is exactly the same as moving from `geometry(Point)` to `tgeompointSeq(array_agg(...))`.

For a tutorial that walks from a real drone `.laz` file through to a [Potree](https://potree.org/) export, see [Getting Started with Temporal Point Clouds](Getting-Started-with-Temporal-Point-Clouds).

## Bounding box and indexing

Every `tpcpoint` and `tpcpatch` carries a `TPCBox` (3 axes + time span + pcid) computed at construction. The bbox-level operator surface is the one you know from `stbox`:

- topological: `&&`, `@>`, `<@`, `~=`, `-|-`
- directional on X/Y/Z/time: `<<`, `>>`, `<<|`, `|>>`, etc.
- KNN: `|=|`

Patch-level filtering — drop entire instants whose patch bbox does not overlap a target bbox — is `atTpcbox` / `minusTpcbox`. The bbox short-circuits cross-`pcid` comparisons (a tpcbox with pcid 500 never overlaps one with pcid 700), so opclass operators skip noise immediately.

```sql
SELECT a.Traj <@ TPCBox 'TPCBOX X(4.35, 4.36) Y(50.85, 50.86)'
FROM   Trajectories a;
```

GiST + SP-GiST + B-tree + hash opclasses ship for both the base types (pcpoint / pcpatch / pcpointset / pcpatchset) and the temporal types (tpcpoint / tpcpatch / tpcbox).

## Operating on the points inside a patch

A `tpcpatch` carries a *cluster* of points at every instant. The interesting operations don't operate on the patch as a whole — they operate on the points *inside* the patch, per instant.

```sql
-- Restrict each instant's patch to points inside a TPCBox (per-point — different
-- from atTpcbox which prunes by the patch-level bbox).
SELECT atTpcboxFine(Traj, TPCBox 'TPCBOX X(4.350, 4.355) Y(50.850, 50.855) T(...)')
FROM   Trajectories;

-- Restrict each instant's patch to points inside a polygon
SELECT atGeometry(Traj, ST_GeomFromText('POLYGON((4.35 50.85, ...))', 4326))
FROM   Trajectories;

-- Per-instant predicate: did any point in the patch intersect the geometry?
SELECT eIntersects(Traj, ST_GeomFromText('POINT(4.352 50.851)', 4326))
FROM   Trajectories;

-- Native C SRF: every individual point as one row, with its instant timestamp
SELECT (points(Traj)).point, (points(Traj)).t
FROM   Trajectories WHERE VehicleID = 1
LIMIT 5;
```

Patch-level analogues to `tgeompoint`'s `atGeometry`, but with the granularity of "drop the points outside the polygon, keep the rest" rather than "drop the whole instant if it does not overlap". `points(tpcpatch)` is roughly **10× faster** than the pure-SQL `PC_Explode` wrapper it replaces.

## Sets: `pcpointset` and `pcpatchset`

Plug into MobilityDB's set vocabulary the same way `geomset` does. Same-pcid uniformity is enforced at construction.

```sql
SELECT set(array_agg(P)) FROM Pings;
-- pcpointset('{(1, [4.351, 50.853, ...]), (1, [4.352, 50.853, ...]), ...}')

SELECT cardinality(s), pcid(s)
FROM   (SELECT set(array_agg(P)) AS s FROM Pings) sub;
-- 100 | 1
```

## Aggregations

You get the standard MobilityDB temporal aggregates plus two `tpcpatch`-specific ones:

- `extent(tpcpoint | tpcpatch | tpcbox) → tpcbox` — total bounding box.
- `tcount(tpcpoint | tpcpatch) → tint` — running patch count at each timestamp.
- `wcount(tpcpoint | tpcpatch, interval) → tint` — windowed variant.
- `merge(tpcpoint | tpcpatch) → tpcpoint | tpcpatch` — combine instants across rows.
- `appendInstant(tpcpoint | tpcpatch) → tpcpoint | tpcpatch` — streaming construction.
- **`tnpoints(tpcpatch) → tint`** — running sum of per-instant `numPoints`. Distinct from `tcount(tpcpatch)`, which counts *patches* (always 1 per instant). `tnpoints` answers "how many points were in the cloud at time *t*".
- **`tdensity(tpcpatch) → tfloat`** — per-instant `numPoints / xy-bbox-area`. 1-point or co-linear patches yield `+Infinity` for that instant; filter with `isfinite()` if needed. A 4-point patch in a 10 × 10 m box returns 0.04 pts/m²; a 9-point patch in the same box returns 0.09 pts/m². The QC primitive for repeat-survey dashboards.

A pure-SQL density over the survey-global bounding box (rather than per-patch) is `tnpoints(traj) / ST_Area(extent(traj)::stbox::geometry)`.

## Optional companion bridges

MobilityDB ships two add-ons under `contrib/` that reach the rest of the point-cloud ecosystem:

### `contrib/pdal/` — `readers.tpcpatch` / `writers.tpcpatch`

Native PDAL plugins that read and write `tpcpatch` directly. The reader emits a PDAL `PointView` (which `writers.las`, `writers.copc`, etc. accept) with all schema dims plus a `time_t` column. The writer is a PDAL `Streamable` stage: it encodes one timestamp-bucket of points at a time as they arrive, so a `readers.las → writers.tpcpatch` pipeline ingests multi-GB drone LAS files without holding the full point cloud in memory.

Writer options worth knowing:

- `mode` — `insert` (default) / `update` / `append` (concatenate to an existing row via `merge()` for multi-flight surveys) / `upsert`.
- `time_dim` + `time_format` — read LAS `GpsTime` directly with `time_format=gps_adjusted` (handles the GPS-Unix epoch shift + leap seconds in C) instead of writing a `filters.assign` stage.
- `compression` — `none` / `dimensional` / `laz`. `dimensional` shrinks libpq transport by ~3×; on-disk storage normalises to PC_NONE either way.
- `flush_threshold` — bounded patch queue for `mode=append`/`upsert` (default 1024).

Build, examples, and the full option matrix: [`contrib/pdal/README.md`](https://github.com/MobilityDB/MobilityDB/blob/master/contrib/pdal/README.md). Reader + writer apply scale/offset symmetrically so PDAL always sees semantic units (metres, degrees, …) regardless of int32 storage.

### `contrib/pcl/` — `mobilitydb_pcl` PG extension

PCL algorithms exposed as SQL functions. Schema-aware point-type dispatch: X/Y/Z-only schemas use `pcl::PointXYZ`, X/Y/Z+Intensity uses `pcl::PointXYZI`, X/Y/Z+RGB uses `pcl::PointXYZRGB`.

| Function | Does what |
|---|---|
| `pcpatch_to_pcd(pcpatch) → bytea` / `pcpatch_from_pcd(bytea, pcid) → pcpatch` | Round-trip through PCL's PCD wire format. Bit-exact. |
| `pcpatch_voxel_grid(pcpatch, leaf double) → pcpatch` | VoxelGrid down-sampling. Preserves Intensity / RGB by averaging within each voxel. |
| `pcpatch_sor(pcpatch, k integer, stddev_mul double) → pcpatch` | StatisticalOutlierRemoval — drop points whose mean k-NN distance falls outside (mean ± stddev_mul × stddev). |
| `pcpatch_icp(source, target, max_iter, max_corr) → double[]` | IterativeClosestPoint rigid registration. Returns `[tx, ty, tz, qw, qx, qy, qz, fitness]`, ready for `pose_make_3d`. |
| `pcpatch_gicp(source, target, max_iter, max_corr) → double[]` | GeneralizedICP — Mahalanobis cost over per-point local covariances. Markedly more robust than vanilla ICP on non-planar / vegetated surfaces (road-corridor, photogrammetric heritage facades). |
| `pcpatch_normals(pcpatch, k integer DEFAULT 10) → double[]` | Per-point surface normal + curvature from k nearest neighbours. Returns `[nx_0, ny_0, nz_0, curv_0, …]`. Drives oriented-surface change detection and Potree `--normal` shading export. |

The 12-case checked-in regression suite is at [`contrib/pcl/test/regression.sql`](https://github.com/MobilityDB/MobilityDB/blob/master/contrib/pcl/test/regression.sql).

## End-to-end drone workflows: LiDAR and photogrammetry

Two ingest templates ship side-by-side. Everything past `writers.tpcpatch` (GiST/SP-GiST index, `atGeometry` clipping, PCL filters, ICP/GICP for repeat-survey change detection, Potree export) is identical between them:

| Workflow | pcid template | Source | Pipeline |
|---|---|---|---|
| **Drone LiDAR** (UAV laser scanner) | `drone_lidar_ingest.sql` — pcid 500, X/Y/Z + Intensity + Classification (WGS84 1e-7 deg X/Y, 1 mm Z, ASPRS codes) | `.las` / `.laz` from the scanner toolchain | `drone_lidar_ingest.json` — `readers.las` → `filters.assign` (`time_t` from `GpsTime`) → `filters.sort` → `writers.tpcpatch` |
| **Drone photogrammetry** (Pix4D, RealityCapture, Metashape, OpenDroneMap) | `drone_photogrammetry_ingest.sql` — pcid 700, X/Y/Z + R/G/B (mm-scale int32 + uint16 RGB; example uses Lambert 72 EPSG:31370 for Belgian sites — adapt the SRID/offsets to your project area) | `.las` / `.laz` / `.copc` / `.ply` from the SfM/MVS export | `drone_photogrammetry_ingest.json` |

The repeat-survey use case (heritage facade settlement, road-corridor change detection over time) reduces to a one-query `pcpatch_icp` or `pcpatch_gicp` between two surveys clipped to a polygon mask. GICP is the right default for vegetated or otherwise non-planar corridor scans.

A first-flight pre-check script lives at [`contrib/pdal/examples/preflight.sql`](https://github.com/MobilityDB/MobilityDB/blob/master/contrib/pdal/examples/preflight.sql) — run it before a real ingest to validate extension prerequisites, pcid registration, target table, and index presence.

## Binary representation and portability

`asBinary` / `tpcpointFromBinary` / `tpcpatchFromBinary` — and likewise `asMFJSON` — embed the schema XML inline so a `tpcpoint` / `tpcpatch` blob is portable across PostgreSQL clusters that don't share a `pointcloud_formats` registry. Round-tripping through WKB does not depend on the source cluster's `pcid`.

## Build and runtime requirements

- pgPointCloud must be installed (for the runtime SQL types and the `pointcloud_formats` registry). MobilityDB does not ship pgPointCloud's PG extension itself — only the in-memory `libpc.a` it links against.
- MobilityDB build needs `-DPOINTCLOUD=ON` (off by default). The flag triggers the `pointcloud-pg/` subtree build, pulls the temporal point-cloud SQL into the extension script, and extends the generated `mobilitydb.control`'s `requires =` clause to `'postgis, pointcloud'`. With the flag on, `CREATE EXTENSION mobilitydb CASCADE` resolves both companion extensions in one step.
- Standalone MEOS builds (`-DMEOS=ON`) link the same `libpc.a` but run with the schema-resolution hook disabled — schema-aware code paths fall back to schemaless behaviour.

The full extension dependency tree (including the optional `mobilitydb_pcl`, `pointcloud_postgis`, `h3_postgis` companions) is in [Building MobilityDB and MEOS — Build flags and the extension dependency tree](Building-MobilityDB-and-MEOS#build-flags-and-the-extension-dependency-tree).

## Where to go next

Users:

- [Getting Started with Temporal Point Clouds](Getting-Started-with-Temporal-Point-Clouds) — hands-on tutorial: drone `.laz` → `tpcpatch` → query → PCL filter → Potree export.
- [MobilityDB and Potree: Brussels Collaborations](MobilityDB-and-Potree-Brussels-Collaborations) — connection points to FARI CAVE and LISA / PANORAMA.
- Full reference: the **Temporal Point Clouds** chapter of the [MobilityDB manual](https://mobilitydb.github.io/MobilityDB/master/) (drill into the chapter list from the index). API reference: the [Doxygen index](https://mobilitydb.github.io/MobilityDB/master-dev/), groups `mobilitydb_pointcloud_*`.
- pgPointCloud upstream documentation: <https://pgpointcloud.github.io/pointcloud/>.
- Companion design pages: [Generalizing PostgreSQL JSON types in MobilityDB](Generalizing-PostgreSQL-JSON-types-in-MobilityDB), [Generalizing h3-pg types in MobilityDB](Generalizing-h3-pg-types-in-MobilityDB).

Contributors who want the implementation story:

- [Design note — should `tpcbox` collapse into `stbox + pcid`?](Design-note-stbox-vs-tpcbox)
- The "For contributors" section below.

---

## For contributors: implementation notes

This section captures the integration hazards that surfaced while wiring pgPointCloud into MobilityDB. **Skip on first read** — none of it is required to use the types.

### 1. Source import — git subtree, not `find_library`

pgPointCloud is brought in as a **git subtree at `pointcloud-pg/`** (pinned to v1.2.5 by `pointcloud-pg/POINTCLOUD_REVISION`); MEOS links the resulting `libpc.a` statically.

Why not the classic CMake `find_library` / system-package approach:

- **Self-contained.** Mirrors how MobilityDB vendors H3 (`h3-pg/`) and how it carries `postgis/` and `postgres/` subtrees. Avoids the runtime shared-library version-skew that a system `find_library` invites.
- **Easier upstream tracking.** A `git subtree pull` cleanly bumps to a new pgPointCloud release. A manually-curated subset would diverge as soon as upstream refactored anything.
- **Cost is bearable.** pgPointCloud's `pgsql/` directory rides along but is just gated out of the MEOS build.

The trade-off is that the user has to build the subtree first (no system-package shortcut). On the upside, no skew between what was tested and what runs.

### 2. The serialize / deserialize gap — `pgsql_compat` shim

`pc_api.h` + `libpc.a` is *not* sufficient on its own (the PostGIS / `liblwgeom` analogy fails here): **`pc_point_serialize` / `pc_patch_(de)serialize` live only in pgPointCloud's PG extension `.so`, not in `libpc.a`**.

The fix is a transitional shim at `meos/{include,src}/pointcloud/pgsql_compat.{h,c}` that vendors just those four functions verbatim from pgPointCloud's `pgsql/`. The shim is gated by a CMake `check_c_source_compiles` probe: when upstream pgPointCloud moves the (de)serialize helpers to `lib/` and we bump the subtree, `PC_API_HAS_SERIALIZE=1` flips and the shim self-empties via `#if`. Zero call-site churn at deletion. (An upstream patch to that effect is in progress.)

### 3. The struct-tail padding bug

`pc_point_serialize` allocates with `palloc` (not `palloc0`), leaving **uninitialized padding bytes in the varlena tail of `SERIALIZED_POINT`**. A naive byte-wise `pcpoint_cmp` / `pcpoint_hash` is therefore non-deterministic: two identical `PC_MakePoint` calls produce different bytes, and `Set` deduplication doesn't work.

The fix uses a shadow struct mirroring `SERIALIZED_POINT` but with `__attribute__((packed))` to compute the *real* payload size; comparison and hashing operate on a trimmed window that excludes the trailing padding. This can't be papered over by zeroing on construction (we don't own pgPointCloud's allocator path), so the comparator has to be padding-aware on every call.

### 4. The `pc_set_handlers` crash — ELF dual-load

Both `libMobilityDB-1.4.so` and pgPointCloud's `pointcloud-1.2.so` statically link `libpc.a`, which carries six uninitialized function-pointer slots (allocator, error / warning handlers, etc.). **ELF global symbol interposition means only one copy "wins"** for those globals. If MobilityDB's copy wins but never calls `pc_set_handlers()`, the first libpc code path that dispatches through those null pointers segfaults the backend.

The fix: MobilityDB's `mobilitydb_init` calls `pc_set_handlers()` with PG's `palloc` / `ereport` family unconditionally on extension load. Defensive but cheap, and it makes the dual-load arrangement provably safe regardless of which copy ELF resolved first.

### 5. Symbol collision — renaming

A naive naming choice for MEOS-side helpers — `pcpoint_in`, `pcpoint_out`, `pcpoint_pcid` — collides with the names pgPointCloud itself uses for its own PG V1 SQL wrappers. Predictably, **ELF interposition routes the calls to the wrong implementation, with production segfaults**.

The fix is a renaming pass: every MEOS entry point that touches pgPointCloud values is `meos_pc_*` or `pcpoint_hex_*` / `pcpoint_get_*` to make collision impossible. `nm libMobilityDB-1.4.so | grep meos_pc_` is part of the verification battery — it confirms every entry point we depend on resolves out of the linked `libpc.a`.

### 6. Schema cache — heap scan, not SPI

Schema lookup needs to query `pointcloud_formats` to resolve a `pcid` → schema XML. The straightforward path — an SPI query — **hits subtle executor-context interaction issues in PG 17**: SPI calls inside type-input functions don't always have a usable executor frame.

`SPI_connect_ext(SPI_OPT_NONATOMIC)` works but is heavyweight and itself has edge cases on patch deserialization. The chosen approach is a **direct heap scan** via `table_open` + `systable_beginscan` against `pointcloud_formats`, which mirrors MobilityDB's own `opcache` lookups and bypasses SPI entirely. The cache lives in `TopMemoryContext` and is populated lazily.

### 7. TPCBox + the schema-resolution hook

`TPCBox` is the bounding box for `tpcpoint` / `tpcpatch` — three coordinate axes plus a time span plus a `pcid`. One constraint deserves spelling out: **MEOS has no SPI / catalog access**, yet bounding-box construction during `TInstant` insertion needs schema information (to know which dimensions are X / Y / Z).

The solution is a function-pointer hook installed by the PG extension's `mobilitydb_init`:

```c
/* MEOS side — declares the slot */
typedef PCSCHEMA *(*meos_pc_schema_fn_t)(uint32_t pcid);
extern meos_pc_schema_fn_t meos_pc_schema_fn;

/* PG-extension side — installs the implementation at module load */
void
_PG_init(void)
{
    meos_pc_schema_fn = mobilitydb_pc_schema;  /* heap-scan lookup */
    pc_set_handlers(...);
}
```

MEOS-layer code calls `meos_pc_schema_fn(pcid)` and either gets back a schema or `NULL`. Clean separation of concerns and zero coupling between MEOS and PG catalogs.

The full pgPointCloud addition is **equally available in standalone MEOS and in the PG extension** — only the *source* of the pcid → schema mapping differs. Standalone MEOS programs reach the same schema-aware code paths by either:

- installing their own `meos_pc_schema_fn` that knows where to find the schema (a libpq query against a remote PostgreSQL, a static file, an in-memory registry built up at startup), or
- pre-populating the cache directly via `meos_pc_schema_register(pcid, PCSCHEMA*)` / `meos_pc_schema_register_xml(pcid, schema, xml)` — both exposed in `meos_pointcloud.h`.

Working standalone-MEOS examples ship under [`meos/examples/`](https://github.com/MobilityDB/MobilityDB/tree/master/meos/examples): `tpc_wkb_roundtrip.c` exercises the WKB serialization paths and `tpcbox_rtree.c` builds a TPCBox-keyed R-tree against a local schema cache. Both compile against `-DMEOS=ON` builds and run without any PostgreSQL backend.

### 8. Hardening

The `meos/src/pointcloud/pgsql_compat.c` shim (the four (de)serialize functions vendored from pgPointCloud's `pgsql/`) is exercised by `meos/test/pointcloud_valgrind.c`: 64 iterations × 100-point patches × {PC_NONE, PC_DIMENSIONAL[, PC_LAZPERF]} round-trips, valgrind-clean (123,744 allocs / 123,744 frees, zero errors, zero leaks). Per-instant operator coverage (`atTpcboxFine`, `atGeometry`, `eIntersects`, `points` SRF) is table-driven over the full `tbl_tpcpatch` corpus from `mobilitydb_datagen` in `mobilitydb/test/pointcloud/queries/430_tpcpatch_tbl.test.sql`.
