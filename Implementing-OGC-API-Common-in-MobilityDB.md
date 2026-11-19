# Implementing OGC API — Common in MobilityDB

[MobilityAPI](https://github.com/MobilityDB/MobilityAPI) declares three classes of OGC API — Common, which every other OGC API it implements builds on:

- the core and the landing page of [Part 1: Core](https://docs.ogc.org/is/19-072/19-072.html) (OGC 19-072, version 1.0.0);
- the collections class of [Part 2: Geospatial Data](https://docs.ogc.org/is/20-024/20-024.html) (OGC 20-024, version 1.0).

Both standards are approved. These classes are the landing page, the API definition, the conformance declaration and the description of collections. Moving Features, Coverages and EDR describe their collections through them.

This page is the Common counterpart of [Implementing OGC API — Moving Features in MobilityDB](Implementing-OGC-API-Moving-Features-in-MobilityDB). It states what MobilityAPI declares, what backs it, and the points the two parts leave open, each measured against their published text and the repository [`opengeospatial/ogcapi-common`](https://github.com/opengeospatial/ogcapi-common).

## What MobilityAPI declares

| class | identifier MobilityAPI writes | abstract tests of the class |
|---|---|---|
| Part 1, core | `http://www.opengis.net/spec/ogcapi-common-1/1.0/conf/core` | 11: HTTP, and ten on query parameters |
| Part 1, landing page | `http://www.opengis.net/spec/ogcapi-common-1/1.0/conf/landing-page` | 6: the landing page, the API definition and the conformance declaration, each requested and validated |
| Part 2, collections | `http://www.opengis.net/spec/ogcapi-common-2/1.0/conf/collections` and `https://www.opengis.net/spec/ogcapi-common-2/1.0/conf/collections` | 9: the list of collections and the description of one |

## What backs the claim

`ats_common_test.go` holds a row per abstract test of the landing-page class, each naming its test and each request made through the routing table the service runs:

- `TestCommonLandingPage` (`root-op`, `root-success`) validates the landing page against the `landingPage` schema and reads its links to the API definition and the conformance declaration;
- `TestCommonAPIDefinition` (`api-definition-op`, `api-definition-success`) validates the API definition against the OpenAPI 3.0 schema, vendored in MobilityAPI's `openapi/`, and checks that schema refuses two documents that are not OpenAPI 3.0;
- `TestCommonConformanceDeclaration` (`conformance-op`, `conformance-success`) validates the conformance declaration against the `confClasses` schema and reads the classes of Part 1 in it.

The `landingPage`, `confClasses` and `link` schemas of the vendored Moving Features document state the constraints of Common's `landingPage.yaml`, `confClasses.yaml` and `link.yaml`: the same required members, of the same types.

No test is keyed to the abstract tests of Part 1's core or Part 2's collections. Tests of Moving Features Part 1 read the same resources: `TestATSSchemaCollectionDocuments` validates `/collections` and `/collections/{collectionId}`, which the abstract tests of `/conf/mf-collection` read by their identifiers, and `coverage_live_test.go` and `edr_live_test.go` read the description of a raster collection.

## Points the two parts leave open

### 1. Part 2 writes its identifiers under another scheme than Part 1

Part 1 writes every class identifier under `http://www.opengis.net/spec/ogcapi-common-1/1.0/conf/`, as do Moving Features Part 1 and EDR 1.1. Part 2, published on 2026-11-12, writes its own identifiers in the text and abstract tests under `https://`. It cites the class of Part 1 it builds on as `https://www.opengis.net/spec/ogcapi-common-1/1.0/conf/core`, a string Part 1 never writes. Part 2's OpenAPI document and its conformance response write the same classes under `http://`.

OGC's naming policy, [OGC 10-103r1](https://docs.ogc.org/pol/10-103r1.html), roots every specification element at `http://www.opengis.net/spec`, and OGC's executable test suites compare identifiers as strings.

*Resolution:* as for [Coverages](Implementing-OGC-API-Coverages-in-MobilityDB), MobilityAPI declares the class of Part 2 under both schemes, so that a reader comparing either spelling finds it. It declares the class of Part 1 under the one scheme Part 1 writes.

*Candidate for the standard:* one identifier per class, under the scheme the naming policy roots specification elements at. Part 2 would then cite Part 1's core as Part 1 writes it.

### 2. Two standards name the link to the conformance declaration differently

Common Part 1 places the landing page, the API definition and the conformance declaration in a class of their own, `http://www.opengis.net/spec/ogcapi-common-1/1.0/conf/landing-page`, apart from its core. The example conformance response in Part 1's OpenAPI document names that class a third way, `…/conf/landingPage`.

Its requirement `/req/landing-page/root-success` asks the landing page to link the conformance declaration under the relation type `http://www.opengis.net/def/rel/ogc/1.0/conformance`. [OGC API — Features — Part 1](https://docs.ogc.org/is/17-069r4/17-069r4.html), on which Moving Features builds, asks for the same link under `conformance` in its `/req/core/root-success`. Each is a SHALL.

*Resolution:* the landing page links the conformance declaration under both relation types. A client compares a relation type as a string, so each finds the link it looks for. MobilityAPI declares `landing-page` beside `core`.

*Candidate for the standard:* one relation type for the link across the OGC API standards, and one name for the class in Part 1's text, abstract tests and OpenAPI document.

## See also

- [Standards conformance in MobilityDB](Standards-Conformance-in-MobilityDB): the stance and the ledger.
- [Implementing OGC API — Moving Features in MobilityDB](Implementing-OGC-API-Moving-Features-in-MobilityDB), [Implementing OGC API — Coverages in MobilityDB](Implementing-OGC-API-Coverages-in-MobilityDB) and [Implementing OGC API — EDR in MobilityDB](Implementing-OGC-API-EDR-in-MobilityDB): the standards built on these classes.
- OGC API — Common Part 1: <https://docs.ogc.org/is/19-072/19-072.html>. Part 2: <https://docs.ogc.org/is/20-024/20-024.html>.
