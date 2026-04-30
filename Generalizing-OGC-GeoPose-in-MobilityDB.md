# Generalizing OGC GeoPose in MobilityDB

This page is a detailed account of the work to bring OGC's [GeoPose v1.0](https://www.ogc.org/standards/geopose/) standard into MobilityDB's set + temporal vocabulary as a solid temporal extension. As with the [pgPointCloud](Generalizing-pgPointCloud-types-in-MobilityDB) and [h3-pg](Generalizing-h3-pg-types-in-MobilityDB) pages, the goal is two audiences in one document: a user reading the API for the first time, and a future contributor wanting to understand the design choices and the engineering hazards behind them.

## Where things stand today

MobilityDB already ships `pose` (a static position-plus-orientation) and `tpose` (its temporal lifting), with set-type, bounding-box, distance, comparison, and spatial-function support — you can already:

```sql
SELECT pose 'Pose(Point(1 1),0.5)';                       -- 2D: x, y, theta-radians
SELECT pose 'Pose(Point(1 1 1), 0.5, 0.5, 0.5, 0.5)';     -- 3D: x, y, z, W, X, Y, Z (unit quaternion)
SELECT * FROM tpose '[Pose(...)@2026-01-01, Pose(...)@2026-01-02]';
```

The 3D form is **already a position + unit quaternion** in Hamilton convention (W, X, Y, Z), which is structurally on the right track for GeoPose's *Basic-Quaternion* conformance class. So this is **not a greenfield project**: it's a sequence of targeted closes against OGC GeoPose's specifics.

This page tracks the work in flight and the hazards encountered, parallel to how the pgPointCloud page does for its lift.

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

Position is **geographic** (lat / lon in degrees, h in metres). Orientation is either a unit quaternion (preferred for interpolation) or a yaw/pitch/roll triple in degrees with the ZYX intrinsic Tait-Bryan convention.

The Advanced conformance class (frame stacks, covariance, body-frame composition) is out of scope for v1 of this work.

## Workstreams

The full work is broken into seven workstreams. **Phase 1 — JSON I/O — has landed**; the remaining six are tracked here as roadmap.

### 1. GeoPose JSON I/O ✅ landed

**SQL surface:**

```sql
-- Auto-detects the conformance class from the keys present.
SELECT poseFromGeoPose('{"position":{"lat":47,"lon":8,"h":1500},
                         "angles":{"yaw":90,"pitch":0,"roll":0}}');

-- Conformance: 0 = Basic-Quaternion (default, lossless), 1 = Basic-YPR.
-- Precision: significant digits to keep; -1 = json-c default lossless.
SELECT asGeoPose(p, 0, 6) FROM poses;
```

**C surface (`meos/include/meos_pose.h`):**

```c
extern Pose *pose_from_geopose(const char *json);
extern char *pose_as_geopose(const Pose *pose, int conformance, int precision);
```

The auto-detection rule on input is: if a `quaternion` member is present → Basic-Quaternion. Else if an `angles` member is present → Basic-YPR. Else error. A 2D pose is detected when the input is Basic-YPR with `pitch=0`, `roll=0`, and `h` absent — that is the canonical 2D-trajectory shape, where height and tilt are not tracked.

For **output**, the position is always emitted as `{lat, lon, h}` with `h` defaulting to `0` for 2D poses (so the JSON document is a complete Basic-class instance). The conformance class controls how the orientation is rendered: as `{x, y, z, w}` (Basic-Quaternion) or as `{yaw, pitch, roll}` in degrees (Basic-YPR). The internal representation is always the unit quaternion — Basic-YPR output is a quaternion-to-Euler decomposition with the asin pitch term clamped to `[-1, 1]` to absorb the small numeric drift `|q| − 1 ≈ 1e-15` that long compositions can introduce.

**Frame handling (deliberately scoped narrow in v1):** the Basic conformance classes mandate a geographic outer frame. The implementation accepts SRID 4326 inputs and rejects projected SRIDs at the conversion boundary — use the WKT/WKB I/O for those. Rich frame-metadata support comes in the workstream below.

**Test coverage:**
- `meos/test/geopose_test.c` — six round-trip cases (Basic-Quaternion, Basic-Quaternion → YPR view, Basic-YPR yaw-only, Basic-YPR with all three angles, identity quaternion, 2D pose). All pass.
- `mobilitydb/test/pose/queries/103_pose_geopose.test.sql` — the same round-trips plus seven error paths exercised through PostgreSQL's exception system.

### 2. Frame metadata 🔜 next phase

GeoPose distinguishes *outer frame* (the global reference, e.g. WGS-84 ECEF) from *inner frame* (the object's local frame after rotation). The current `Pose` carries SRID only — a PostGIS-style flat reference. To be GeoPose-Advanced-class-compliant we need to either (a) store outer+inner frame identifiers per pose, or (b) document a conventional mapping (SRID encodes the outer frame; inner frame is implicit). Likely a small registry table parallel to pgPointCloud's `pointcloud_formats`.

### 3. Quaternion math hardening 🔜

The current code stores quaternions; verify (or add) the full set:

- **SLERP** for `tpose` orientation interpolation between two instants. The standard short-arc form with the close-to-identity LERP fallback (when `|q1·q2| > 0.9995` to avoid catastrophic cancellation in `acos`).
- **Composition** (`pose ⊕ pose`) for chaining body-to-world transforms.
- **Inverse** for world-to-body.
- **Renormalisation** for long-running compositions (drift correction).
- **Canonical form** for cmp/hash: `q` and `-q` represent the same orientation (quaternion double-cover) — comparisons must canonicalise (force `W ≥ 0`, say) before byte-level compare. **This is the GeoPose analog of the pgPointCloud struct-tail padding bug** — bytes can differ for objects that mean the same thing.

### 4. Body-to-world transformations 🔜

Given a `tpose`, transform a body-frame geometry through it to produce a world-frame trajectory, and the inverse. There's natural overlap with the in-flight `rgeo` work — likely worth factoring shared machinery before either type stabilises.

### 5. Derived temporal scalars 🔜

- `speed(tpose) → tfloat`, `angularSpeed(tpose) → tfloat`
- `yaw(tpose)` / `pitch(tpose)` / `roll(tpose) → tfloat` — Euler decomposition with documented gimbal-lock convention.
- `heading(tpose) → tfloat` — same as yaw on a planar projection.

### 6. Frame transformations across SRIDs 🔜

A `tpose` in WGS-84 ECEF should be transformable to local-tangent-plane and back. PROJ handles the position part; the orientation part needs an additional rotation by the frame-relative orientation. This is the trickiest math — rotations don't compose like translations under non-Cartesian frames — and is the GeoPose-specific equivalent of `ST_Transform`.

### 7. Conformance test fixtures 🔜

OGC publishes [conformance test JSON documents](https://github.com/opengeospatial/GeoPose). Round-tripping each one through `poseFromGeoPose` → `asGeoPose` and comparing should pass byte-for-byte (modulo whitespace canonicalisation). This is the equivalent of the pgPointCloud ctest sweep.

## Hazards (the GeoPose-specific surprises)

These mirror the pgPointCloud experience: kinds of issues that only surface during actual implementation and required non-trivial engineering to resolve cleanly.

1. **Quaternion sign convention** (the double cover): `q` and `-q` represent the same rotation. Naive byte-cmp / hash say "different". Same shape as the pgPointCloud padding bug; same fix shape — canonicalise before compare. Will be addressed in workstream #3.
2. **SLERP near identity / antipode**: floating-point catastrophic cancellation when the two quaternions are very close (`asin` near 0) or near opposite (`asin` near π). Standard trick is to fall back to LERP+normalise when `|q1·q2| > 0.9995` and to flip one quaternion when the dot product is negative (shortest-path interpolation). Already accounted for in the planned SLERP work.
3. **Normalisation drift** in long sequences: every interpolation step accumulates ~1e-16 of error in `|q|`. Over a million-instant trajectory this matters. Either renormalise on construction or document that long-running compositions need explicit `pose_normalise()` calls.
4. **Frame composition under non-Cartesian outer frames**: if outer frame is WGS-84 ECEF and you transform to local-tangent-plane at point P, the orientation has to be rotated by the local frame's orientation relative to ECEF — not just translated. Easy to get wrong; equally easy to test against the OGC reference. Workstream #6.
5. **Mixed conformance classes in `poseset`**: `Pose{Basic-YPR}` and `Pose{Basic-Quaternion}` can represent the same orientation but compare unequal if stored separately. The current implementation canonicalises to a single internal form (always quaternion) on input, sidestepping this — at the cost of some YPR round-trip noise. Mirrors the `pcid` uniformity choice in `pcpointset`.

## Architectural decisions taken in v1

* **Internal storage canonicalisation: always quaternion.** Convert from YPR on input, decompose to YPR on output. Quaternion-only is simpler and matches GeoPose's recommended interpolation, at the cost of some YPR round-trip noise (typically <1° per round-trip at single-precision angle inputs, well below GeoPose's mandated tolerance).
* **No external library vendored.** Quaternion math is small enough (~300 LOC at full implementation) to own. Avoids the pgPointCloud-style ELF dual-load and symbol-collision hazards we already learned to fear; no `pgsql_compat`-style shim is needed.
* **Position-only indexing in v1.** Adding orientation to the bounding box (e.g., a cap on SO(3)) is a real research question; most spatial queries are still position-bound. Revisit later if a workload demands it.
* **SRID as outer-frame proxy.** v1 only accepts SRID 4326 (or 0, treated as geographic) at the GeoPose JSON boundary. Richer outer/inner frame metadata is workstream #2.

## See also

- Full reference: the **Temporal Poses** chapter of the [MobilityDB manual](https://docs.mobilitydb.com/MobilityDB/master/). API reference: the [Doxygen index](https://docs.mobilitydb.com/MobilityDB/master-dev/).
- Companion pages: [Generalizing PostgreSQL JSON types in MobilityDB](Generalizing-PostgreSQL-JSON-types-in-MobilityDB), [Generalizing h3-pg types in MobilityDB](Generalizing-h3-pg-types-in-MobilityDB), [Generalizing pgPointCloud types in MobilityDB](Generalizing-pgPointCloud-types-in-MobilityDB).
- OGC GeoPose v1.0: <https://www.ogc.org/standards/geopose/> — full standard.
- Phase-1 PR: branch `geopose-json-io` on the fork.
