# Generalizing OGC GeoPose in MobilityDB

MobilityDB extends OGC's [GeoPose v1.0](https://www.ogc.org/standards/geopose/) standard into the set and temporal vocabulary. MobilityDB ships `pose` (a static position-plus-orientation) and `tpose` (its temporal lifting), with set-type, bounding-box, distance, comparison, and spatial-function support:

```sql
SELECT pose 'Pose(Point(1 1),0.5)';                       -- 2D: x, y, theta-radians
SELECT pose 'Pose(Point(1 1 1), 0.5, 0.5, 0.5, 0.5)';     -- 3D: x, y, z, W, X, Y, Z (unit quaternion)
SELECT * FROM tpose '[Pose(...)@2026-01-01, Pose(...)@2026-01-02]';
```

The 3D form is a position plus unit quaternion in Hamilton convention (W, X, Y, Z), which matches GeoPose's Basic-Quaternion conformance class structurally.

## What OGC GeoPose mandates

GeoPose v1.0 ([OGC 21-056r10](https://docs.ogc.org/is/21-056r10/21-056r10.html)) defines two Basic conformance classes for the canonical JSON encoding:

**Basic-Quaternion**:
```json
{
  "position":   { "lat": 47.0, "lon": 8.0, "h": 1500.0 },
  "quaternion": { "x": 0.0, "y": 0.0, "z": 0.7071, "w": 0.7071 }
}
```

**Basic-YPR**:
```json
{
  "position": { "lat": 47.0, "lon": 8.0, "h": 1500.0 },
  "angles":   { "yaw": 90.0, "pitch": 0.0, "roll": 0.0 }
}
```

Position is geographic (lat / lon in degrees, h in metres). Orientation is either a unit quaternion (preferred for interpolation) or a yaw / pitch / roll triple in degrees with the ZYX intrinsic Tait-Bryan convention.

## GeoPose JSON I/O

```sql
-- Auto-detects the conformance class from the keys present.
SELECT poseFromGeoPose('{"position":{"lat":47,"lon":8,"h":1500},
                         "angles":{"yaw":90,"pitch":0,"roll":0}}');

-- Conformance: 0 = Basic-Quaternion (default, lossless), 1 = Basic-YPR.
-- Precision: significant digits to keep; -1 = json-c default lossless.
SELECT asGeoPose(p, 0, 6) FROM poses;
```

C surface (`meos/include/meos_pose.h`):

```c
extern Pose *pose_from_geopose(const char *json);
extern char *pose_as_geopose(const Pose *pose, int conformance, int precision);
```

The auto-detection rule on input: if a `quaternion` member is present, Basic-Quaternion; else if an `angles` member is present, Basic-YPR; else error. A 2D pose is detected when the input is Basic-YPR with `pitch=0`, `roll=0`, and `h` absent, which is the canonical 2D-trajectory shape where height and tilt are not tracked.

On output the position is always emitted as `{lat, lon, h}` with `h` defaulting to `0` for 2D poses, so the JSON document is a complete Basic-class instance. The conformance class controls how the orientation is rendered: `{x, y, z, w}` for Basic-Quaternion or `{yaw, pitch, roll}` in degrees for Basic-YPR. The internal representation is always the unit quaternion; Basic-YPR output is a quaternion-to-Euler decomposition with the asin pitch term clamped to `[-1, 1]` to absorb the small numeric drift `|q| - 1 ≈ 1e-15` that long compositions can introduce.

The Basic conformance classes mandate a geographic outer frame. The implementation accepts SRID 4326 inputs and rejects projected SRIDs at the conversion boundary; use the WKT or WKB I/O for projected coordinates.

Test coverage:
- `meos/test/geopose_test.c` exercises six round-trip cases (Basic-Quaternion, Basic-Quaternion to YPR view, Basic-YPR yaw-only, Basic-YPR with all three angles, identity quaternion, 2D pose).
- `mobilitydb/test/pose/queries/103_pose_geopose.test.sql` covers the same round-trips plus seven error paths through PostgreSQL's exception system.

## Hazards

These are GeoPose-specific issues that surface during implementation:

1. **Quaternion sign convention (the double cover).** `q` and `-q` represent the same rotation. Naive byte-cmp or hash treats them as different. Comparisons canonicalise (force `W ≥ 0`) before byte-level compare.
2. **SLERP near identity or antipode.** Floating-point catastrophic cancellation when the two quaternions are very close (`asin` near 0) or near opposite (`asin` near π). The implementation falls back to LERP+normalise when `|q1·q2| > 0.9995` and flips one quaternion when the dot product is negative (shortest-path interpolation).
3. **Normalisation drift in long sequences.** Every interpolation step accumulates ~1e-16 of error in `|q|`. Over a million-instant trajectory this matters. Renormalisation happens on construction; long-running compositions can call `pose_normalise()` explicitly.
4. **Frame composition under non-Cartesian outer frames.** When transforming a WGS-84 ECEF pose to a local-tangent-plane at point P, the orientation must be rotated by the local frame's orientation relative to ECEF, not just translated.
5. **Mixed conformance classes in `poseset`.** `Pose{Basic-YPR}` and `Pose{Basic-Quaternion}` can represent the same orientation but compare unequal if stored separately. The implementation canonicalises to a single internal form (always quaternion) on input, at the cost of some YPR round-trip noise.

## Architectural decisions

- **Internal storage canonicalisation: always quaternion.** Convert from YPR on input, decompose to YPR on output. Quaternion-only is simpler and matches GeoPose's recommended interpolation, at the cost of some YPR round-trip noise (typically below 1 degree per round-trip at single-precision angle inputs, well below GeoPose's mandated tolerance).
- **No external library vendored.** Quaternion math is small enough (~300 LOC at full implementation) to own.
- **Position-only indexing.** Bounding boxes use position only; orientation is not indexed.
- **SRID as outer-frame proxy.** The GeoPose JSON boundary accepts SRID 4326 (or 0, treated as geographic).

## See also

- Full reference: the Temporal Poses chapter of the [MobilityDB manual](https://docs.mobilitydb.com/MobilityDB/master/). API reference: the [Doxygen index](https://docs.mobilitydb.com/MobilityDB/master-dev/).
- Companion pages: [Generalizing PostgreSQL JSON types in MobilityDB](Generalizing-PostgreSQL-JSON-types-in-MobilityDB), [Generalizing h3-pg types in MobilityDB](Generalizing-h3-pg-types-in-MobilityDB), [Generalizing pgPointCloud types in MobilityDB](Generalizing-pgPointCloud-types-in-MobilityDB).
- OGC GeoPose v1.0: <https://www.ogc.org/standards/geopose/>.
