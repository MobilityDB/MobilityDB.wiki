# Generalizing pgPointCloud types in MobilityDB

This page is a detailed account of how [pgPointCloud](https://pgpointcloud.github.io/pointcloud/) — the PostgreSQL extension for storing LiDAR / sensor point clouds — was generalized into MobilityDB's set and temporal vocabulary. It documents both the user-visible API (the new `pcpointset` / `pcpatchset` and `tpcpoint` / `tpcpatch` types) and the implementation work that landed in [PR #818](https://github.com/MobilityDB/MobilityDB/pull/818) — including a number of low-level integration hazards that only surfaced during actual implementation and required non-trivial engineering to resolve cleanly.

The intent is to be useful to two audiences: a user reading the API surface for the first time, and a future contributor wanting to understand the design choices and the gotchas behind them.

## The analogy

The lift mirrors the way PostGIS' types extend into MobilityDB:

| PostGIS / pgPointCloud | MobilityDB set | MobilityDB temporal |
|---|---|---|
| `geometry` (LWGEOM) | `geomset` | `tgeompoint` |
| `pcpoint` (multi-dimensional measurement) | `pcpointset` | `tpcpoint` |
| `pcpatch` (compressed cluster of measurements) | `pcpatchset` | `tpcpatch` |

The bounding box for both temporal point-cloud types is **`TPCBox`**: a 3D + time bbox carrying a `pcid` so opclass operators short-circuit cross-schema comparisons.

## What pgPointCloud provides, and what we lift

pgPointCloud has two base types:

* **`pcpoint`** — a single point belonging to a *schema* (a `pcid` registered in `pointcloud_formats`). The schema declares dimensions (e.g. X, Y, Z, Intensity, GpsTime, ReturnNumber) and their types; a `pcpoint` value is an opaque blob whose layout is dictated by the schema.
* **`pcpatch`** — a compressed cluster of `pcpoint` values, all sharing one schema. Patches are the storage workhorse for billions of points; pgPointCloud handles LAZ / dimensional compression internally.

What we generalize into MobilityDB's vocabulary:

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

## Implementation deep-dive

### 1. Source import — git subtree, not `find_library`

pgPointCloud is brought in as a **git subtree at `pointcloud-pg/`** (pinned to v1.2.5 by `pointcloud-pg/POINTCLOUD_REVISION`); MEOS links the resulting `libpc.a` statically.

Why this rather than the classic CMake `find_library` / system-package approach:

* **Self-contained.** Mirrors how MobilityDB vendors H3 (`h3-pg/`) and how it carries `postgis/` and `postgres/` subtrees. Avoids the runtime shared-library version-skew that a system `find_library` invites.
* **Easier upstream tracking.** A `git subtree pull` cleanly bumps to a new pgPointCloud release. A manually-curated subset would diverge as soon as upstream refactored anything.
* **Cost is bearable.** pgPointCloud's `pgsql/` directory rides along but is just gated out of the MEOS build.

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

MEOS-layer code calls `meos_pc_schema_fn(pcid)` and either gets back a schema or `NULL` (in which case it can fail gracefully or fall back to a less-rich path). Standalone MEOS callers (no PG context) never install the hook; they just don't get the schema-aware code paths. Clean separation of concerns and zero coupling between MEOS and PG catalogs.

### 8. tpcpatch and the per-point operators

`tpcpatch` — temporal lifting of `pcpatch` — is the dominant storage form in real LiDAR workloads (a single hour of LAS data is millions of points but only thousands of patches), so the per-patch operators receive as much attention as the per-point ones.

`tpcpatch` carries a *cluster* of points at every instant. The interesting operations don't operate on the patch as a whole — they operate on the points *inside* the patch, per instant. A C-side decompose primitive `pcpatch_filter_per_point` walks every instant via pgPointCloud's in-memory API (no SQL `PC_Explode` round-trip), and four functions sit on top of it:

```sql
-- Restrict each instant's patch to points inside a TPCBox (per-point — different
-- from atTpcbox which prunes by the patch-level bbox).
SELECT atTpcboxFine(Traj, TPCBox 'TPCBOX X(4.350, 4.355) Y(50.850, 50.855) T(...)')
FROM   Trajectories;

-- Restrict each instant's patch to points inside a geometry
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

`points(tpcpatch)` is roughly **10× faster** than the pure-SQL `PC_Explode` wrapper it replaces — staying in C across the patch decompression and avoiding the per-row Datum boxing that the SQL form pays.

### 9. pcpointset and pcpatchset

**`pcpointset` and `pcpatchset`** are fully wired into MobilityDB's set infrastructure. The same-`pcid` uniformity check is enforced in `set_make_exp` (a set is rejected at construction if its elements come from different schemas) — same constraint as `tpcpoint` / `tpcpatch`, the `pcid` is a load-bearing piece of the type identity.

```sql
SELECT set(array_agg(P)) FROM Pings;
-- pcpointset('{(1, [4.351, 50.853, ...]), (1, [4.352, 50.853, ...]), ...}')

SELECT cardinality(s), pcid(s)  -- the *set* knows its pcid
FROM   (SELECT set(array_agg(P)) AS s FROM Pings) sub;
-- 100 | 1
```

GiST + SP-GiST + B-tree + hash opclasses are provided for both base and temporal types. The temporal-type opclasses index the `TPCBox`; the set opclasses delegate to the underlying pcpoint / pcpatch comparison (with the padding-aware comparator from §3).

### 10. PCL / PDAL integration

The four-layer stack:

* **PDAL** for ETL / I/O. Native `readers.tpcpatch` / `writers.tpcpatch` reach `tpcpatch` directly without going through `readers.pgpointcloud`.
* **PCL** for 3D algorithms (registration, segmentation, feature extraction). Bridge via the `mobilitydb_pcl` PG extension, exposing `pcpatch ↔ PCL PCD bytea` round-trips.
* **MobilityDB** for temporal queries (this PR's scope).
* **PostgreSQL + pgPointCloud** for storage.

PR #818 delivers the MobilityDB tier; the PDAL and PCL bridges ship as optional add-ons under `contrib/pdal/` and `contrib/pcl/`.

#### `contrib/pdal/` — `readers.tpcpatch` / `writers.tpcpatch`

Linked against pgPointCloud's `libpc.a` (vendored under `pointcloud-pg/lib/`), so all three compression types are handled by `pc_patch_from_wkb`, `pc_patch_to_wkb`, `pc_patch_pointn`, and `pc_double_from_ptr` without manual WKB byte-twiddling.

* **`readers.tpcpatch`** — reads any SQL query returning `(timestamp, pcpatch, pcid)` rows; emits a PDAL `PointView` with all schema dimensions plus `time_t` (microseconds since epoch). Schema scale + per-dim offset are applied on read so PDAL sees semantic units (metres, degrees, …) regardless of the underlying int32 storage. PC_NONE, PC_DIMENSIONAL, and PC_LAZPERF compression are all handled.
* **`writers.tpcpatch`** — `Streamable` stage: encodes one timestamp-bucket of points at a time as they arrive from the upstream stage, accumulating completed-but-not-yet-INSERTed patches in a queue bounded by the `flush_threshold` option (default 1024). Inverse scale/offset is applied symmetrically before packing back to int32 storage. Four write modes (`mode=`): `insert` (one new row per pipeline run), `update` (overwrite by `id_column = id_value`), `append` (concatenate via `merge()` onto the existing row — multi-flight survey), `upsert` (insert if absent, append if present). Source-time conversion via `time_dim` + `time_format` (`unix_microseconds` default, `unix_seconds`, `gps_adjusted` for LAS-1.4 ASGT). Compression option (`none` / `dimensional` / `laz`) reduces libpq transport size by ~3× for `dimensional` on dim-redundant data; on-disk `tpcpatch` normalises to PC_NONE either way.

Documented limitation (full list in the DocBook reference, "PDAL integration → Limitations"): little-endian WKB only on read.

The PC_LAZPERF regression at `contrib/pdal/examples/test_lazperf.sql` requires the running pgPointCloud install to be built `--with-lazperf=DIR`; the SQL fixture aborts with a clear message otherwise. Source: `contrib/pdal/{reader,writer}/`. Build, examples, full status: `contrib/pdal/README.md`. Doxygen group: `pdal_plugin`.

#### `contrib/pcl/` — `mobilitydb_pcl` PG extension

`pcpatch_to_pcd(pcpatch) → bytea` and `pcpatch_from_pcd(bytea, pcid) → pcpatch` round-trip pcpatch values through PCL's PCD format. Schema-aware point-type selection: X/Y/Z-only schemas use `pcl::PointXYZ`, X/Y/Z+Intensity uses `pcl::PointXYZI`, X/Y/Z+R+G+B uses `pcl::PointXYZRGB` (RGB takes precedence when both are present). Convenience wrappers `tpcpatch_to_pcd_array(tpcpatch) → bytea[]` and `tpcpatch_from_pcd_array(bytea[], timestamptz[], pcid) → tpcpatch` extend the same pattern over a `tpcpatch`'s instants. Live-verified end-to-end on a PostgreSQL 17.8 + pgPointCloud 1.2.5 + PCL 1.14 setup; all dim values preserved bit-exactly.

PCL filters as SQL: `pcpatch_voxel_grid(pcpatch, leaf double precision)` (PCL `VoxelGrid` — spatial down-sampling), `pcpatch_sor(pcpatch, k integer, stddev_mul double precision)` (PCL `StatisticalOutlierRemoval` — drop points whose mean k-NN distance falls outside mean ± stddev_mul × stddev), `pcpatch_icp(source pcpatch, target pcpatch, max_iter integer DEFAULT 50, max_correspondence_distance double precision DEFAULT 1.0)` (PCL `IterativeClosestPoint` registration), and `pcpatch_gicp(...)` with the same signature (PCL `GeneralizedIterativeClosestPoint` — Mahalanobis cost over per-point local covariances, markedly more robust on non-planar / vegetated surfaces typical of road-corridor or photogrammetric heritage scans). Both ICP variants return an 8-element `double precision[]` containing translation + quaternion + fitness, ready to feed `pose_make_3d`. Plus `pcpatch_normals(pcpatch, k integer DEFAULT 10)` (PCL `NormalEstimation<PointXYZ, Normal>` — per-point surface normal + curvature from k nearest neighbours; returns a flat double array of length 4 × npoints `[nx_0, ny_0, nz_0, curv_0, …]`, the natural primitive for oriented-surface change detection and Potree shading export). All five ship under `contrib/pcl/` and dispatch on the schema's dim set: PointXYZ for X/Y/Z-only schemas, PointXYZI when Intensity is present, PointXYZRGB when R/G/B are. Non-spatial dims survive the filter — VoxelGrid averages them within each voxel; SOR preserves them on surviving points. The 12-case checked-in regression suite at `contrib/pcl/test/regression.sql` covers PCD round-trip, all filters, ICP/GICP translation recovery, and a planar normal-recovery case.

#### End-to-end drone workflows: LiDAR and photogrammetry

Two ingest templates ship side-by-side under `contrib/pdal/examples/`. Everything past `writers.tpcpatch` (GiST/SP-GiST index, `atGeometry` clipping, PCL filters, ICP/GICP for repeat-survey change detection, Potree export) is identical between them:

| Workflow | pcid template | Source | Pipeline |
|---|---|---|---|
| **Drone LiDAR** (UAV laser scanner) | `drone_lidar_ingest.sql` — pcid 500, X/Y/Z + Intensity + Classification (WGS84 1e-7 deg X/Y, 1 mm Z, ASPRS codes) | `.las` / `.laz` from the scanner toolchain | `drone_lidar_ingest.json` — `readers.las` → `filters.assign` (`time_t` from `GpsTime`) → `filters.sort` → `writers.tpcpatch` |
| **Drone photogrammetry** (Pix4D, RealityCapture, Metashape, OpenDroneMap) | `drone_photogrammetry_ingest.sql` — pcid 700, X/Y/Z + R/G/B (Lambert-72 EPSG:31370 mm-scale + uint16 RGB) | `.las` / `.laz` / `.copc` / `.ply` from the SfM/MVS export | `drone_photogrammetry_ingest.json` |

The repeat-survey use case (heritage facade settlement, road-corridor change detection over time) reduces to a one-query call to `pcpatch_icp` or `pcpatch_gicp` between two surveys' tpcpatch rows clipped to a polygon mask. GICP is the right default for the vegetated / non-planar Bruxelles-Mobilité corridor scans.

#### Hardening status

The `meos/src/pointcloud/pgsql_compat.c` shim (the four (de)serialize functions vendored from pgPointCloud's pgsql/) is exercised by `meos/test/pointcloud_valgrind.c`: 64 iterations × 100-point patches × {PC_NONE, PC_DIMENSIONAL[, PC_LAZPERF]} round-trips, valgrind-clean (123,744 allocs / 123,744 frees, zero errors, zero leaks). Per-instant operator coverage (`atTpcboxFine`, `atGeometry`, `eIntersects`, `points` SRF) is now table-driven over the full `tbl_tpcpatch` corpus from `mobilitydb_datagen` in `mobilitydb/test/pointcloud/queries/430_tpcpatch_tbl.test.sql`.

#### Brussels-area collaborations

For connection points to the **FARI CAVE** real-time traffic visualization project and to the **LISA / PANORAMA** heritage 3D imaging platform, both Potree-based, see the dedicated wiki page [MobilityDB and Potree: Brussels Collaborations](MobilityDB-and-Potree-Brussels-Collaborations).

#### Design note: keeping `tpcbox` separate from `stbox`

`tpcbox` and `stbox` carry the same eight spatial+temporal numbers; only `pcid` differs. The decision to keep them separate (rather than collapsing into `stbox` + `pcid`) is documented in [Design note — should `tpcbox` collapse into `stbox + pcid`?](Design-note-stbox-vs-tpcbox), with the trade-off table and the two mitigations that ship alongside: a `tpcbox → stbox` implicit cast and `_Static_assert`s locking layout compatibility for future tooling.

#### Aggregation surface

The temporal-pointcloud aggregation surface covers `extent`, `tcount`, `wcount`, `merge`, `appendInstant` for both `tpcpoint` and `tpcpatch`, plus two `tpcpatch`-specific aggregates that walk every instant:

* `tnpoints(tpcpatch) → tint` — running sum of per-instant `numPoints`, distinct from `tcount(tpcpatch)` which counts *patches*. Answers "how many points were in the cloud at time t".
* `tdensity(tpcpatch) → tfloat` — per-instant `numPoints / xy-bbox-area` (each pcpatch carries the inline `PCBOUNDS` xmin/xmax/ymin/ymax, so no recomputation). 1-point or co-linear patches yield `+Infinity` for that instant; filter with `isfinite()` if needed. Worked example on a deterministic fixture: a 4-point patch in a 10×10 metre box returns 0.04 pts/m², a 9-point patch in the same box returns 0.09 pts/m². Right primitive for repeat-survey QC dashboards (Bruxelles-Mobilité corridor surveys, FARI traffic ingest).

A pure-SQL `tdensity` over the survey-global bounding box (rather than per-patch) remains expressible as `tnpoints(traj) / ST_Area(extent(traj)::stbox::geometry)` when the polygon mask matters more than the per-instant local box.

## Bounding-box, MF-JSON, WKB

`TPCBox` is the bbox carried by every temporal point-cloud value. Three coordinate axes plus a time span plus a `pcid`.

```sql
SELECT TPCBox(Traj) FROM Trajectories;
-- TPCBOX(pcid 1) X(4.350, 4.360) Y(50.847, 50.853) Z(0, 100) T(...)

-- Box-on-box predicates work between TPCBox and any temporal-point-cloud value
SELECT a.Traj <@ TPCBox 'TPCBOX X(4.35, 4.36) Y(50.85, 50.86)'
FROM   Trajectories a;
```

WKB and MF-JSON serializers carry the schema XML inline so a `tpcpoint` / `tpcpatch` blob is portable across PostgreSQL clusters that don't share a `pointcloud_formats` registry — round-tripping through WKB doesn't depend on the source cluster's `pcid`.

```sql
SELECT asText(asWKB(Traj)) FROM Trajectories LIMIT 1;
SELECT asMFJSON(Traj)      FROM Trajectories LIMIT 1;
```

## Build and runtime requirements

* User must have **pgPointCloud installed** (for the runtime SQL types and the `pointcloud_formats` registry). MobilityDB does not ship pgPointCloud's PG extension itself — only the in-memory `libpc.a` it links against.
* MobilityDB build needs `-DPOINTCLOUD=ON` (off by default). The flag triggers the `pointcloud-pg/` subtree build (`libpc.a`), pulls the temporal point-cloud SQL into the extension script, and extends the generated `mobilitydb.control`'s `requires =` clause to `'postgis, pointcloud'`. With the flag on, `CREATE EXTENSION mobilitydb CASCADE` resolves both companion extensions in one step. The full extension dependency tree (including the optional `mobilitydb_pcl`, `pointcloud_postgis`, `h3_postgis` companions) is in [Building MobilityDB and MEOS — Build flags and the extension dependency tree](Building-MobilityDB-and-MEOS#build-flags-and-the-extension-dependency-tree).
* Standalone MEOS builds (`-DMEOS=ON`) link the same `libpc.a` but get the schema-resolution hook in disabled state — schema-aware code paths fall back to schemaless behaviour.

## See also

* The full reference is in `doc/temporal_pointcloud.xml` of the manual.
* pgPointCloud upstream documentation: <https://pgpointcloud.github.io/pointcloud/>.
* The companion JSON-types and h3-pg pages: [Generalizing PostgreSQL JSON types in MobilityDB](Generalizing-PostgreSQL-JSON-types-in-MobilityDB), [Generalizing h3-pg types in MobilityDB](Generalizing-h3-pg-types-in-MobilityDB).
* PR #818 — `pointcloud-review` branch on the fork: <https://github.com/MobilityDB/MobilityDB/pull/818>.
