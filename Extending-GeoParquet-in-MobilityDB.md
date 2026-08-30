# Extending GeoParquet in MobilityDB

[TemporalParquet](https://github.com/MobilityDB/MobilityLakehouse/blob/main/spec/temporalparquet.md) is the open file format of the [MobilityLakehouse](https://github.com/MobilityDB/MobilityLakehouse): a Parquet footer-metadata convention, modelled on [GeoParquet](https://geoparquet.org/), that makes MobilityDB temporal columns self-describing and portable. A file is plain Parquet, readable by any Parquet tool, and its `key_value_metadata` carries a `temporal` key describing each temporal column beside GeoParquet's `geo`.

This page is the GeoParquet counterpart of [Generalizing OGC GeoPose in MobilityDB](Generalizing-OGC-GeoPose-in-MobilityDB) and [Implementing OGC API — Moving Features in MobilityDB](Implementing-OGC-API-Moving-Features-in-MobilityDB). It records what the extension claims, how that claim is checked, and every place where GeoParquet as published is inconsistent with itself or with the layer beneath it, each with a proposed correction. Every claim below is measured against the published artifacts — the specification text, the JSON schema published beside it, and the Parquet format's own geospatial definitions.

## Conformance status

GeoParquet is developed by an [OGC Standards Working Group](https://www.ogc.org/standards-working-gr/geoparquet-swg-geoparquet-swg/) and, in its own words, is *"on the path to be an OGC standard"*; the current release is still *"pending OGC approval"*. Three artifacts are in play at once, and they do not say the same thing:

| artifact | what it defines | state |
|---|---|---|
| [GeoParquet 1.1.0](https://geoparquet.org/releases/v1.1.0/) | the `geo` key, including `covering.bbox` for per-row bounds | the version deployed in the wild |
| [GeoParquet 2.0.0-rc.1](https://github.com/opengeospatial/geoparquet/tree/v2.0.0-rc.1) | guidance for the Parquet `GEOMETRY`/`GEOGRAPHY` logical types | release candidate; **`covering` is gone** |
| [Parquet format 2.12.0 geospatial definitions](https://github.com/apache/parquet-format/blob/apache-parquet-format-2.12.0/Geospatial.md) | `GEOMETRY`/`GEOGRAPHY` logical types and `GeospatialStatistics` | the layer 2.0 points at for per-column statistics |

**There is no executable test suite.** The `opengeospatial` organisation publishes `ets-*` repositories — `ets-geopose10` among them — and there is none for GeoParquet, so a claim cannot be certified by running a suite the way a GeoPose claim can. What replaces it is schema validation of the metadata plus the file remaining readable by ordinary Parquet tooling.

**What MobilityDB claims here is composition, not conformance.** TemporalParquet does not claim to be GeoParquet and a file of trajectories is not a GeoParquet file, so there is no conformance claim over GeoParquet to make. The claim is narrower and checkable: *a valid GeoParquet file that gains a `temporal` key and covering columns is still a valid GeoParquet file.* That is three guarantees, stated in the [conformance criteria](https://github.com/MobilityDB/MobilityLakehouse/blob/main/spec/conformance.md):

- **Non-interference** — the file's `geo` metadata still validates, its geometry columns are unchanged, and a GeoParquet reader returns what it returned before.
- **No shadowing** — `temporal` never writes inside `geo`, redefines nothing GeoParquet defines, and names no column GeoParquet names.
- **Additivity** — a reader ignoring `temporal` sees exactly the file it would see without the key.

GeoParquet sanctions the shape directly: *"additional implementation-specific fields (e.g. library name) MAY be present, and readers should be robust in ignoring those"*, with GDAL's `gdal:schema` key as the working precedent. 2.0.0-rc.1 strengthens it into a rule for implementations, which *"SHOULD NOT reject metadata with unknown fields"*.

## What backs the claim

- [`spec/temporalparquet.md`](https://github.com/MobilityDB/MobilityLakehouse/blob/main/spec/temporalparquet.md) — the `temporal` key: one entry per temporal column carrying `base_type`, `subtype`, `interpolation`, `srid`, `geodetic`, `has_z`, `encoding_version`.
- [`spec/covering-columns.md`](https://github.com/MobilityDB/MobilityLakehouse/blob/main/spec/covering-columns.md) — the primitive bounds materialised beside each value, which are what actually prunes.
- [`tools/check_geoparquet_noninterference.py`](https://github.com/MobilityDB/MobilityLakehouse/blob/main/tools/check_geoparquet_noninterference.py) — reads a file's metadata, validates its `geo` against the GeoParquet schema, and reports any column name claimed by both keys. Non-interference and no-shadowing are checked rather than promised.
- The MEOS catalog's `temporalCovering` descriptor — the covering schema per temporal type is generated from it, so every binding emits the same columns for the same type rather than each hand-writing them.

## Composing with GeoParquet

The two formats describe different things: GeoParquet describes a column of geometries, TemporalParquet a column of values that vary over time. They sit in the relation MobilityDB has to PostGIS — a user keeps their geometry columns and the tools that read them, and gains temporal columns beside them without either changing. The layering is the type algebra's: TemporalParquet is to GeoParquet what `Temporal<T>` is to `T`.

Two facts make the separation structural rather than a choice. A temporal value is MEOS-WKB in a `BYTE_ARRAY`, and GeoParquet's `encoding` admits `WKB` and the six single-geometry encodings in 1.1 and `"WKB"` alone in 2.0, where a geometry column additionally *"MUST be stored using the `BYTE_ARRAY` parquet type, with either a `GEOMETRY` or `GEOGRAPHY` logical type"*. A temporal column is neither. And `covering` is a member of a *geometry* column's metadata, so a temporal column's bounds have nowhere to live inside `geo` — which is why they are declared in `temporal`, using GeoParquet's own mapping shape.

**The format does not make every file qualify as GeoParquet** by materialising a geometry column derived from its trajectories. That duplicates what the temporal value already holds and obliges every writer to keep the duplicate consistent, for a label — the same reason MobilityDB does not shadow every `tgeompoint` with a `geometry` column so a table can be called a PostGIS table. A file whose columns are all `tint` or `tfloat` has nothing spatial in it and is not a GeoParquet file, correctly.

## Resolving what the standard leaves open

| Point | Resolution | Why |
|---|---|---|
| Where a temporal column's bounds are declared | in `temporal`, using GeoParquet's `covering.bbox` mapping shape with `tmin`/`tmax` beside the spatial bounds | `covering` is a member of a geometry column's metadata, and a temporal column is not a geometry column |
| Which version's shape to follow | the 1.1.0 `covering.bbox` mapping | it is the shape deployed in the wild, and it survives 2.0 as a private convention because 2.0 tells readers not to reject unknown fields |
| Whether a file must also be GeoParquet | no; composition is claimed, identity is not | a file with no geometry column has no GeoParquet vocabulary to satisfy |
| Which antimeridian convention the covering uses | the unwrapped one: MobilityDB emits `xmin <= xmax` always | measured, below — so the plain conjunctive predicate is correct on every row a MobilityDB writer produces |
| What a crossing value costs | it does not prune | its covering spans nearly the whole longitude range; a writer wanting pruning there splits the value at the antimeridian and materialises one row per part |

**The antimeridian resolution is measured, not assumed.** A trajectory from 179 E to −179 E, put through `tspatial_to_stbox`:

```
crossing 179 -> -179      -> xmin=-179.0000 xmax=179.0000  width=358.0  wrapped(xmin>xmax)=no
CONTROL: ordinary 4 -> 5  -> xmin=4.0000    xmax=5.0000    width=1.0    wrapped(xmin>xmax)=no
```

MobilityDB takes a plain minimum and maximum, so it never emits the wrapped form that [RFC 7946 section 5](https://tools.ietf.org/html/rfc7946#section-5) defines and that GeoParquet's covering clause declares unsupported. The box is conservative and correct; it over-covers rather than dropping anything. What it costs is pruning, which is a limitation to document rather than a defect to fix.

## Questions for the GeoParquet Standards Working Group

Each is reproduced from the published artifacts, and the count is five. They are grouped by which artifact carries the problem, because that decides who can fix it.

### The 1.1.0 covering

**1. The covering cannot name the third dimension its own bounding-box column is allowed to carry.** The Bounding Box Columns clause says

> For three dimensions the additional fields `zmin` and `zmax` MAY be present but are not required. If `zmin` is present then `zmax` MUST be present and vice versa. If `zmin` and `zmax` are present, the ordering of the child fields MUST be `xmin`, `ymin`, `zmin`, `xmax`, `ymax`, `zmax`.

while the published schema gives `covering.bbox` a `required` of `xmin, xmax, ymin, ymax` and a `properties` of exactly those same four, and the covering clause says *"the second item in each element MUST be `xmin`, `ymin`, etc."* So a 3D bounding-box column is explicitly permitted and its Z bounds are unreachable through the very mapping whose purpose is to let a consumer find the columns by reading metadata rather than by guessing names.

*Proposed fix:* define `zmin` and `zmax` in `covering.bbox`, optional and mutually requiring, mirroring the rule the bounding-box column clause already states.

**2. A member `covering.bbox` does not define validates, and so does a typo of one.** Neither the `covering` object, nor its `bbox`, nor the column object sets `additionalProperties`. Measured against the published 1.1.0 schema with a Draft-7 validator:

| `covering.bbox` carries | verdict |
|---|---|
| the four defined members | valid |
| plus `zmin`/`zmax` | valid |
| plus `tmin`/`tmax` | valid |
| plus a typo, `tmni` | valid |
| **control:** `ymax` removed | **invalid** — `'ymax' is a required property` |

The control is what makes the row above it mean something: the validator is asserting, and it still admits a member with no defined meaning. Two writers can add the same name for different purposes and both files validate.

*Proposed fix:* `additionalProperties: false` once the defined set is complete, or a named register of covering members. Silence is what makes a deliberate extension indistinguishable from a misspelling.

**3. The covering is described as extensible and is schema-locked to one encoding.** The prose says

> The keys of the "covering" object MUST be a supported encoding. Currently the only supported encoding is "bbox"

while the schema gives `covering` a `required` of `["bbox"]` and a `properties` of `bbox` alone. A future encoding can therefore only ever be added *beside* `bbox`, never instead of it, and nothing names where an encoding becomes "supported".

*Proposed fix:* drop `bbox` from `required` while requiring at least one member, and name the register in which an encoding is listed.

**4. The covering technique is declared inapplicable to exactly the geometries the bounding-box clause tells a writer how to encode.** The covering clause says

> This technique to use the bounding box to improve spatial queries does not apply to geometries that cross the antimeridian. Such geometries are unsupported by this method.

while the Bounding Box Columns clause says the values *"follow the GeoJSON specification (RFC 7946, section 5), which also describes how to represent the bbox for geometries that cross the antimeridian"* — the representation in which `xmin > xmax`. So a conformant file may carry a wrapped covering, and nothing in the metadata says whether it does. A consumer cannot tell which convention to apply, and the difference is not a matter of speed: evaluating the ordinary conjunctive predicate against a wrapped covering of `xmin = 179.0, xmax = −179.0` over a query window of `x ∈ [179.5, 180.0]` returns no row, while the value it describes runs from 179 E to −179 E and does intersect that window.

The layer beneath already states the rule the covering lacks. Parquet's own bounding box says

> For the X values only, xmin may be greater than xmax. In this case, an object in this bounding box may match if it contains an X such that `x >= xmin` OR `x <= xmax`. This wraparound occurs only when the corresponding bounding box crosses the antimeridian line.

*Proposed fix:* adopt that sentence for `covering.bbox`, so a consumer knows the wrapped form is admissible and how to read it — or state that a covering MUST NOT use it, so a consumer knows it is not.

### The 2.0 line

**5. `covering` disappears without a statement about what replaces it.** The string `covering` occurs five times in the 1.1.0 specification and zero times in 2.0.0-rc.1, and the 2.0 column schema lists `encoding, geometry_types, crs, edges, orientation, bbox, epoch` — no `covering`. The Overview states the direction — Parquet 2.11 *"specifies geospatial types and statistics"* and 2.0 *"provides guidance for geospatial tools to implement Parquet Geometry and Geography types"* — but no clause tells a writer maintaining files for both lines whether `covering` is deprecated, relocated, or simply out of scope.

*Proposed fix:* one sentence in the 2.0 document stating that per-row bounds are `GeospatialStatistics` in the Parquet column metadata, and that a 1.1 `covering` remains readable as the unknown field 2.0's compatibility rule already tells implementations not to reject.

## A proposal for the Standards Working Group

The five questions divide by who can answer them. Questions 1 through 4 are the GeoParquet SWG's, and they are the ones an implementer must not resolve alone: a schema defect patched privately produces files that validate against nobody else's copy, which is the interoperability failure a published schema exists to prevent. Question 5 is editorial. The resolution that matters most to a temporal lakehouse is addressed to neither, because the mechanism has moved.

What follows is the resolution MobilityDB adopts, offered as a candidate. Each is the smallest edit that closes its point, and none invalidates a file already written.

**1. A temporal statistic in the Parquet column metadata.** This is the one that matters, and it is addressed to Apache Parquet rather than to GeoParquet, because 2.0's own Overview points there for per-column statistics. A temporal column is a `BYTE_ARRAY` whose byte-wise minimum and maximum are meaningless — exactly the condition that makes `GeospatialStatistics` necessary for a geometry column — so the ask is the same structure for a temporal one:

    struct TemporalStatistics {
      1: required i64 tmin;   // microseconds since the Unix epoch, UTC
      2: required i64 tmax;
    }

optional in `ColumnMetaData` beside `geospatial_statistics`. A time predicate then prunes row groups natively, with no covering columns, no convention and no metadata key of anyone's design.

**The evidence that this is not a new idea is Parquet's own material.** Its `BoundingBox` already carries an optional fourth dimension, and the specification already names time as one of its meanings:

> M values are an opportunity for a geospatial instance to track a value in a fourth dimension. These values can be used as a linear reference value (e.g., highway milepost value), **a timestamp**, or some other value as defined by the CRS.

```thrift
struct BoundingBox {
  1: required double xmin;  2: required double xmax;
  3: required double ymin;  4: required double ymax;
  5: optional double zmin;  6: optional double zmax;
  7: optional double mmin;  8: optional double mmax;
}
```

So a bounded time dimension is already admissible in a Parquet bounding box; what is missing is a home for one on a column whose logical type is not `GEOMETRY` or `GEOGRAPHY`. A spatiotemporal MobilityDB value is exactly the case: its bounds are `xmin xmax ymin ymax [zmin zmax] tmin tmax`, which is `BoundingBox` with `mmin`/`mmax` read as time.

**2. Define `zmin`/`zmax` in `covering.bbox`** (question 1), optional and mutually requiring, in the order the bounding-box column clause already fixes.

**3. Close the covering object, or name its register** (questions 2 and 3): `additionalProperties: false` on `covering.bbox` once its member set is complete, `bbox` dropped from `covering`'s `required` with at least one member required, and a named register where a further encoding is listed.

**4. State the antimeridian convention a covering uses** (question 4), by adopting Parquet's own wraparound sentence, or by forbidding the wrapped form outright. Either answer is usable; the absence of one is not.

**5. Admit `tmin` and `tmax` in `covering.bbox`** — the compatible near-term candidate, and the smallest useful extension of GeoParquet's own vocabulary. It applies to the 1.1 line, where `covering` exists, and it is what makes a spatial-and-temporal pruning predicate expressible in GeoParquet itself. It is additive by construction: a consumer reading only the four defined members sees exactly the 1.1.0 structure it expects, and question 2 shows the schema already accepts the bytes — so this is a *definition* of members that validate today and mean nothing, not a relaxation of anything.

Resolutions 4 and 5 are what TemporalParquet implements: the temporal covering is declared in the `temporal` key in this shape, and the covering MobilityDB writes is never wrapped, which the measurement above establishes. That is offered as evidence the proposal is implementable rather than as a claim it is the only possible resolution.

## See also

- [MobilityLakehouse](https://github.com/MobilityDB/MobilityLakehouse) — the TemporalParquet and covering-columns specifications, the conformance criteria, the non-interference check and runnable examples.
- [Generalizing OGC GeoPose in MobilityDB](Generalizing-OGC-GeoPose-in-MobilityDB) and [Implementing OGC API — Moving Features in MobilityDB](Implementing-OGC-API-Moving-Features-in-MobilityDB) — the companion pages, whose findings are of the same class: a standard whose own published artefacts disagree.
- [Standards conformance in MobilityDB](Standards-Conformance-in-MobilityDB) — the stance all three pages follow.
- [GeoParquet](https://geoparquet.org/) · [Parquet geospatial definitions](https://github.com/apache/parquet-format/blob/apache-parquet-format-2.12.0/Geospatial.md)
