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
| [OGC GeoPose v1.0](Generalizing-OGC-GeoPose-in-MobilityDB) | implements; `pose`, `poseset`, `tpose` | all eight conformance classes; the OGC test suite tests seven of them, and every class is optional |
| [OGC API — Moving Features Part 1](Implementing-OGC-API-Moving-Features-in-MobilityDB) | implements, as MobilityAPI | all 45 abstract tests of Annex A carry a test; there is no executable suite to certify against |
| [OGC API — Moving Features Part 4](Implementing-OGC-API-Moving-Features-Part-4-in-MobilityDB) | answers continuous queries, as MobilityAPI, declaring no class of an unpublished part | the twelve requirements of MobilityDB's proposal for the Stream part each carry a test, requirements 1 to 5 keyed by the YY-999 document |
| [OGC API — Common Parts 1 and 2](Implementing-OGC-API-Common-in-MobilityDB) | implements Part 1's core and landing page and Part 2's collections, as MobilityAPI | the six abstract tests of the landing page each carry a test; the core and the collections are read by the tests of Moving Features Part 1 and of the raster collections |
| [OGC API — Coverages Part 1](Implementing-OGC-API-Coverages-in-MobilityDB) | implements six classes of the 1.0.0rc4 draft over raster collections, as MobilityAPI | each class read by a live test; the draft writes its class identifiers under another scheme than OGC's test suite reads |
| [OGC API — EDR 1.1](Implementing-OGC-API-EDR-in-MobilityDB) | implements the core and four queries over raster collections, as MobilityAPI | each query read by a live test; CoverageJSON written as `application/vnd.cov+json`, which CoverageJSON defines, where EDR 1.1 writes `application/prs.coverage+json` |
| [OGC SensorThings API 2.0](Mapping-OGC-SensorThings-API-onto-MobilityDB) | maps its data model onto the temporal types: a Thing's HistoricalLocations onto a `tgeompoint`, `tgeometry` or `tpose`, a Datastream onto a `tfloat`, `tint`, `tbool` or `ttext` | not implemented; a read-only service of MobilityAPI claiming A.4, A.6 and A.1 is planned in [MobilityDB #4007](https://github.com/MobilityDB/MobilityDB/pull/4007); four points the standard leaves open, each with a candidate resolution |
| [GeoParquet](Extending-GeoParquet-in-MobilityDB) | composes with it, as TemporalParquet | a `temporal` key sits beside `geo` and never disturbs it; the temporal covering mirrors `covering.bbox` and adds `tmin`/`tmax` |
| OGC Moving Features / MF-JSON | implements | the vocabulary rule 2 above defers to |

## OGC GeoPose

The detail is on [its own page](Generalizing-OGC-GeoPose-in-MobilityDB): the
conformance table against the OGC test suite, the resolution table for every
point the standard leaves open, eleven questions for the working group each
quoted from OGC 21-056r11, and a four-point proposal that closes the one gap an
implementer cannot resolve alone.

## OGC API — Moving Features

The detail is on [its own page](Implementing-OGC-API-Moving-Features-in-MobilityDB):
what backs a conformance claim where no executable test suite exists, nine issues
in the standard each quoted from the published artifacts, what
[MobilityAPI](https://github.com/MobilityDB/MobilityAPI) does about each, and
seven candidate resolutions carrying the text a working group can adopt.

## OGC SensorThings API

The detail is on [its own page](Mapping-OGC-SensorThings-API-onto-MobilityDB):
how the SensorThings 2.0 data model maps onto MobilityDB's temporal types, the
OGC API — Common binding it shares with MobilityAPI, and four points the
standard leaves open. The interpolation of a Thing's positions and of a
Datastream's values between two observations is unstated, and the Locations of
one Thing at one instant are not explained when they share a space; each of
these is resolved by rule 2, from OGC Moving Features. The abstract test suite
tests the Abstract API through Create, Update and Delete, which every
requirement of that class makes conditional on the service modifying data; that
one is resolved by rule 1. Each carries a candidate resolution.

## GeoParquet and TemporalParquet

The detail is on [its own page](Extending-GeoParquet-in-MobilityDB):
[TemporalParquet](https://github.com/MobilityDB/MobilityLakehouse/blob/main/spec/temporalparquet.md)
is a Parquet footer-metadata convention that carries a `temporal` key beside
GeoParquet's `geo`, and the claim it makes is composition rather than identity —
a valid GeoParquet file that gains that key and its covering columns is still a
valid GeoParquet file. That page carries the three guarantees the claim owes and
the check that holds a file to them, the resolution table, five questions for
the working group each quoted from the published artifacts, and five candidate
resolutions. The one that matters most is addressed to Apache Parquet rather
than to OGC: a temporal statistic in the Parquet column metadata, beside the
`GeospatialStatistics` that a geometry column already gets, which is where
GeoParquet 2.0 points for per-column statistics.

## Related

- [Generalizing OGC GeoPose in MobilityDB](Generalizing-OGC-GeoPose-in-MobilityDB)
- [Implementing OGC API — Moving Features in MobilityDB](Implementing-OGC-API-Moving-Features-in-MobilityDB)
- [Implementing OGC API — Moving Features Part 4 in MobilityDB](Implementing-OGC-API-Moving-Features-Part-4-in-MobilityDB)
- [Implementing OGC API — Common in MobilityDB](Implementing-OGC-API-Common-in-MobilityDB)
- [Implementing OGC API — Coverages in MobilityDB](Implementing-OGC-API-Coverages-in-MobilityDB)
- [Implementing OGC API — EDR in MobilityDB](Implementing-OGC-API-EDR-in-MobilityDB)
- [Extending GeoParquet in MobilityDB](Extending-GeoParquet-in-MobilityDB)
- [Mapping OGC SensorThings API onto MobilityDB](Mapping-OGC-SensorThings-API-onto-MobilityDB)
- [RFCs and Community Proposals](RFCs-and-Community-Proposals)
- [MobilityLakehouse](https://github.com/MobilityDB/MobilityLakehouse) — the specifications, conformance criteria and runnable examples
- [GeoParquet](https://geoparquet.org/) · [OGC GeoPose](https://www.ogc.org/standards/geopose/) · [OGC SensorThings API](https://www.ogc.org/standards/sensorthings/)
