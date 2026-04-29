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

### 10. PCL / PDAL integration — roadmap

The intended four-layer stack is:

* **PDAL** for ETL / I/O (`writers.pgpointcloud` lands LAS/LAZ into pgPointCloud patches; native `readers.tpcpatch` / `writers.tpcpatch` reach `tpcpatch` directly).
* **PCL** for 3D algorithms (registration, segmentation, feature extraction). PCL has no native PostgreSQL connector; the bridge is via PDAL's pgPointCloud reader feeding a `PointView` into a `pcl::PointCloud`.
* **MobilityDB** for temporal queries (this PR's scope).
* **PostgreSQL + pgPointCloud** for storage.

PR #818 delivers the MobilityDB tier. The native PDAL bridge ships in `contrib/pdal/` and **handles all three pgPointCloud compression types out of the box** by linking against pgPointCloud's vendored `libpc.a` (under `pointcloud-pg/lib/`). No manual WKB byte-twiddling — `pc_patch_from_wkb` and `pc_patch_to_wkb` do the work.

* **`readers.tpcpatch`** — reads any SQL query returning `(timestamp, pcpatch, pcid)` rows; emits a PDAL `PointView` with all schema dimensions plus `time_t` (microseconds since epoch). PC_NONE and PC_DIMENSIONAL live-verified end-to-end on a phase8 db; PC_LAZPERF dispatch is wired through libpc but cannot be exercised without a `--with-lazperf` pgPointCloud build to construct fixtures.
* **`writers.tpcpatch`** — groups input points by `time_t` into per-timestamp `pcpatch` values, calls libpc's `pc_patch_to_wkb` (with optional `pc_patch_compress` for `'dimensional'` or `'laz'` modes), and `INSERT`s (or `UPDATE`s) a `tpcpatch` row via MobilityDB's `tpcpatch(pcpatch, timestamptz)` / `tpcpatchSeq(ARRAY[...])` constructors. PC_NONE and PC_DIMENSIONAL writes round-trip cleanly through the reader. **Note:** MobilityDB normalises tpcpatch storage to PC_NONE internally, so the `compression` writer option only affects libpq transport size.

The plugins are documented in the MobilityDB DocBook reference under "PDAL integration: readers.tpcpatch and writers.tpcpatch" (chapter "Temporal point cloud types") and in the Doxygen API docs under the `pdal_plugin` group. Source: `contrib/pdal/{reader,writer}/`. Build instructions and example pipelines: `contrib/pdal/README.md`.

PCL bridges (`tpcpatch_to_pcl` / `pcl_to_tpcpatch`) are still future work; they're a thin wrapper on top of `readers.tpcpatch` now that the read path covers all three compressions.

For Brussels-area collaboration framing — connection points to the **FARI CAVE** real-time traffic visualization project and to the **LISA / PANORAMA** heritage 3D imaging platform, both Potree-based — see the dedicated wiki page [MobilityDB and Potree: Brussels Collaborations](MobilityDB-and-Potree-Brussels-Collaborations).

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
* MobilityDB build needs `-DPOINTCLOUD=ON` (off by default). The flag triggers the `pointcloud-pg/` subtree build (`libpc.a`) and pulls the temporal point-cloud SQL into the extension script.
* Standalone MEOS builds (`-DMEOS=ON`) link the same `libpc.a` but get the schema-resolution hook in disabled state — schema-aware code paths fall back to schemaless behaviour.

## See also

* The full reference is in `doc/temporal_pointcloud.xml` of the manual.
* pgPointCloud upstream documentation: <https://pgpointcloud.github.io/pointcloud/>.
* The companion JSON-types and h3-pg pages: [Generalizing PostgreSQL JSON types in MobilityDB](Generalizing-PostgreSQL-JSON-types-in-MobilityDB), [Generalizing h3-pg types in MobilityDB](Generalizing-h3-pg-types-in-MobilityDB).
* PR #818 — `pointcloud-review` branch on the fork: <https://github.com/MobilityDB/MobilityDB/pull/818>.
