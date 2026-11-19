# Implementing OGC API — Coverages in MobilityDB

[MobilityAPI](https://github.com/MobilityDB/MobilityAPI) publishes a raster collection as a coverage of [OGC API — Coverages — Part 1: Core](https://docs.ogc.org/DRAFTS/19-087.html) (OGC 19-087, version 1.0.0rc4, a Candidate SWG Draft). A raster collection is registered over an existing table, which holds a period column (`tstzspan`) and a raster column, and the tier only reads it. The rows of one period are the tiles of one raster. MobilityDB joins them with `rasterUnion`, clips them to the requested bounds and bands, and writes them with `asTIFF` or `asCoverageJSON`.

This page is the Coverages counterpart of [Implementing OGC API — Moving Features in MobilityDB](Implementing-OGC-API-Moving-Features-in-MobilityDB). It states what MobilityAPI declares, what backs it, and the points the draft leaves open. Each point is measured against the published draft and the repository [`opengeospatial/ogcapi-coverages`](https://github.com/opengeospatial/ogcapi-coverages). OGC publishes no schemas for Coverages at <https://schemas.opengis.net/ogcapi/>.

## What MobilityAPI declares

Six classes of the draft: `core`, `subsetting-spatial`, `subsetting-temporal`, `field-selection`, `geotiff` and `coveragejson`.

A coverage answers one period:

- a `datetime` selecting exactly one period answers that period;
- no `datetime` answers the latest period, which the `Content-Datetime` header names;
- a `datetime` meeting several periods is refused, and the refusal names them, since GeoTIFF has no time axis and a CoverageJSON coverage is written from one raster.

`bbox` and `subset` clip the coverage, and the answer's `Content-Bbox` header states the bounds it covers. `properties` selects bands. `Accept` selects the encoding: GeoTIFF when the client states no preference, and 406 when it admits neither encoding. A request needing a function that MobilityDB does not state over the collection's raster type is refused, and the refusal names the function.

## What backs the claim

`coverage_live_test.go` registers a raster series over a table it creates, in the fixture database the continuous-integration run of MobilityAPI loads. The series has two tiles valued 1 and 2 in January and one valued 5 in February. The test asserts:

- that registration refuses a table whose columns do not fit;
- the description: a coverage link for each encoding, the spatial and temporal extents, and the schema;
- that the latest coverage opens as a GeoTIFF;
- that the January coverage is a 4 × 2 CoverageJSON grid;
- the clipped and subset coverages and their `Content-Bbox`;
- each refusal of an `Accept` that admits neither encoding;
- that the refusal of a `datetime` meeting both periods names them;
- that the conformance declaration names each class;
- that removing the collection leaves its table.

## Points the draft leaves open

### 1. The class identifiers are written two ways

The published draft writes every identifier under `https://www.opengis.net/spec/ogcapi-coverages-1/1.0/conf/`: 132 of them, and none under `http://`. It names the classes `field-selection`, `subsetting-spatial` and `subsetting-temporal`.

The OpenAPI document in the repository, `standard/openapi/ogcapi-coverages-1.bundled.json`, together with its conformance response, writes them under `http://` and with older names: `fieldselection`, `subsetting` and `scaling`.

OGC's executable test suite for the standard, [`ets-ogcapi-coverages10`](https://github.com/opengeospatial/ets-ogcapi-coverages10), checks the core class as `http://www.opengis.net/spec/ogcapi-coverages-1/1.0/conf/core`. It compares strings for equality (`ConformanceClass.byConformanceClass`), so a server declaring only the draft's `https` identifier fails its conformance test.

OGC's naming policy, [OGC 10-103r1](https://docs.ogc.org/pol/10-103r1.html), roots every specification element at `http://www.opengis.net/spec`. Every approved standard MobilityAPI declares writes its identifiers under `http://`, except [Common Part 2](Implementing-OGC-API-Common-in-MobilityDB), which writes them under `https://`.

*Resolution:* MobilityAPI declares each class under both schemes, keeping the draft's names: `http://…/conf/core` and `https://…/conf/core`, and likewise for the other five. `conformsTo` is a list, and a reader comparing either spelling finds the class. The draft's names are kept because they are its normative text; the older names occur only in a document generated beside it.

*Candidate for the standard:* one identifier per class, under the scheme the naming policy roots specification elements at, written alike in the conformance clause, the abstract tests, the OpenAPI document and the executable test suite.

### 2. CoverageJSON has one media type here, and EDR 1.1 has another

Wherever the draft names a CoverageJSON type, 49 times, it names `application/vnd.cov+json`, as [OGC CoverageJSON](https://docs.ogc.org/cs/21-069r2/21-069r2.html) requires. [EDR 1.1](Implementing-OGC-API-EDR-in-MobilityDB) names it `application/prs.coverage+json`. MobilityAPI writes `application/vnd.cov+json` on both, and the EDR page states why.

### 3. Two encodings of the OpenAPI document are not media types

In `ogcapi-coverages-1.bundled.json`, the LAS and LAZ encodings are keyed `vnd.las` and `vnd.laszip`, with no type before the slash. A media type is a type and a subtype, as in `application/vnd.las`, so a client generated from the document cannot request either one. MobilityAPI writes neither encoding.

*Candidate for the standard:* key them `application/vnd.las` and `application/vnd.laszip`.

## See also

- [Standards conformance in MobilityDB](Standards-Conformance-in-MobilityDB): the stance and the ledger.
- [Implementing OGC API — EDR in MobilityDB](Implementing-OGC-API-EDR-in-MobilityDB): the same raster collections, read along a point, a path or a region.
- [Implementing OGC API — Common in MobilityDB](Implementing-OGC-API-Common-in-MobilityDB): the classes a coverage collection is described by.
- OGC API — Coverages, Part 1 draft: <https://docs.ogc.org/DRAFTS/19-087.html>.
