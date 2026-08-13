# Generalizing h3-pg types in MobilityDB

In this document, we explain how we generalized [h3-pg](https://github.com/zachasme/h3-pg) — the PostgreSQL binding for [Uber's H3](https://h3geo.org/) hierarchical hexagonal spatial index — for the MobilityDB types `h3indexset` and `th3index`, which represent, respectively, sets of H3 cell identifiers and temporal H3 cell identifiers.

H3 is a discrete global grid system that tessellates the sphere into 122 base cells at resolution 0 and subdivides each cell into 7 children at every finer resolution (up to 15). Each cell has a 64-bit integer identifier that encodes the base cell, resolution, and hierarchical position. The bare `h3index` type is a strongly-typed wrapper around `bigint` that lets the type-checker reject H3-specific functions on arbitrary 64-bit integers, and `th3index` represents the time-evolution of an H3 cell — useful for trajectories that have been quantised to the H3 grid for storage / indexing / aggregation.

To illustrate the comparison we will use a small fleet of vehicles, each carrying a GPS that quantises its current position to a fixed-resolution H3 cell.

## Create the tables

We start by creating three tables: a base-type table holding one H3 cell per row (one ping per vehicle, the equivalent of a stand-alone `h3_pg` query); a temporal table holding the cell-time-series of each vehicle; and a set table aggregating the cells visited fleet-wide on a given day.

```sql
DROP TABLE IF EXISTS Pings;
CREATE TABLE Pings(VehicleID int, Cell h3index, T timestamptz);
INSERT INTO Pings VALUES
  (1, h3index '8a2a1072b59ffff', '2026-01-01 08:00:00+00'),
  (1, h3index '8a2a1072b58ffff', '2026-01-01 08:05:00+00'),
  (1, h3index '8a2a1072b5bffff', '2026-01-01 08:10:00+00'),
  (2, h3index '8a2a107296b7fff', '2026-01-01 08:00:00+00'),
  (2, h3index '8a2a1072968ffff', '2026-01-01 08:05:00+00'),
  (3, h3index '880326b885fffff', '2026-01-01 08:00:00+00');

DROP TABLE IF EXISTS Trajectories;
CREATE TABLE Trajectories(VehicleID int, Cells th3index);
INSERT INTO Trajectories
SELECT VehicleID,
       th3indexSeq(array_agg(th3index(Cell, T) ORDER BY T))
FROM   Pings
GROUP  BY VehicleID;

DROP TABLE IF EXISTS DailyCells;
CREATE TABLE DailyCells(Day date, Cells h3indexset);
INSERT INTO DailyCells
SELECT T::date, set(array_agg(DISTINCT Cell))
FROM   Pings
GROUP  BY T::date;
```

`Trajectories` rolls up each vehicle's pings into one `th3index` per row; `DailyCells` rolls up the distinct cells visited per day into one `h3indexset` per row. We will run the same h3-pg primitive on all three tables to show how each call is generalized.

## Construction

H3 cells are usually obtained either from a lat/lng pair (`h3_lat_lng_to_cell`) or by walking the hierarchy (parent-of, child-of). The MobilityDB lift simply applies the underlying h3-pg function to every value of a set or every instant of a temporal value.

```sql
SELECT h3_lat_lng_to_cell(point '(-73.985, 40.748)', 10);
-- 8a2a1072b59ffff

-- Lifted: every instant of a tgeompoint trajectory yields one cell per timestamp
SELECT h3_lat_lng_to_cell(tgeompoint '[Point(-73.985 40.748)@2026-01-01 08:00,
                                       Point(-73.984 40.749)@2026-01-01 08:05]', 10);
-- {[8a2a1072b59ffff@2026-01-01 08:00:00+00,
--   8a2a1072b58ffff@2026-01-01 08:05:00+00]}
```

## Inspection

The h3-pg inspection family — `h3_get_resolution`, `h3_is_valid_cell`, `h3_get_base_cell_number`, `h3_is_pentagon`, `h3_is_res_class_iii`, `h3_get_icosahedron_faces` — extracts a property from a single cell. Each one is lifted by mapping over every cell of a set or every instant of a temporal value.

```sql
SELECT h3_get_resolution(Cell)
FROM Pings;
-- 10, 10, 10, 10, 10, 8

SELECT h3_get_resolution(Cells)
FROM Trajectories;
-- {[10@2026-01-01 08:00, 10@2026-01-01 08:05, 10@2026-01-01 08:10]}     (vehicle 1)
-- {[10@2026-01-01 08:00, 10@2026-01-01 08:05]}                           (vehicle 2)
-- {[8@2026-01-01 08:00]}                                                 (vehicle 3)

SELECT h3_get_resolution(Cells)
FROM DailyCells;
-- {8, 10}
```

`h3_is_valid_cell` is illustrative: in h3-pg it returns `boolean`. Lifted to a `th3index` it yields a `tbool`; lifted to an `h3indexset` it would yield a `boolset`, which is not meaningful (a set of booleans collapses to {true} / {false} / {true,false}), so the set-side variant is intentionally not exposed — like in the JSON page, only generalizations whose result type carries information are kept.

```sql
SELECT h3_is_valid_cell(Cells) FROM Trajectories;
-- {[t@2026-01-01 08:00, t@2026-01-01 08:05, t@2026-01-01 08:10]}
```

## Hierarchy

H3's hierarchy primitives have two flavours: those that take a target resolution and those that step one level at a time. `h3_cell_to_parent(cell, [res])` returns the unique ancestor; `h3_cell_to_children(cell, [res])` and `h3_cell_to_center_child(cell, [res])` go the other direction.

```sql
-- One step up the hierarchy
SELECT h3_cell_to_parent(h3index '8a2a1072b59ffff');
-- 892a1072b5bffff

-- Lifted to a th3index: every instant gets its parent. The whole trajectory
-- moves up one resolution.
SELECT h3_cell_to_parent(Cells)
FROM Trajectories WHERE VehicleID = 1;
-- {[892a1072b5bffff@..., 892a1072b5bffff@..., 892a1072b5bffff@...]}

-- Move to a specific resolution
SELECT h3_cell_to_parent(Cells, 5)
FROM Trajectories WHERE VehicleID = 1;
-- {[852a1073fffffff@..., ..., ...]}

-- Lifted to a set: every cell in the set is moved up
SELECT h3_cell_to_parent(Cells, 5)
FROM DailyCells;
-- {852a1073fffffff, 852a1073fffffff, ...}  (deduplicated)
```

`h3_cell_to_children` returns 7 cells per input (or 1 for `h3_cell_to_center_child`). Lifting it to a `th3index` would produce one `th3indexset` per instant — i.e., a temporal set. We expose the center-child variant directly (1 → 1) and provide a separate `h3_cell_to_children_set` that returns an `h3indexset` per call.

```sql
SELECT h3_cell_to_center_child(Cells)
FROM Trajectories WHERE VehicleID = 3;
-- {[8b0326b885f0fff@2026-01-01 08:00]}    (one resolution finer)
```

## Lat/Lng Conversions

Every h3-pg `h3_cell_to_*` cell ↔ geometry function is generalized.

```sql
-- Cell centroid as a (geographic) point
SELECT h3_cell_to_lat_lng(h3index '8a2a1072b59ffff');
-- (-73.985..., 40.748...)

SELECT h3_cell_to_lat_lng(Cells)
FROM Trajectories WHERE VehicleID = 1;
-- A tgeogpoint with one centroid per instant

SELECT h3_cell_to_lat_lng(Cells)
FROM DailyCells;
-- A geogset with one centroid per cell in the set
```

`th3index` also supports a direct cast to `tgeogpoint` / `tgeompoint`, both at zero allocation cost, for cases where the user wants centroid trajectories without naming the conversion function.

```sql
SELECT (Cells)::tgeogpoint FROM Trajectories WHERE VehicleID = 1;
SELECT (Cells)::tgeompoint FROM Trajectories WHERE VehicleID = 1;
```

`h3_cell_to_boundary` (cell perimeter as a polygon) and `h3_cells_to_multi_polygon` (set of cells → MultiPolygon) round out the geometry side.

```sql
SELECT h3_cell_to_boundary(Cells)
FROM Trajectories;
-- A tgeometry that is a hexagon-per-instant

SELECT h3_cells_to_multi_polygon(Cells)
FROM DailyCells;
-- One MultiPolygon per day, one cell per geometry
```

## Directed Edges, Vertices, Grid Traversal

The directed-edge family (`h3_cells_to_directed_edge`, `h3_get_directed_edge_origin`, `h3_get_directed_edge_destination`, `h3_origin_to_directed_edges`), the vertex family (`h3_cell_to_vertex`, `h3_vertex_to_lat_lng`), and the traversal family (`h3_grid_disk`, `h3_grid_ring_unsafe`, `h3_grid_distance`, `h3_grid_path_cells`) follow the same pattern — each call is lifted by mapping over every cell of a set or every instant of a temporal value. Functions whose result already returns a *set of cells* (`h3_grid_disk`, `h3_grid_ring_unsafe`) are exposed in two variants: lifted-as-set when called on a single cell, and pairwise across two cells when called between two `th3index` trajectories.

```sql
-- Set of cells within K=1 of each cell in a set
SELECT h3_grid_disk(Cells, 1)
FROM DailyCells WHERE Day = '2026-01-01';
-- A larger h3indexset with each cell + its 6 neighbours

-- Distance between two trajectories, instant-by-instant (where timestamps overlap)
SELECT h3_grid_distance(t1.Cells, t2.Cells)
FROM Trajectories t1, Trajectories t2
WHERE t1.VehicleID = 1 AND t2.VehicleID = 2;
-- A tint with one distance per overlapping instant
```

## Metrics

The metrics family (`h3_cell_area`, `h3_edge_length`, etc.) is straightforwardly lifted — each instant or set-element gets its own scalar.

```sql
SELECT h3_cell_area(Cells, 'km^2')
FROM DailyCells;
-- {0.4..., 0.7..., 110.5...}     (resolution 10 ≈ 0.4 km², resolution 8 ≈ 110 km²)

SELECT h3_cell_area(Cells, 'km^2')
FROM Trajectories;
-- A tfloat trajectory with the cell area at each instant
```

## Comparisons

Equality, inequality, and ordering are inherited from `bigint` — H3 cell identifiers are 64-bit integers — but the type system rejects mixing `h3index` and arbitrary `bigint` values without an explicit cast.

```sql
-- Direct comparison between two h3index values
SELECT h3index '8a2a1072b59ffff' = h3index '8a2a1072b59ffff';
-- true

-- Implicit comparison with bigint is rejected
/* Errors */
SELECT 622236750694711295::bigint = h3index '8a2a1072b59ffff';

-- Explicit cast is required
SELECT 622236750694711295::bigint::h3index = h3index '8a2a1072b59ffff';
-- true
```

The temporal "ever" / "always" forms (`?=`, `%=`) and the "while" form (returning a `tbool`) are exposed for `th3index`.

```sql
-- Was the vehicle ever in a specific cell?
SELECT Cells ?= h3index '8a2a1072b59ffff'
FROM Trajectories WHERE VehicleID = 1;
-- true

-- Per-instant equality
SELECT Cells = h3index '8a2a1072b59ffff'
FROM Trajectories WHERE VehicleID = 1;
-- {[t@2026-01-01 08:00, f@2026-01-01 08:05, f@2026-01-01 08:10]}
```

For sets, the standard set-theoretic operators apply:

```sql
SELECT a.Cells <@ b.Cells               -- contained in
FROM   DailyCells a, DailyCells b
WHERE  a.Day < b.Day;

SELECT a.Cells * b.Cells                -- intersection
FROM   DailyCells a, DailyCells b;
```

## Indexing

`h3index` carries a B-tree + hash opclass; `h3indexset` adds GiST + SP-GiST opclasses (inheriting the `intset` family's bbox via the cell's parent at a coarser resolution); `th3index` adds GiST + SP-GiST opclasses on its temporal bounding box. None of these require user intervention — `CREATE INDEX … USING gist (Cells)` works the same way it does for `tint` / `tbigint`.

```sql
CREATE INDEX ON Trajectories USING gist (Cells);
CREATE INDEX ON DailyCells   USING gist (Cells);
```

## On-disk representation

A `th3index` shares its on-disk representation with `tbigint` — both store a temporal 64-bit integer. The distinct SQL type exists purely to let the type-checker reject H3-specific functions on arbitrary bigint trajectories. The cast between them is `AS ASSIGNMENT` and binary-coercion only, so a `::th3index` or `::tbigint` is zero-cost at runtime, requiring only an explicit `::` in SQL.

```sql
SELECT (tbigint '590464338553208831@2026-01-01 08:00')::th3index;
-- 831c02fffffffff@2026-01-01 08:00:00+00

-- Round-trip
SELECT ((th3index '8a2a1072b59ffff@2026-01-01 08:00')::tbigint)::th3index
     = th3index '8a2a1072b59ffff@2026-01-01 08:00';
-- true
```

## See also

* Full reference: the **Temporal H3 Cell Indices** chapter of the [MobilityDB manual](https://mobilitydb.github.io/MobilityDB/master/). API reference: the [Doxygen index](https://mobilitydb.github.io/MobilityDB/master-dev/).
* h3-pg's API reference: <https://github.com/zachasme/h3-pg/blob/master/docs/api.md>.
* The companion JSON-types page: [Generalizing PostgreSQL JSON types in MobilityDB](Generalizing-PostgreSQL-JSON-types-in-MobilityDB).
