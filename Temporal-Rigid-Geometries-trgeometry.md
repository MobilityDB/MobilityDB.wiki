# Temporal Rigid Geometries (`trgeometry`)

This page is a detailed account of the `trgeometry` type — MobilityDB's representation of a moving rigid body, where a fixed body-frame geometry rides a `tpose` trajectory through the world. It documents the current state of the type, the open work, and the engineering hazards. Companion to the [GeoPose](Generalizing-OGC-GeoPose-in-MobilityDB), [pgPointCloud](Generalizing-pgPointCloud-types-in-MobilityDB), and [h3-pg](Generalizing-h3-pg-types-in-MobilityDB) pages.

## What `trgeometry` is

`trgeometry` represents a rigid body — a geometric shape with a fixed shape but a time-varying position and orientation. Internally each value is a pair: a body-frame `geometry` plus a `tpose` (temporal pose). At every instant `t`, the world-frame snapshot is `pose(t).rotation * body_geometry + pose(t).translation`.

```sql
-- A unit square translating from (0,0) to (10,0) while rotating 90° CCW.
SELECT trgeometry '{
  Polygon((0 0, 1 0, 1 1, 0 1, 0 0));
  [Pose(Point(0 0), 0)@2026-01-01,
   Pose(Point(10 0), 1.5707963267948966)@2026-01-01 00:01:00]
}';
```

Use cases include vehicles (car / truck / drone fleets where shape matters for collision / proximity), articulated bodies (where each segment is a separate trgeometry), industrial robotics (sensor mounts on moving platforms), and any moving-rigid-body workload where the shape — not just the centroid — drives the analytics.

## Current API surface

`trgeometry` ships with most of the temporal vocabulary you would expect, parallel to `tgeompoint`:

| Concern | What's available |
|---|---|
| **Type, parser, in/out** | `trgeometry_in/_out`, `trgeo_parse`, the standard `Instant` / `Sequence` / `SequenceSet` subtypes. |
| **Construction** | `geo_tpose_to_trgeo(geometry, tpose)` builds a trgeo from a body geometry plus a pose trajectory. |
| **Projections** | `trgeometry::tpose` (drop the geometry, keep the pose trajectory); `trgeometry::tgeompoint` (the reference-point trajectory, i.e., the pose's translation alone); `geometry(trgeometry)` (extract the body geometry). |
| **Body-frame point sampling** | `bodyPointTrajectory(trgeometry, geometry) → tgeompoint` (see [Body-point sampling](#body-point-sampling) below). |
| **Sweep volume** | `trgeo_traversed_area(trgeometry, unary_union)` returns the union of all instances. |
| **Distances** | `tdistance_trgeo_geo`, `tdistance_trgeo_tpoint` (per-instant world-frame distance). |
| **Restrictions** | `trgeo_restrict_value`, `_values`, `_timestamptz`, `_tstzset`, `_tstzspan`, `_tstzspanset`. |
| **Collision detection** | V-clip closest-features algorithm (`meos/src/rgeo/trgeo_vclip.c`). |
| **Spatial relationships** | Topological + positional operators (`128_trgeo_topops*`, `129_trgeo_posops*`). |
| **Indexing** | Standard temporal-spatial GiST/SP-GiST opclasses via `STBox`. |
| **MF-JSON I/O** | Already routed via the generic `temporal_as_mfjson` machinery (`MovingRigidGeometry` type discriminator). |

## Body-point sampling

`bodyPointTrajectory(trgeometry, geometry) → tgeompoint`. Given a trgeometry and a point in the body's local reference frame, returns the world-frame trajectory of that point as the body moves. The reference-point case (body-point at origin) is the special case exposed by the `trgeometry::tgeompoint` cast; this entry-point lifts that to arbitrary body-frame points.

Why it matters: most real workloads track *more than one* point on the body. A vehicle has GPS + lidar + camera mounts at distinct body-frame offsets; an articulated arm has end-effector targets relative to the shoulder; a fleet of drones records antennas, pivots, and payload-attachment points. Without this primitive, users had to extract the pose, compose by hand for each offset, and re-wrap as a `tgeompoint` — workable but verbose.

The implementation is a 30-LOC lift over the existing `tfunc_temporal` infrastructure: the per-instant operation is `pose ⊕ body_pt`, computed by `lwgeom_apply_pose` (already in `trgeo_utils.c`). Validation enforces that the body argument is a Point and shares dimensionality with the trgeometry's pose.

```sql
-- A vehicle with a lidar mounted 1m forward of the GPS antenna; recover the
-- lidar's world-frame trajectory across the route.
SELECT VehicleID,
       bodyPointTrajectory(traj, ST_Point(1, 0)) AS lidar_path
FROM   Fleet;
```

## Engineering notes / hazards

These mirror the GeoPose page's hazards — same physics underneath, plus a few `trgeometry`-specific ones.

1. **Quaternion sign convention** (the double cover): inherited from `pose`. `q` and `-q` represent the same rotation; comparisons between two `trgeometry` instants need the same canonical-form treatment as poses. Tracked under the GeoPose work.
2. **Body-frame ↔ world-frame transformation precision**: applying a unit quaternion to a body point is `~10` floating-point ops; over a million-instant trajectory the accumulated error in `|q|` matters. The renormalisation pass planned in the GeoPose work covers this.
3. **Body geometry semantics under non-rigid scaling**: `trgeometry` is *rigid* — the body geometry is invariant. If a downstream user wants a *non-rigid* moving shape (a deforming object), the type does not cover that case. The OGC literature calls the non-rigid analogue a "morphing geometry" and it's out of scope.
4. **Mixed-dimensionality body and pose**: a 2D pose can't legitimately rotate a 3D body point, and vice versa. The new `bodyPointTrajectory` enforces this at the SQL boundary; it's worth ensuring all `trgeo_*` C entry points either enforce the same or document the assumed pre-condition.
5. **Reference frame is implicit**: `trgeometry` carries an SRID but no explicit "outer/inner frame" metadata in the OGC GeoPose sense. For most workloads SRID-as-frame is enough; for GeoPose conformance the frame metadata work on `pose` (workstream #2 there) extends to `trgeometry` automatically — the type holds a `tpose` and inherits whatever frame model `pose` settles on.

## Architectural decisions taken

* **Body geometry stored once, not per-instant.** Saves storage and rules out the (semantically meaningless) variant where the body shape changes mid-trajectory. The trade-off: morphing-object workloads need a different type.
* **`tpose` underlies the temporal motion.** Every advance to `pose` (SLERP, frame metadata, quaternion canonical form) lands in `trgeometry` for free. This is why the wiki cross-references the GeoPose page rather than restating its workstreams.
* **No new V-clip algorithm work in v1.** The existing collision-detection code is already there; the missing user-facing primitives (`firstCollisionTime`) are SQL-surface work, not algorithm work.

## See also

- Full reference: the **Temporal Poses** chapter of the [MobilityDB manual](https://mobilitydb.github.io/MobilityDB/master/). API reference: the [Doxygen index](https://mobilitydb.github.io/MobilityDB/master-dev/).
- Companion pages: [Generalizing OGC GeoPose in MobilityDB](Generalizing-OGC-GeoPose-in-MobilityDB), [Generalizing PostgreSQL JSON types in MobilityDB](Generalizing-PostgreSQL-JSON-types-in-MobilityDB), [Generalizing h3-pg types in MobilityDB](Generalizing-h3-pg-types-in-MobilityDB), [Generalizing pgPointCloud types in MobilityDB](Generalizing-pgPointCloud-types-in-MobilityDB).
