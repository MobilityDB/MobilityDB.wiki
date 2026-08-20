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
additive by construction: a file or document that carries the extension is still
a conformant instance of the base standard, and a consumer that knows nothing of
the extension reads it unchanged. An extension that requires its own reader is a
fork, not an extension.

## The ledger

| Standard | What MobilityDB does with it | State |
|---|---|---|
| [OGC GeoPose v1.0](Generalizing-OGC-GeoPose-in-MobilityDB) | implements; `pose`, `poseset`, `tpose` | six of eight conformance classes; five certifiable against the OGC test suite |
| [GeoParquet](https://geoparquet.org/) | extends, as TemporalParquet | files carry a `temporal` key beside GeoParquet's `geo`; the covering columns align to `covering.bbox` |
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

**The compliance rule this page holds the format to.** A TemporalParquet file
that carries geometry is a GeoParquet file: it carries the `geo` key, with its
columns and encoding as GeoParquet defines them, and adds `temporal` beside it.
Full compliance with the base standard is the default rather than an option a
writer may take, because the value of modelling the format on GeoParquet is that
GeoParquet's readers work.

**Where the specification stands against that rule.** The
[conformance criteria](https://github.com/MobilityDB/MobilityLakehouse/blob/main/spec/conformance.md)
state that a file *"may carry additional columns and GeoParquet's `geo` key; they
do not affect conformance"* — permitting the `geo` key rather than requiring it
of a file that carries geometry. Two further points are open in the same place:
the covering columns are materialised as primitive table columns, and whether
they are *also* declared through the `geo` key's `covering.bbox` member decides
whether a GeoParquet reader recognises them; and the geometry leaves of the
column encodings are structurally GeoArrow points without being declared as
such. Closing all three is what turns "modelled on GeoParquet" into "is
GeoParquet, extended".

## Related

- [Generalizing OGC GeoPose in MobilityDB](Generalizing-OGC-GeoPose-in-MobilityDB)
- [RFCs and Community Proposals](RFCs-and-Community-Proposals)
- [MobilityLakehouse](https://github.com/MobilityDB/MobilityLakehouse) — the specifications, conformance criteria and runnable examples
- [GeoParquet](https://geoparquet.org/) · [OGC GeoPose](https://www.ogc.org/standards/geopose/)
