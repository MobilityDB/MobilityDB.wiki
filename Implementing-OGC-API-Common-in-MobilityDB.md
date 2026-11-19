# Implementing OGC API — Common in MobilityDB

[MobilityAPI](https://github.com/MobilityDB/MobilityAPI) declares two classes of OGC API — Common, which every other OGC API it implements builds on:

- the core of [Part 1: Core](https://docs.ogc.org/is/19-072/19-072.html) (OGC 19-072, version 1.0.0);
- the collections class of [Part 2: Geospatial Data](https://docs.ogc.org/is/20-024/20-024.html) (OGC 20-024, version 1.0).

Both standards are approved. These classes are the landing page, the API definition, the conformance declaration and the description of collections. Moving Features, Coverages and EDR describe their collections through them.

This page is the Common counterpart of [Implementing OGC API — Moving Features in MobilityDB](Implementing-OGC-API-Moving-Features-in-MobilityDB). It states what MobilityAPI declares, what backs it, and the points the two parts leave open, each measured against their published text and the repository [`opengeospatial/ogcapi-common`](https://github.com/opengeospatial/ogcapi-common).

## What MobilityAPI declares

| class | identifier MobilityAPI writes | abstract tests of the class |
|---|---|---|
| Part 1, core | `http://www.opengis.net/spec/ogcapi-common-1/1.0/conf/core` | 11: HTTP, and ten on query parameters |
| Part 2, collections | `http://www.opengis.net/spec/ogcapi-common-2/1.0/conf/collections` and `https://www.opengis.net/spec/ogcapi-common-2/1.0/conf/collections` | 9: the list of collections and the description of one |

## What backs the claim

No test of MobilityAPI is keyed to an abstract test of Common. The resources those tests read are read by tests of Moving Features Part 1:

- `TestATSSchemaServiceDocuments` (`ats_schema_test.go`) validates the landing page and the conformance declaration against OGC's Moving Features schemas.
- `TestATSEveryRouteIsAClassOrAnExtension` (`ats_routes_test.go`) reads the API definition against the routes the service answers.
- `TestATSSchemaCollectionDocuments` validates `/collections` and `/collections/{collectionId}`, which the abstract tests of `/conf/mf-collection` read by their identifiers.
- `coverage_live_test.go` and `edr_live_test.go` read the description of a raster collection.

## Points the two parts leave open

### 1. Part 2 writes its identifiers under another scheme than Part 1

Part 1 writes every class identifier under `http://www.opengis.net/spec/ogcapi-common-1/1.0/conf/`, as do Moving Features Part 1 and EDR 1.1. Part 2, published on 2026-11-12, writes its own identifiers in the text and abstract tests under `https://`. It cites the class of Part 1 it builds on as `https://www.opengis.net/spec/ogcapi-common-1/1.0/conf/core`, a string Part 1 never writes. Part 2's OpenAPI document and its conformance response write the same classes under `http://`.

OGC's naming policy, [OGC 10-103r1](https://docs.ogc.org/pol/10-103r1.html), roots every specification element at `http://www.opengis.net/spec`, and OGC's executable test suites compare identifiers as strings.

*Resolution:* as for [Coverages](Implementing-OGC-API-Coverages-in-MobilityDB), MobilityAPI declares the class of Part 2 under both schemes, so that a reader comparing either spelling finds it. It declares the class of Part 1 under the one scheme Part 1 writes.

*Candidate for the standard:* one identifier per class, under the scheme the naming policy roots specification elements at. Part 2 would then cite Part 1's core as Part 1 writes it.

### 2. Part 1 places the landing page outside its core

The core class of Part 1 holds eleven abstract tests: HTTP, and ten on query parameters. The landing page, the API definition and the conformance declaration form a class of their own, `http://www.opengis.net/spec/ogcapi-common-1/1.0/conf/landing-page`, whose six abstract tests read them. The example conformance response in Part 1's OpenAPI document names that class a third way, `…/conf/landingPage`.

MobilityAPI serves all three resources and declares `core` alone, so its declaration does not name the class those resources belong to.

*Candidate for the standard:* name the class one way in the text, the abstract tests and the OpenAPI document.

## See also

- [Standards conformance in MobilityDB](Standards-Conformance-in-MobilityDB): the stance and the ledger.
- [Implementing OGC API — Moving Features in MobilityDB](Implementing-OGC-API-Moving-Features-in-MobilityDB), [Implementing OGC API — Coverages in MobilityDB](Implementing-OGC-API-Coverages-in-MobilityDB) and [Implementing OGC API — EDR in MobilityDB](Implementing-OGC-API-EDR-in-MobilityDB): the standards built on these classes.
- OGC API — Common Part 1: <https://docs.ogc.org/is/19-072/19-072.html>. Part 2: <https://docs.ogc.org/is/20-024/20-024.html>.
