# Generalizing OGC GeoPose in MobilityDB

MobilityDB implements OGC's [GeoPose v1.0](https://www.ogc.org/standards/geopose/) standard and generalizes it into the set and temporal vocabulary. MobilityDB ships `pose` (a static position-plus-orientation) and `tpose` (its temporal lifting), with set-type, bounding-box, distance, comparison, and spatial-function support:

```sql
SELECT pose 'Pose(Point(1 1),0.5)';                       -- 2D: x, y, theta-radians
SELECT pose 'Pose(Point(1 1 1), 0.5, 0.5, 0.5, 0.5)';     -- 3D: x, y, z, W, X, Y, Z (unit quaternion)
SELECT * FROM tpose '[Pose(...)@2026-01-01, Pose(...)@2026-01-02]';
```

The 3D form is a position plus unit quaternion in Hamilton convention (W, X, Y, Z), which matches GeoPose's Basic-Quaternion conformance class structurally.

## Conformance status

GeoPose v1.0 ([OGC 21-056r11](https://docs.ogc.org/is/21-056r11/21-056r11.html)) defines **eight** conformance classes, one per standardization target (Clause 2.2), each with a normative JSON schema under <https://schemas.opengis.net/geopose/1.0/schemata/>.

What certifies a claim against those classes is the [OGC GeoPose 1.0 conformance test suite](https://cite.opengeospatial.org/teamengine/about/geopose10/1.0/site/), whose sources and reference data are at [opengeospatial/ets-geopose10](https://github.com/opengeospatial/ets-geopose10). Two of its properties shape what a claim can say.

**Every class is optional.** The suite designates none as mandatory, so an implementation demonstrates whichever subset it implements. A claim over part of the standard is a complete claim over that part, not a partial grade.

**The suite tests seven of the eight classes.** It runs Basic-YPR (Annex A.5.2), Basic-Quaternion in its permissive form (A.5.3), Advanced (A.5.4), Graph (A.5.5), Chain (A.5.6), Regular Series (A.5.7) and Stream (A.5.9). There is no A.5.8, so Irregular Series is a normative class with no test to pass. A submission supplies a landing page and one sample document per claimed class, under the keys `basicypr`, `basicquaternion`, `advanced`, `chain`, `graph`, `seriesregular`, `streamelement`, `streamheader` and `streamrecord`. The last of those is the stream written whole: the suite's `StreamRecord` fixture runs conformance test A.47, *Verify Stream Record conformance to JSON schema*, and its reference document `sample10_StreamRecord.json` is a `header` beside a `streamElements` array — the composite `GeoPose.Composite.Sequence.Stream.Schema.json` form, which `asGeoPoseStream` writes.

| # | Conformance class | Test suite | Status in MobilityDB | Evidence |
|---|---|---|---|---|
| 1 | Basic-YPR | A.5.2 | **Implemented** | `pose_as_geopose(p, 1, …)` / `poseFromGeoPose` |
| 2 | Basic-Quaternion | A.5.3, permissive | **Implemented** | `pose_as_geopose(p, 0, …)`, the default |
| 3 | Advanced | A.5.4 | **Implemented** | `asGeoPose(pose, 2, …)`, the frame naming the position |
| 4 | Chain | A.5.6 | **Implemented** | `asGeoPose(tposechain, …)` / `tposechainFromGeoPose`, over the `posechain` type |
| 5 | Graph | A.5.5 | **Implemented** | `asGeoPose(tposechain[], …)`, a graph of frames being a set of chains sharing their outer link |
| 6 | Regular Time Series | A.5.7 | **Implemented** | `tpose_as_geopose` / `tpose_from_geopose`, emitted when the instants are equally spaced |
| 7 | Irregular Time Series | none | **Implemented** | same pair, emitted otherwise; schema-validated in CI, with no suite test to certify it |
| 8 | Stream | A.5.9 | **Implemented** | `tpose_as_geopose_stream_header` / `tpose_as_geopose_stream_element` for the two incremental documents, and `asGeoPoseStream(tpose, …)` for the whole stream the suite asks for |

All eight classes are implemented. Seven are testable by the suite as they stand; Irregular Series is the exception, having no test to pass. Every class except Stream is exercised from SQL — the single-pose and Series classes by `mobilitydb/test/pose/queries/103_pose_geopose.test.sql` (95 queries, round-trips and error paths) and the two composite frame classes by `mobilitydb/test/posechain/queries/555_tposechain_geopose.test.sql` (15). Stream is exercised from C, for the reason given below. `tools/scripts/check_geopose_conformance.py` validates every emitted document against the vendored normative schemas in continuous integration and fails when any of the eight classes goes unwritten, so a class cannot regress silently.

### The Advanced class

The Advanced class differs from the Basic ones in the frame, not in the pose. Requirement 17, titled *Expression of outer frame*, states that

> The `Advanced.frameSpecification` attribute shall represent an explicit frame specification with the `ExplicitFrameSpec` object

so the frame that varies is the outer one, which is also what the schema advertises. An overview sentence says instead that Basic and Advanced differ in the inner frame; a normative requirement outranks descriptive prose, and the contradiction is the first of the questions below.

The class has no `position` member, so the placement travels in the frame:

```json
{
  "frameSpecification": {
    "authority": "/geopose/1.0",
    "id": "LTP-ENU",
    "parameters": "longitude=8&latitude=47&height=1500&crs=EPSG:4979"
  },
  "quaternion": { "x": 0, "y": 0, "z": 0.707107, "w": 0.707107 }
}
```

The frame written is the LTP-ENU frame at the pose's own position, so the pose sits at the origin of the frame it names and its quaternion is the orientation in that frame, unrotated. The Basic-Quaternion and Advanced documents of one pose then carry the same thing and read back equal, which `103_pose_geopose.test.sql` asserts directly.

Because the standard fixes neither the parameter syntax nor the authority and id vocabulary, the reader is strict where it cannot be sure: a frame no pose can be placed in is reported rather than guessed at, as is a missing coordinate and a tangent point given in a projected CRS. A pose whose position quietly defaulted to the origin would be accepted at the boundary and refused by every operation that followed it.

### The Chain and Graph classes

Neither class carries a quaternion or a position. A Chain is `{validTime, outerFrame, frameChain}` with at least two frames in the chain; a Graph is `{validTime, frameList, transformList}`, where a `FrameTransformPair` requires only `link`, an array of integers indexing the frame list. Every placement travels in the same `FrameSpecification` triple of authority, id and parameters that a Series inner frame and an Advanced document already use, so the encoding is close to what MobilityDB emits.

What the two classes need is a *value*. A chain composes frames by nesting — a sensor on a gimbal on a vehicle — which is a kinematic relation rather than a temporal one, so neither `tpose`, which is ordered by time, nor `poseset`, which is unordered, expresses it. MobilityDB carries that composition as `posechain`, a chain of poses in one topocentric frame, with `pose(pc)` composing the whole chain and `poseN(pc, n)` returning a link as stored.

Both schemas require `validTime`, so the value a document encodes is a `tposechain` read at one instant rather than a static chain: a required valid time means the value carries the time, and synthesizing one at the call site would make the reader lossy. Hence `asGeoPose(tposechain, maxdecimaldigits)` for a Chain.

A Graph needs no further type. Its `transformList` is a list of parent and child indices into `frameList`, and the normative instance holds two limbs off one root, written with the frame identifiers a Chain uses. A graph of frames is therefore a set of pose chains sharing their outer link, which `asGeoPose(tposechain[], maxdecimaldigits)` encodes by deduplicating the frames and emitting the index pairs between them.

### The Stream class

A stream carries the frames of an Irregular Series but states neither how many poses there are nor when they end, since more may arrive. The standard writes it as two documents with a schema each — a `StreamHeader` that *"appears once at the beginning of a stream"*, carrying the transition model of Requirement 35 and the outer frame of Requirement 34, and a `StreamElement` holding *"the repeated information streamed at irregular times"* as Requirement 36 asks:

```c
char *tpose_as_geopose_stream_header(const Temporal *temp, int precision);
char *tpose_as_geopose_stream_element(const Temporal *temp, const TInstant *inst, int precision);
```

Neither function takes an anchor and there is no encoder object to create, thread and release. Both documents are written from the temporal pose, which anchors the outer frame at its first instant, so a producer accumulating with `temporal_append_tinstant` writes a header and elements that speak of the same tangent point while holding nothing else between calls. The value carries the state, as it already does for the append that builds it.

The standard also defines the stream as one document, `{header, streamElements}`, in `GeoPose.Composite.Sequence.Stream.Schema.json`, which is what the test suite's `streamrecord` key asks for. That composite has no entry point of its own: the surface is the two incremental functions above.

The two incremental documents are written through the C API alone, since a stream is emitted a piece at a time by a producer rather than returned by a query. `meos/test/geopose_test.c` covers the header for the members it carries and for the counts and bounds it does not, an element for every instant of a sequence, the first element for the identity translation that places it at the tangent point, and both entry points for the planar value they reject.

The Basic **pose-level** encoding matches the Basic schemas member for member: `position`/`lat`/`lon`/`h`, `quaternion`/`x`/`y`/`z`/`w` and `angles`/`yaw`/`pitch`/`roll`.

GeoPose 1.0 **already defines** the temporal composite classes, so `tpose` is an *implementation* of Regular and Irregular Time Series rather than an extension beyond the standard. Where MobilityDB genuinely goes further is the algebra over those sequences — bounding boxes, distance, spatial relationships, aggregation and indexing — and `trgeometry`, a pose plus a reference geometry, which the standard does not cover.

### What backs the claim

- **The emitted documents are validated against the normative JSON schemas, in CI.** `tools/scripts/check_geopose_conformance.py` reads every GeoPose document the regression tests emit — 27 of them, spanning the five classes the SQL surface writes — and validates each against the schema of its class. The `geopose_conformance_check` job of `check-code.yml` runs it, so an encoding change that breaks conformance fails the build rather than going unnoticed. Seven schemas are held unmodified under `mobilitydb/test/pose/schemas/`, with the OGC Software Notice beside them and their digests recorded, so the check needs neither a network nor a third-party dependency. The two stream schemas are among them, and stream documents are validated wherever they appear.

The OGC repository publishes thirteen. The six not held here are `Basic.Euler`, `Basic.Strict_Quaternion`, `Composite.Chain`, `Composite.Graph`, `Composite.Sequence.Stream` and `Composite.Sequence.Stream.Header`. Two describe classes MobilityDB does not implement; the others describe documents it does emit or could validate against.

One of them is worth stating precisely. `Basic.Strict_Quaternion` sets `additionalProperties: false` over exactly `position` and `quaternion`. A static pose emits that pair and nothing else, so it satisfies the strict schema as well as the permissive one; a temporal instant additionally carries `validTime` and satisfies the permissive schema alone. The suite tests the permissive form, so a claim should name which form it is made against.
- **The C library carries its own tests.** `meos/test/geopose_test.c` exercises the two Basic classes, Advanced, both Series classes, both stream documents and the error paths through the C API, and `meos.yml` compiles and runs it. This matters because the regression tests reach GeoPose only from PostgreSQL, while the C library is what an implementation submission concerns.

Three properties of the encoding worth stating plainly, each pinned by that test:

- A Series carries as many poses as the value holds. Poses that are collinear and equally spaced normalise away, so a three-instant fixture of that shape encodes as two.
- The round trip is not the identity on values. The inner frames of a Series hold a rotation against its outer frame, so a two-dimensional pose comes back three-dimensional; the standard mandates a geographic frame, and the value read back lives in it.
- What the round trip does preserve is the document, up to eleven digits. The conversion through the geocentric frame and back leaves about a nanometre of floating-point round-off, which a twelfth digit exposes.

## The composite encoding

`tpose_as_geopose` picks the class from the data: a single instant yields a Basic document, and a sequence yields a Series — Regular when the instants are equally spaced, Irregular otherwise.

```
header               poseCount, startInstant, stopInstant, transitionModel
interPoseDuration    (Regular only)
outerFrame           LTP-ENU anchored at the first instant
innerFrameSeries     (Regular)   — inner frames, positionally timed
innerFrameAndTimeSeries (Irregular) — {frame, validTime} pairs
trailer              poseCount
```

Three encoding decisions each rest on a specific normative requirement rather than on invention:

- **Time is Unix milliseconds.** Requirement 10 states a `GeoPose_Instant` "shall express Unix Time in seconds multiplied by 1,000, with the unit of measure in milliseconds", and Annex C.2 that time values are integers needing 64 bits. The conversion reuses the one epoch constant the codebase already keeps for PostGIS trajectory encoding (`DELTA_UNIX_POSTGRES_EPOCH`, scaled to milliseconds), and rounds towards negative infinity so pre- and post-2000 timestamps drop their sub-millisecond remainder the same way.
- **The transition model uses the standard's enumeration.** Requirement 35 asks for an instance of `TransitionModel`, whose attested literals are `interpolate` and `none`. Linear interpolation is `interpolate`; step and discrete interpolation estimate nothing between poses and are both `none`. Since those two literals cannot tell step from discrete apart, the exact interpolation is named in `parameters` — which Requirement 9 places outside the standard's scope — using the same vocabulary as MobilityDB's MF-JSON encoding, so one vocabulary serves both OGC encodings and the round trip stays lossless.
- **The outer frame is LTP-ENU, not an EPSG code.** Requirements 26 and 31 describe the Series outer frame as a local tangent plane; it is anchored at the first instant's position, with the inner frames expressed as `RotateTranslate` relative to it.

`FrameSpecification` carries `authority`, `id` and `parameters`; all three are required by the schema, so `parameters` is emitted even when empty.

## What the Basic classes mandate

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

-- Temporal poses use the same pair of names. The class follows the data:
-- Basic for a single instant, Regular or Irregular Series for a sequence.
SELECT asGeoPose(tpose '[Pose(Point(0 0), 0)@2026-01-01,
                         Pose(Point(0 1), 0)@2026-01-02]', 0, 6);
SELECT tposeFromGeoPose('{"header": …, "outerFrame": …}');
```

For temporal poses the `conformance` argument selects the orientation encoding of a Basic document; a Series always carries quaternion inner frames.

C surface (`meos/include/meos_pose.h`):

```c
extern Pose *pose_from_geopose(const char *json);
extern char *pose_as_geopose(const Pose *pose, int conformance, int precision);
extern Temporal *tpose_from_geopose(const char *json);
extern char *tpose_as_geopose(const Temporal *temp, int conformance, int precision);
```

The auto-detection rule on input: if a `quaternion` member is present, Basic-Quaternion; else if an `angles` member is present, Basic-YPR; else error. A 2D pose is detected when the input is Basic-YPR with `pitch=0`, `roll=0`, and `h` absent, which is the canonical 2D-trajectory shape where height and tilt are not tracked.

On output the position is always emitted as `{lat, lon, h}` with `h` defaulting to `0` for 2D poses, so the JSON document is a complete Basic-class instance. The conformance class controls how the orientation is rendered: `{x, y, z, w}` for Basic-Quaternion or `{yaw, pitch, roll}` in degrees for Basic-YPR. The internal representation is always the unit quaternion; Basic-YPR output is a quaternion-to-Euler decomposition with the asin pitch term clamped to `[-1, 1]` to absorb the small numeric drift `|q| - 1 ≈ 1e-15` that long compositions can introduce.

The Basic conformance classes mandate a geographic outer frame. Both WGS-84 geographic codes are accepted — **4326** (2D) and **4979** (3D) — as is unknown SRID, treated as geographic; projected SRIDs are rejected at the conversion boundary with *"GeoPose JSON requires a WGS-84 geographic SRID (4326 or 4979)"*. A GeoPose position is `{lat, lon, h}`, so 4979 is the code that describes it, while 4326 is what the rest of the pose surface uses and is what a document emits. The coordinate values are identical under either, so the two round-trip to the same document — which `103_pose_geopose.test.sql` asserts directly. Use the WKT or WKB I/O for projected coordinates.

Test coverage lives in `mobilitydb/test/pose/queries/103_pose_geopose.test.sql`: 91 queries covering the Basic round-trips (Basic-Quaternion, its YPR view, yaw-only, all three angles, identity quaternion, 2D pose), the Regular and Irregular Series round-trips including a sequence set, precision-independence of the round trip, the 4326/4979 equivalence, and the error paths through PostgreSQL's exception system. `107_geopose_frames.test.sql` covers the frame registry.

## Frame registry

`mobilitydb/sql/pose/120_geopose_frames.in.sql` creates a `geopose_frames` catalog seeded with six rows, with `geoPoseFrameSRID`, `geoPoseFrameName` and `geoPoseFrameIsGeographic` as its lookup interface. The table is marked with `pg_extension_config_dump` so `pg_dump` preserves user-registered frames.

| # | authority | code | frame |
|---|---|---|---|
| 1 | `EPSG` | `4326` | WGS-84 geographic (lat/lon/h) |
| 2 | `EPSG` | `4978` | WGS-84 ECEF |
| 3 | `OGC` | `LTP` | local tangent plane, East-North-Up |
| 4 | `OGC` | `BODY` | right-handed body axes, the default inner frame |
| 5 | `/geopose/1.0` | `LTP-ENU` | outer frame of a Composite Sequence Series |
| 6 | `/geopose/1.0` | `RotateTranslate` | inner frame of a Composite Sequence Series |

Rows 5 and 6 are exactly the `FrameSpecification` pair a Series emits, so the registry documents the encoder's frames under the same authority and id the JSON carries.

**Not wired:** no C code reads `geopose_frames` — `git grep geopose_frames -- meos/src mobilitydb/src` returns nothing on master. The frames the encoder needs today are fixed by the standard rather than chosen by the user: the Basic classes mandate a geographic outer frame, which the SRID carries, and a Series outer frame is LTP-ENU anchored at the first instant. So the encoder builds its `FrameSpecification` from constants and the registry stays informational.

**Future:** the registry becomes load-bearing at the Advanced class (3), whose `frameSpecification` an implementation supplies rather than derives. Its `authority` and `code` columns are already the `authority` and `id` of the normative schemas, so an Advanced encoder resolves a frame through this catalog instead of through new syntax. Which frame that member names — the outer one or the inner one — is question 1 below, and the answer decides what the registry has to hold.

The frame *transformation* machinery does exist and is exercised: `transform(pose, srid)` applies the ENU↔ECEF orientation correction, and it is lifted to `tpose` and `poseset` through `pose_transf_pj`.

## Resolving what the standard leaves open

A standard that is silent or self-contradictory on a point still has to be implemented, and the choice made at that point decides whether two implementations interoperate. MobilityDB resolves such a point by a standing rule rather than case by case:

1. **A normative requirement outranks descriptive prose.** Where an overview sentence and a numbered requirement disagree, the requirement is what conformance is tested against.
2. **Where the standard is silent, the OGC Moving Features answer to the same question is adopted.** Both standards describe moving and positioned data, MobilityDB implements both, and one vocabulary across the two keeps a value that round-trips through either encoding identical.
3. **Where neither speaks, the choice is recorded here** with its reasoning, so it can be revised as one decision rather than rediscovered.

The rule already has a worked instance. GeoPose fixes time as Unix milliseconds (Requirement 10), which is explicit and needs no resolution, but it does not say how to name an interpolation. Its `TransitionModel` enumeration attests two literals, `interpolate` and `none`, and a step interpolation and a discrete one are both `none` while describing different data. The interpolation is therefore named in `parameters` using the Moving Features vocabulary — `Discrete`, `Step`, `Linear` — the same words `asMFJSON` emits, so a temporal pose written as GeoPose and the same value written as MF-JSON say the same thing, and the GeoPose round trip stays lossless where the two literals alone would lose the distinction.

Applying the rule to the points below:

| Point | What the standard gives | What MobilityDB does |
|---|---|---|
| Naming an interpolation | two attested literals, unable to separate step from discrete | names it in `parameters` with the Moving Features vocabulary |
| Time | Requirement 10 fixes Unix milliseconds | Unix milliseconds; MF-JSON keeps its ISO 8601 datetimes |
| Which frame Advanced makes flexible | overview and Requirement 17 disagree | the requirement wins: `frameSpecification` is the outer frame |
| Placement in an Advanced document | no `position` member, no parameter grammar | the pose sits at the origin of the frame its `frameSpecification` names |
| Naming a frame | authority and id unregistered | `EPSG` with the code as id for a registered CRS; the standard's own namespace only for the frames it describes, as `geopose_frames` records them |
| `integrityCheck` | "no prescribed method of use" | omitted, since any value is uncheckable by another implementation |
| A pose in a projected CRS | excluded: the outer frame is topocentric | MF-JSON is the encoding for such data; GeoPose requires reprojecting first |
| EPSG 4326 or 4979 | position is `{lat, lon, h}`, frame described as 4979 | accepts both, emits 4326 |

## What the suite's own reference data settles

The test suite ships a sample document per class, and they answer from practice two of the questions the standard leaves open in text.

**The parameter grammar is the query string this page proposes.** Every sample writes `parameters` as `key=value` pairs joined by `&` — `longitude=-122.0000000&latitude=48.0000000&height=0.000` for a tangent point, `translation=[0.0, 0.0, 0.0]&rotation=[0.69291, 0.69291, 0.14097, 0.14097]` for a rigid transform — under the authority `/geopose/1.0`. That is the form proposed below, so the proposal describes what the reference data already does rather than introducing a convention.

**The frame vocabulary is not consistent, even there.** `sample10_StreamRecord.json` names its frames `LTP-ENU` and `RotateTranslate`; `sample5_Chain.json` and `sample6_Graph.json` name the same two frames `/Extrinsic/LTP-ENU` and `/Intrinsic/Translate-Rotate`. One reference document calls a rigid transform `RotateTranslate` and another calls it `Translate-Rotate`, which differ in the order the operations are named as well as in spelling. Since `FrameSpecification.id` is a free-form string that no schema constrains, every one of these is conformant, and no two implementations agree by construction. MobilityDB writes `LTP-ENU` and `RotateTranslate`, the pair the Stream sample uses.

MobilityDB's outer frame carries one member the samples do not, `crs=EPSG:4979`, naming the geographic CRS the tangent point is given in. Parameters are free-form, so this is additive rather than divergent, and it makes the frame resolvable without assuming which CRS a longitude and latitude are expressed in.

## Questions for the GeoPose Standards Working Group

These are points where GeoPose 1.0 ([OGC 21-056r11](https://docs.ogc.org/is/21-056r11/21-056r11.html)) is ambiguous, silent, or under-specified for interoperability, found while implementing it. Each is quoted from the standard so it can be taken to the SWG as it stands. They are questions rather than defect claims: several may have answers the document leaves implicit.

**1. Does the Advanced class make the outer frame flexible, or the inner one?** The overview says the inner:

> The Basic and Advanced Targets share in the use of an EPSG 4979/3D WGS-84 outer frame (Clause 4.2.7) but differ in the level of options and flexibility in specification of the inner frame (Clause 4.2.8).

The normative requirement says the outer. Requirement 17 is titled *Expression of outer frame*:

> The `Advanced.frameSpecification` attribute shall represent an explicit frame specification with the `ExplicitFrameSpec` object.

and the Advanced schema describes itself as *"Advanced GeoPose allowing flexible outer frame specification, quaternion orientation, and valid time"*. Requirement 18 is titled *Expression of inner frame* while its statement constrains `Advanced.quaternion`. The two readings differ on whether an Advanced pose may sit in a frame other than EPSG 4979, which decides whether the class is usable for data held in another reference system.

**2. An Advanced document carries no position, and the syntax of `parameters` is not fixed.** `GeoPose.Advanced.Schema.json` requires `frameSpecification` and `quaternion`, with `validTime` optional; there is no `position` member. The placement therefore travels inside `FrameSpecification.parameters`, which Requirement 9 governs only as:

> The `FrameSpecification.parameter` attribute SHALL contain all parameters needed for the corresponding authority and ID.

Since the standard fixes neither the parameter syntax nor the authority/ID vocabulary, two conformant implementations can exchange an Advanced document and disagree on where the pose is. A normative parameter grammar, or a registry of authority/ID values with their parameter sets, would close this.

**3. The authority and ID vocabulary is unregistered.** Requirement 7 asks the authority to *"uniquely specify a source of reference frame specifications"* and Requirement 8 asks the ID to uniquely define a frame within it, but the standard registers no values, and no normative JSON schema constrains them — `FrameSpecification` is three free-form strings. `LTP-ENU` is described in the prose (Annex D.24); `RotateTranslate` appears only inside the schema listings of the document, not in normative text. An implementation composing a Series must therefore invent both the authority and the frame IDs, and no two implementations will agree by construction. The conformance test suite's own reference documents demonstrate it: they name the same two frames `LTP-ENU`/`RotateTranslate` in one sample and `/Extrinsic/LTP-ENU`/`/Intrinsic/Translate-Rotate` in two others.

**4. `integrityCheck` has no defined method, by the standard's own statement.**

> NOTE The `integrityCheck` attributes in the `SeriesHeader` and `SeriesTrailer` classes are defined as strings and have no prescribed method of use in GeoPose 1.0.

Any value an implementation writes is uncheckable by another, so the member is omitted here. A named digest over a defined serialization would make it usable.

**5. Which transition models exist, and does the enumeration bind the Series headers?** Requirement 35 names the enumeration only for the stream header — *"Expression of transition model in StreamHeader … shall have a value that is an instance of the TransitionModel enumeration"* — while the Regular and Irregular Series schemas also carry a `transitionModel`. The literals attested by the encoding examples, `interpolate` and `none`, also cannot separate a step interpolation from a discrete one, both of which estimate nothing between poses yet describe different data. The exact interpolation is named in `parameters` here so the round trip stays lossless.

**6. A topocentric outer frame excludes data held in a projected CRS.** A GeoPose is defined as a

> pose whose associated outer frame … is a topocentric frame … related to the ephemeris object planet Earth

so every class, Advanced included, is anchored to a frame on the Earth's surface. Trajectory data is very often held in a projected national or engineering grid, and such a pose has no conformant GeoPose encoding short of reprojecting it, which changes the coordinates. Whether that exclusion is intended is worth confirming, since it decides how much of an existing spatial database can be published as GeoPose.

**7. EPSG 4326 or 4979 for a Basic position?** The Basic position is `{lat, lon, h}`, which is three-dimensional, while the outer frame is described as EPSG 4979. Both codes name the same coordinate values, so both are accepted on input here, and 4326 is what the rest of the pose surface uses.

**8. A normative conformance class has no test to pass.** The conformance test suite implements seven classes — Basic-YPR (A.5.2), Basic-Quaternion permissive (A.5.3), Advanced (A.5.4), Graph (A.5.5), Chain (A.5.6), Regular Series (A.5.7) and Stream (A.5.9). Irregular Time Series, a class of the standard with a normative schema of its own, has no annex and no test. An implementation of it therefore has no route to certification, and a claim that names it rests on schema validation alone. Either the class needs a test or the standard needs to say that it is not separately certifiable.

**9. Two published schemas describe incompatible stream headers.** `GeoPose.Composite.Sequence.StreamHeader.Schema.json` requires `transitionModel` and `outerFrame`, with `transitionModel` an object of authority, id and parameters — the same shape the composite `GeoPose.Composite.Sequence.Stream.Schema.json` gives it. `GeoPose.Composite.Sequence.Stream.Header.Schema.json`, a separate file in the same directory, requires only `transitionModel` and types it as a bare string. A header conforming to one fails the other. Which of the two is normative decides what a stream producer writes.

**10. The reference Graph document does not satisfy the reference Graph schema.** `GeoPose.Composite.Graph.Schema.json` gives

> `"required": ["validTime", "frameList", "transformList"]`

while the published instance `Data/Examples/SolarPose/GeoPose.Composite.Graph.Instance.json` carries only `frameList` and `transformList`. A validator run over the two artifacts as published rejects the instance. Either the member is optional for a Graph, in which case the schema should say so, or the instance is incomplete; until that is settled an implementation cannot tell whether a Graph without a valid time is conformant. The same question does not arise for Chain, whose instance carries the `validTime` its schema requires.

**11. A Graph in the reference data is a tree.** The class is named Graph and its `transformList` is an unconstrained list of parent and child index pairs, but the published instance is `[0,1] [1,2] [2,3]` and `[0,4] [4,5] [5,6]` — two limbs off one root, which is a tree and, more specifically, the transform tree a robotics frame graph is. Nothing in the standard says whether a cycle, or a frame with two parents, is admissible. Since a frame chain is defined as a directed path from an outermost to an innermost frame, a Graph that is a tree decomposes into one chain per leaf, which is how it is encoded here; a Graph that is a general digraph does not.

## A proposal for the Standards Working Group

The questions above are not equally consequential. Most an implementer resolves alone and records, which is what this page does; questions 8 through 11 are for the working group because only it can answer them, two of them naming a disagreement between the standard's own published artifacts. One cannot be resolved alone at all, because resolving it alone is precisely what breaks interoperability: **`FrameSpecification` is three free-form strings, and every class except the two Basic ones places its pose through one.** An Advanced document, every inner and outer frame of a Series, the frame of a Stream element — each carries its position in a `parameters` string whose syntax the standard does not fix, keyed by an `authority` and an `id` the standard does not register. Two implementations can each satisfy every requirement and every schema, exchange a document, and disagree about where the pose is. No amount of care on either side closes that, because there is nothing to be careful about: the document is conformant under both readings.

What follows is the resolution MobilityDB adopts, offered as a candidate for the standard. It is the smallest thing that closes the gap, and it standardizes what GeoPose 1.0's own encoding examples already do rather than introducing a new convention.

**1. Fix the `parameters` grammar.** A `parameters` string is a query string in the sense of RFC 3986 §3.4: `key=value` pairs joined by `&`. A key is a lowercase ASCII name. A value is either a number in the JSON number grammar or a bracketed comma-separated list of them. This is the form the encoding examples of Clause 9.2 use — `translation=[…]&rotation=[…]` — so the change is to state it normatively, and nothing already written stops being conformant.

**2. Register the frames.** The standard describes two frames and registers neither. A table of three columns closes it:

| authority | id | required parameters |
|---|---|---|
| `/geopose/1.0` | `LTP-ENU` | `longitude`, `latitude`, `height`, `crs` |
| `/geopose/1.0` | `RotateTranslate` | `translation` (3 values), `rotation` (4 values) |
| `EPSG` | the numeric code | none: the code determines the frame |

with units and ordering fixed alongside: longitude and latitude in degrees, height and translation in metres, translation ordered east, north, up, and the quaternion ordered `w, x, y, z` — the order Requirement 15 already lists a GeoPose quaternion in. Naming a registered CRS as `EPSG` plus its code is the form OGC Moving Features already uses for a named CRS, so an implementation of both standards keeps one vocabulary.

**3. State where an Advanced pose is.** The Advanced class has no `position` member, and the standard does not say what places the pose instead. One sentence resolves it: *an Advanced pose is located at the origin of the frame its `frameSpecification` names.* Under the registered LTP-ENU frame above, that origin is the tangent point the frame's own parameters give, so the placement is read from members the document already carries. This also makes the Advanced and Basic-Quaternion documents of a pose mutually convertible without loss, which is a property worth having in a standard that offers both.

**4. Resolve the outer-versus-inner contradiction in favour of the requirement.** Requirement 17 is titled *Expression of outer frame* and the Advanced schema advertises a flexible outer frame; the Clause 4.2.7/4.2.8 overview sentence says the two classes differ in the inner frame. Whichever reading the SWG intends, the other text should be corrected, since conformance is tested against the requirement while implementers read the overview first.

Points 1 through 3 are implemented and shipping in MobilityDB, and the documents they produce validate against the unmodified normative schemas in continuous integration. That is offered as evidence the proposal is implementable rather than as a claim it is the only possible resolution: an implementation that adopts these four points interoperates with MobilityDB by construction, and one that does not is left where GeoPose 1.0 leaves it, conformant and unable to agree on a position.

## Hazards

These are GeoPose-specific issues that surface during implementation:

1. **Quaternion sign convention (the double cover).** `q` and `-q` represent the same rotation. Naive byte-cmp or hash treats them as different. Comparisons canonicalise (force `W ≥ 0`) before byte-level compare.
2. **SLERP near identity or antipode.** Floating-point catastrophic cancellation when the two quaternions are very close (`asin` near 0) or near opposite (`asin` near π). The implementation falls back to LERP+normalise when `|q1·q2| > 0.9995` and flips one quaternion when the dot product is negative (shortest-path interpolation).
3. **Normalisation drift in long sequences.** Every interpolation step accumulates ~1e-16 of error in `|q|`. Over a million-instant trajectory this matters. Renormalisation happens on construction; long-running compositions can call `pose_normalize()` (SQL `poseNormalize`) explicitly.
4. **Frame composition under non-Cartesian outer frames.** When transforming a WGS-84 ECEF pose to a local-tangent-plane at point P, the orientation must be rotated by the local frame's orientation relative to ECEF, not just translated.
5. **Mixed conformance classes in `poseset`.** `Pose{Basic-YPR}` and `Pose{Basic-Quaternion}` can represent the same orientation but compare unequal if stored separately. The implementation canonicalises to a single internal form (always quaternion) on input, at the cost of some YPR round-trip noise.

## Architectural decisions

- **Internal storage canonicalisation: always quaternion.** Convert from YPR on input, decompose to YPR on output. Quaternion-only is simpler and matches GeoPose's recommended interpolation, at the cost of some YPR round-trip noise (typically below 1 degree per round-trip at single-precision angle inputs, well below GeoPose's mandated tolerance).
- **No external library vendored.** Quaternion math is small enough (~300 LOC at full implementation) to own.
- **Position-only indexing.** Bounding boxes use position only; orientation is not indexed.
- **SRID as outer-frame proxy for the Basic classes.** The GeoPose JSON boundary accepts SRID 4326 and 4979 (or 0, treated as geographic); a Series instead anchors an LTP-ENU frame at its first instant, as the standard requires.
- **The class follows the data, not a flag.** A single instant emits a Basic document, a sequence a Series, and equal spacing selects Regular over Irregular. Nothing is asked of the caller that the value already determines.
- **`parameters` carries what the enumerations cannot.** The standard's `TransitionModel` literals do not distinguish step from discrete interpolation, and Requirement 9 leaves `parameters` free, so the exact interpolation is named there — the document stays conformant and the round trip stays lossless.

## See also

- Full reference: the Temporal Poses chapter of the [MobilityDB manual](https://mobilitydb.github.io/MobilityDB/master/). API reference: the [Doxygen index](https://mobilitydb.github.io/MobilityDB/master-dev/).
- [Standards conformance in MobilityDB](Standards-Conformance-in-MobilityDB) — the stance this page's resolutions follow, and the other standards it governs.
- The other standards pages, whose findings are of the same class: [Implementing OGC API — Moving Features in MobilityDB](Implementing-OGC-API-Moving-Features-in-MobilityDB) and [Extending GeoParquet in MobilityDB](Extending-GeoParquet-in-MobilityDB).
- Companion pages: [Generalizing PostgreSQL JSON types in MobilityDB](Generalizing-PostgreSQL-JSON-types-in-MobilityDB), [Generalizing h3-pg types in MobilityDB](Generalizing-h3-pg-types-in-MobilityDB), [Generalizing pgPointCloud types in MobilityDB](Generalizing-pgPointCloud-types-in-MobilityDB).
- OGC GeoPose v1.0: <https://www.ogc.org/standards/geopose/>.
