# Standards conformance in MobilityDB

MobilityDB implements standards other people write, and extends two of them.
This page carries the stance that governs that work and the state of each
standard it applies to. The per-standard detail lives on its own page; what is
here is the policy and the ledger.

## The stance

A standard that is ambiguous, silent, inconsistent or self-contradictory at a
point still has to be implemented, and the choice made at that point decides
whether two implementations interoperate. MobilityDB resolves such a point by a
standing rule rather than case by case.

1. **A normative requirement outranks descriptive prose.** Where an overview
   sentence and a numbered requirement disagree, the requirement is what
   conformance is tested against.
2. **Where the standard is silent, the OGC Moving Features answer to the same
   question is adopted.** MobilityDB implements both, and one vocabulary across
   the two keeps a value that round-trips through either encoding identical.
3. **Where neither speaks, the resolution is the one that is best semantically**
   — chosen for what the data means, not for what is cheapest to implement — and
   it is recorded with its reasoning.

The resolution is then **published as a candidate the standards body can
adopt**: the gap quoted from the standard as it stands, the resolution, its
semantic justification, and the shipping implementation as evidence it is
implementable. A working group given a concrete candidate can adopt, amend or
reject it; a working group given a complaint has to do the design itself.

**The strongest evidence is the body's own material.** A standard's reference
data, conformance suite and examples often already implement the resolution its
prose omits, which turns a proposal from an idea into a statement of what the
material does. The GeoPose conformance suite's sample documents write their
frame `parameters` as a query string under the authority `/geopose/1.0` — the
form proposed on that page — and name one pair of frames two different ways
across three samples, which is the evidence the unregistered-vocabulary question
rests on.

**Extending a standard binds harder than implementing one.** Where MobilityDB
adds to someone else's format rather than merely reading it, the extension is
additive by construction: it never invalidates an instance of the base standard,
never redefines what that standard defines, and a consumer knowing nothing of
the extension reads what it always read. An extension needing its own reader is
a fork. What the rule does *not* demand is that every artefact carrying the
extension also be an instance of the base standard — an extension describing
something the base standard has no vocabulary for composes with it rather than
being it.

## The ledger

| Standard | What MobilityDB does with it | State |
|---|---|---|
| [OGC GeoPose v1.0](Generalizing-OGC-GeoPose-in-MobilityDB) | implements; `pose`, `poseset`, `tpose` | six of eight conformance classes; five certifiable against the OGC test suite |
| [GeoParquet](https://geoparquet.org/) | composes with it, as TemporalParquet | a `temporal` key sits beside `geo` and never disturbs it; the temporal covering mirrors `covering.bbox` and adds `tmin`/`tmax` |
| OGC Moving Features / MF-JSON | implements | the vocabulary rule 2 above defers to |

## OGC GeoPose

The detail is on [its own page](Generalizing-OGC-GeoPose-in-MobilityDB): the
conformance table against the OGC test suite, the resolution table for every
point the standard leaves open, nine questions for the working group each quoted
from OGC 21-056r11, and a four-point proposal that closes the one gap an
implementer cannot resolve alone.

## GeoParquet and TemporalParquet

[TemporalParquet](https://github.com/MobilityDB/MobilityLakehouse/blob/main/spec/temporalparquet.md)
is the open file format of the
[MobilityLakehouse](https://github.com/MobilityDB/MobilityLakehouse): a Parquet
footer-metadata convention *"modelled directly on GeoParquet"* that makes
MobilityDB temporal columns self-describing and portable. A file is plain
Parquet, and its `key_value_metadata` carries a `temporal` key describing each
temporal column, which coexists with GeoParquet's `geo` key.

The extension is time. GeoParquet 1.1 defines a `covering.bbox` field per
geometry column, so that an engine can prune row groups and files on spatial
bounds without decoding a geometry.
[Covering columns](https://github.com/MobilityDB/MobilityLakehouse/blob/main/spec/covering-columns.md)
carry the same idea across the temporal axis: a spatial temporal column
materialises `xmin xmax ymin ymax [zmin zmax]` beside **`tmin tmax`** and `srid`,
a numeric one `vmin vmax` beside `tmin tmax`. A space-and-time predicate is then
a scalar chain over primitive columns, and it prunes on any Parquet engine with
no spatial extension present.

That temporal pair is what TemporalParquet proposes to GeoParquet: a `covering`
whose bounds span time as well as space. It is additive — a consumer reading
only `covering.bbox` sees exactly the GeoParquet 1.1 structure it expects.

**The claim is composition, not identity.** TemporalParquet does not claim to be
GeoParquet, and it does not need to. The two describe different things — a
column of geometries, and a column of values that vary over time — so they sit
in the relation MobilityDB has to PostGIS: a user keeps their geometry columns
and the tools that read them, adds temporal columns beside them, and neither
changes. GeoParquet sanctions this directly, since *"additional
implementation-specific fields (e.g. library name) MAY be present, and readers
should be robust in ignoring those"*, with GDAL's `gdal:schema` as the
precedent. The layering is the type algebra's: TemporalParquet is to GeoParquet
what `Temporal<T>` is to `T`.

What that claim owes, and what makes it checkable rather than asserted, is three
guarantees the
[conformance criteria](https://github.com/MobilityDB/MobilityLakehouse/blob/main/spec/conformance.md)
state:

- **Non-interference** — a valid GeoParquet file that gains a `temporal` key and
  covering columns is still a valid GeoParquet file, read the same way by the
  same tools.
- **No shadowing** — `temporal` never writes inside `geo`, redefines nothing
  GeoParquet defines, and names no column GeoParquet names.
- **Additivity** — a reader ignoring `temporal` loses nothing it had.

`tools/check_geoparquet_noninterference.py` in that repository holds a file to
the two of them that a file can satisfy on its own.

**What the format deliberately does not do** is make every file qualify as
GeoParquet by materialising a geometry column derived from its trajectories.
That duplicates what the temporal value already holds and obliges every writer
to keep the duplicate consistent, for a label — the same reason MobilityDB does
not shadow every `tgeompoint` with a `geometry` column so that a table can be
called a PostGIS table. A file whose columns are all `tint` or `tfloat` has
nothing spatial in it and is not a GeoParquet file, correctly.

**The candidate resolution offered to GeoParquet** follows from where the time
bounds live. `covering` is a member of a *geometry* column's metadata and holds
a mapping from each bound to the column carrying it, so a temporal column
declares its covering in `temporal` using that same shape, with `tmin` and
`tmax` beside the spatial bounds. Lifting those two names into GeoParquet's own
`covering.bbox` would make a spatial-and-temporal pruning predicate expressible
in GeoParquet itself — additive, compatible with every file already written, and
already implemented.

## Related

- [Generalizing OGC GeoPose in MobilityDB](Generalizing-OGC-GeoPose-in-MobilityDB)
- [RFCs and Community Proposals](RFCs-and-Community-Proposals)
- [MobilityLakehouse](https://github.com/MobilityDB/MobilityLakehouse) — the specifications, conformance criteria and runnable examples
- [GeoParquet](https://geoparquet.org/) · [OGC GeoPose](https://www.ogc.org/standards/geopose/)
