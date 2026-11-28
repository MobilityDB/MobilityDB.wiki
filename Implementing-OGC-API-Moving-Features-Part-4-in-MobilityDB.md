# Implementing OGC API — Moving Features Part 4 in MobilityDB

[MobilityAPI](https://github.com/MobilityDB/MobilityAPI) answers continuous queries over moving features. A continuous query is registered once on a moving feature and runs until it is stopped. It reads a temporal property of the feature or its temporal geometry, transforms each record or aggregates the records of each window, and delivers its results as the feature's data arrives or is replayed. MEOS, the library under MobilityDB, computes every value a query answers.

This page is the Part 4 counterpart of [Implementing OGC API — Moving Features in MobilityDB](Implementing-OGC-API-Moving-Features-in-MobilityDB), which covers Part 1.

## The standard is not public

OGC holds no published draft of a Stream part. Its repository [`opengeospatial/ogcapi-movingfeatures`](https://github.com/opengeospatial/ogcapi-movingfeatures) holds Part 1 alone, and docs.ogc.org publishes no Part 4. MobilityAPI therefore declares no conformance class for it: its conformance declaration lists no `ogcapi-movingfeatures-4` class, a test fails if it ever does, and the API definition marks the continuous queries `x-mobilityapi-extension`.

What MobilityAPI implements is keyed by the requirements of the document titled "OGC API – Moving Features – Part 4: Stream Extension" (labelled YY-999), whose numbering of requirements 1 to 5 [`CONFORMANCE.md`](https://github.com/MobilityDB/MobilityAPI/blob/master/CONFORMANCE.md) follows.

The working group's public summary of a newer draft is the FOSS4G 2026 workshop in [`opengeospatial/mf-swg`](https://github.com/opengeospatial/mf-swg/tree/master/workshop/FOSS4G_2026): "How to Extend API – Moving Features for Streaming Data". It describes a Continuous Query resource with `id`, `pubtime`, `target`, `filter` and `queryResult`, a different model from the `cquery` link object of the document MobilityAPI reads.

## A proposal for the Stream part

[Continuous queries over moving features: a proposal for the Stream part of OGC API – Moving Features](https://github.com/MobilityDB/MobilityDB/blob/master/doc/contributing/mobilityapi/STREAM-PROPOSAL.md) states twelve requirements, for the Moving Features Standards Working Group to begin drafting the part from. It keeps requirements 1 to 5 of the YY-999 document and states as requirements 6 to 12 what that document leaves to the implementation. Each requirement carries its abstract test, how MobilityAPI answers it, and the test of MobilityAPI's suite that measures it, at MobilityAPI commit [`68b2b62`](https://github.com/MobilityDB/MobilityAPI/tree/68b2b62).

| requirement | what MobilityAPI answers | test |
|---|---|---|
| 1, `cquery_link` | the `cquery` link object carries `rel`, `queryId`, `href`, `channel`, `status` and `type`, a `topic` for a Kafka query, and an `alternate` link naming the WebSocket channel | `TestCqueryLinkShape`, `TestCqueryLinkGeometryScope` |
| 2, `window` | a result carries `windowStart` and `windowEnd`: `[start, end)` for a time window, `[start, end]` for a count window | `TestMeosWindowBounds` |
| 3, `window_tumbling` | fixed spans that do not overlap, aligned on their multiples | `TestMeosTumblingWindow` |
| 4, `window_hopping` | fixed spans advancing by a shorter hop | `TestMeosHoppingWindow` |
| 5, `window_count` | a fixed number of consecutive records | `TestMeosWindowAggregate` |
| 6, aggregations of a temporal property | `COUNT`, `SUM`, `AVG`, `MIN`, `MAX` over `TReal` and `TInteger`; `COUNT`, `COUNT_DISTINCT` over `TText`; `COUNT`, `ANY`, `ALL`, `COUNT_TRUE`, `COUNT_FALSE` over `TBoolean`; any other refused with 400 | `TestMeosWindowAggregate`, `TestMeosTextBoolAggregate` |
| 7, aggregations of a temporal geometry | `COUNT`; `LENGTH` travelled by a point, on the spheroid in metres for longitude and latitude; `LENGTH` and `AREA` that lines or polygons cover, each overlap counted once; `VOLUME`, the space-time volume; `TO_TRAJ`; `INTERSECT` with a `region` | `TestLiveGeometryWindowAggregates`, `TestLiveGeometryWindowShapes` |
| 8, what is not defined is refused | 400 naming the reason: an aggregation the type does not define, an unknown window or one without a positive size or hop, an `INTERSECT` without a region or with one that is no geometry | `TestLiveGeometryWindowShapes` |
| 9, lifecycle | `running` once registered; `DELETE` stops the query and ends every channel; `failed` when its computation fails; a subscriber after the stop is told it has ended | `TestRegistrySubmitBroadcastStop`, `TestSubscribeAfterStop`, `TestLivePropertyQueryHTTPCycleAndEvents` |
| 10, Server-Sent Events | one event per result at the `href` of the `cquery` link, its data the result as JSON | `TestLivePropertyQueryHTTPCycleAndEvents` |
| 11, further channels | a WebSocket at `.../queries/{queryId}/ws`, one text message per result; a Kafka topic, one record per result keyed by the query's id | `TestWebSocketDeliversResultsAndClosesWithTheQuery`, `TestKafkaTopicReceivesEveryResult`, `TestKafkaTopicRefusals` |
| 12, the engine is not part of the interface | a query runs in process on MEOS, or as a Flink or Kafka Streams job calling MEOS through JMEOS, and answers the same; an engine that cannot run a query refuses it | `TestEngineForRouting`, `TestMeosTransform` |

The proposal closes on the points it leaves to the drafting group, each with the reading MobilityAPI applies: the `registered` state of the YY-999 lifecycle, the definition and unit of `VOLUME`, `AREA` and `LENGTH` of a window of shapes as what the feature covers, the operand of `INTERSECT`, the refusal of `LENGTH` and `AREA` of lines and polygons in longitude and latitude, the units of a window, one aggregation per query, and three editorial corrections of the YY-999 document.

## What backs the claim

`ats_part4_test.go` holds one row per requirement of `CONFORMANCE.md`, keyed by the draft's number and identifier, and names the test that reads the answer the requirement states. A requirement that `CONFORMANCE.md` records and no row holds fails the suite, and so does a row naming a test other than the one `CONFORMANCE.md` names. The window tests run MEOS over a stream of records they write down and assert the bounds and the values of every window; the live tests read the answers over HTTP from a service backed by MobilityDB. Continuous integration runs them with MEOS built from MobilityDB master. Section 5 of [MobilityAPI and the OGC API Standards](https://github.com/MobilityDB/MobilityDB/blob/master/doc/specs/mobilityapi-ogc-api.md) v2.1.0 is the user document of the continuous queries.

## See also

- [Standards conformance in MobilityDB](Standards-Conformance-in-MobilityDB): the stance and the ledger.
- [Implementing OGC API — Moving Features in MobilityDB](Implementing-OGC-API-Moving-Features-in-MobilityDB): Part 1, whose collections a continuous query reads.
