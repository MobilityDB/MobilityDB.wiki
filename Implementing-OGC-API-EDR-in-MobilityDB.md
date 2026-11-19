# Implementing OGC API — Environmental Data Retrieval in MobilityDB

[MobilityAPI](https://github.com/MobilityDB/MobilityAPI) answers the queries of [OGC API — Environmental Data Retrieval — Part 1: Core](https://docs.ogc.org/is/19-086r6/19-086r6.html) (OGC 19-086r6, version 1.1) over a raster collection: the rasters of a series, one per period, read by MobilityDB along a point, a path or a region and written in CoverageJSON by `asCoverageJSON`. The tier holds no raster code of its own; every value is read in SQL.

This page is the EDR counterpart of [Implementing OGC API — Moving Features in MobilityDB](Implementing-OGC-API-Moving-Features-in-MobilityDB). It states what MobilityAPI declares, what backs it, and the points EDR 1.1 leaves open, each measured against the published artefacts: the standard's text in [`opengeospatial/ogcapi-environmental-data-retrieval`](https://github.com/opengeospatial/ogcapi-environmental-data-retrieval) and the OpenAPI document at <https://schemas.opengis.net/ogcapi/edr/1.1/openapi/>.

## What MobilityAPI declares

One class: `http://www.opengis.net/spec/ogcapi-edr-1/1.1/conf/core`.

It answers four queries of a raster collection, each over `GET`:

| query | geometry read | CoverageJSON domain written |
|---|---|---|
| `/collections/{collectionId}/position` | `POINT` | `Point`, or `PointSeries` over a span of time |
| `/collections/{collectionId}/trajectory` | `LINESTRINGM`, the M ordinate the seconds since the Unix epoch | `Trajectory` |
| `/collections/{collectionId}/area` | `POLYGON` | `Grid` |
| `/collections/{collectionId}/corridor` | `LINESTRING` and a width | `Grid` |

The description of a raster collection carries a `data_queries` member naming each query, its `variables` and, for the corridor, its `width_units`. A raster has no vertical axis, so `corridor-height` is read and not applied, which the corridor's `variables` state. The one output format is CoverageJSON, selected by `f`.

## What backs the claim

`edr_live_test.go` registers a raster series of two periods over a table it creates, in the fixture database the continuous-integration run of MobilityAPI loads, and reads every query against values it writes down: two tiles valued 1 and 2 in January, one valued 5 in February. It asserts the `data_queries` of the description, each query's domain type, grid size and values, a refusal (400) for each malformed request, and that the conformance declaration names the class.

## Points EDR 1.1 leaves open

### 1. EDR 1.1 and CoverageJSON name different media types

EDR 1.1 as published names CoverageJSON `application/prs.coverage+json`, and it does so consistently. Requirement `/req/covjson/definition` says

> 200-responses of the server SHALL support the following media types: `application/prs.coverage+json` for resources that include data content

Abstract test `/conf/covjson/definition` and the conventions clause name the same type. The OpenAPI document published beside it, `ogcapi-environmental-data-retrieval-1.bundled.json`, writes it on all 17 paths that answer CoverageJSON (32 response entries).

The standard that defines the format names another. [OGC CoverageJSON](https://docs.ogc.org/cs/21-069r2/21-069r2.html) (OGC 21-069r2) states:

> The CoverageJSON media type SHALL be `application/vnd.cov+json`

The draft of [OGC API — Coverages](Implementing-OGC-API-Coverages-in-MobilityDB) names `application/vnd.cov+json` in all 49 places it names a CoverageJSON type. Neither spelling is registered with IANA: the registry of `application` types lists 1831 entries, and neither is among them.

The EDR working group has since resolved the point toward CoverageJSON. Issue [#494](https://github.com/opengeospatial/ogcapi-environmental-data-retrieval/issues/494), closed on 2024-02-14, concluded that

> the media type should be the `vnd` version

The repository's `1.1.1` edition (OGC 19-086r8, not published at docs.ogc.org) carries `vnd.cov+json` in its requirement, abstract test, conventions and response fragment, but its bundled OpenAPI document still writes `prs.coverage+json` in all 32 places. The 1.2.0 bundles on the master branch name `vnd.cov+json` only.

*Resolution:* `application/vnd.cov+json`. The format's own standard defines its media type, and the EDR working group has adopted that type for the editions after 1.1. Rule 3 of the [stance](Standards-Conformance-in-MobilityDB) applies, since EDR 1.1 and CoverageJSON each speak, and they disagree. MobilityAPI writes `Content-Type: application/vnd.cov+json`, which its test asserts. Its EDR queries select their format by `f` and do not read `Accept`, so a client asking for either spelling gets the answer. A client that checks the `Content-Type` of the answer against EDR 1.1's spelling refuses it. This is why MobilityAPI does not declare `conf/covjson` of EDR 1.1: its requirement names the type MobilityAPI does not write.

*Candidate for the standard:* publish the 1.1.1 edition, and generate its OpenAPI document from the corrected fragment, so that every artefact of EDR names the type CoverageJSON defines.

### 2. The queries class is a set of optional operations

The requirements class `http://www.opengis.net/spec/ogcapi-edr-1/1.1/req/queries` lists eight queries: position, area, cube, trajectory, corridor, radius, items and locations. It also lists the instance resources. Each query requirement is a `MAY`, as `/req/queries/radius` writes it:

> the server MAY support the HTTP GET operation at the path `/collections/{collectionId}/radius`

So the class does not say whether a server answering four of the eight conforms to it. MobilityAPI answers four, and it declares the core alone. It does not declare `queries`, nor `collections`, whose `data_queries` it writes.

*Candidate for the standard:* state whether `conf/queries` is claimed by a server answering some of the queries. If it is, a client reads the queries a collection answers from its `data_queries`, which `/req/edr/rc-md-query-links` already requires. If it is not, state which queries the class requires.

## See also

- [Standards conformance in MobilityDB](Standards-Conformance-in-MobilityDB): the stance and the ledger.
- [Implementing OGC API — Coverages in MobilityDB](Implementing-OGC-API-Coverages-in-MobilityDB): the same raster collections, published as coverages.
- [Implementing OGC API — Common in MobilityDB](Implementing-OGC-API-Common-in-MobilityDB): the classes EDR's core and collections inherit.
- OGC API — EDR 1.1: <https://docs.ogc.org/is/19-086r6/19-086r6.html>. Schemas: <https://schemas.opengis.net/ogcapi/edr/1.1/openapi/>.
