# Implementing OGC API — Moving Features Part 4 in MobilityDB

[MobilityAPI](https://github.com/MobilityDB/MobilityAPI) implements the Continuous Query class of OGC API — Moving Features — Part 4: Stream Extension. A continuous query is registered over a collection of moving features, and its results are delivered as the records arrive: per window and per aggregation, over Server-Sent Events. Each result is computed by MEOS, the library under MobilityDB, as the stream is read.

This page is the Part 4 counterpart of [Implementing OGC API — Moving Features in MobilityDB](Implementing-OGC-API-Moving-Features-in-MobilityDB), which covers Part 1.

## The standard is not public

Part 4 is an unpublished draft of the Moving Features Standards Working Group. OGC's repository [`opengeospatial/ogcapi-movingfeatures`](https://github.com/opengeospatial/ogcapi-movingfeatures) holds Part 1 alone, and docs.ogc.org publishes no Part 4. No point of the draft can therefore be quoted here, and none is proposed for resolution. What MobilityAPI implements is recorded in its [`CONFORMANCE.md`](https://github.com/MobilityDB/MobilityAPI/blob/master/CONFORMANCE.md), keyed by the requirement numbers and identifiers of the draft it reads.

The working group's public summary of a newer draft is the FOSS4G 2026 workshop in [`opengeospatial/mf-swg`](https://github.com/opengeospatial/mf-swg/tree/master/workshop/FOSS4G_2026): "How to Extend API – Moving Features for Streaming Data". It describes a Continuous Query resource with `id`, `pubtime`, `target`, `filter` and `queryResult`. That is a different model from the `cquery` link object of the draft MobilityAPI reads.

## What MobilityAPI declares

One class: `http://www.opengis.net/spec/ogcapi-movingfeatures-4/1.0/conf/cquery`.

| requirement | what MobilityAPI answers | test |
|---|---|---|
| Req 1, `cquery_link` | the `cquery` link object carries `rel`, `queryId`, `href`, `channel`, `status` and `type` | `TestCqueryLinkShape` |
| Req 2, `window` | a result carries `windowStart` and `windowEnd`, the bounds of its window: `[start, end)` for a time window, `[start, end]` for a count window | `TestMeosWindowBounds` |
| Req 3, `window_tumbling` | fixed-duration windows that do not overlap | `TestMeosTumblingWindow` |
| Req 4, `window_hopping` | fixed-duration windows that overlap | `TestMeosHoppingWindow` |
| Req 5, `window_count` | windows over a count of records | `TestMeosWindowAggregate` |

The aggregations of a temporal property are `COUNT`, `SUM`, `AVG`, `MIN` and `MAX` over `TReal` and `TInt`, `COUNT` and `COUNT_DISTINCT` over `TText`, and `COUNT`, `ANY`, `ALL`, `COUNT_TRUE` and `COUNT_FALSE` over `TBoolean`.

Not exposed: the operations of the draft over a temporal geometry (`LENGTH`, `AREA`, `TO_TRAJ` and the rest of its Table 7), and the Kafka and WebSocket result channels.

## What backs the claim

`ats_part4_test.go` holds one row per requirement. Each row is keyed by the draft's number and identifier, read from `CONFORMANCE.md`, and names the test that reads the answer the requirement states. A requirement that `CONFORMANCE.md` records and no row holds fails the suite, and so does a row naming a test other than the one `CONFORMANCE.md` names. The window tests run MEOS over a stream of records they write down, and they assert the bounds and the values of every window. Continuous integration runs them with MEOS built from MobilityDB master.

When the draft is published, the rows and `CONFORMANCE.md` follow its numbering, and the points it leaves open are stated here with their resolutions.

## See also

- [Standards conformance in MobilityDB](Standards-Conformance-in-MobilityDB): the stance and the ledger.
- [Implementing OGC API — Moving Features in MobilityDB](Implementing-OGC-API-Moving-Features-in-MobilityDB): Part 1, which a continuous query reads the collections of.
