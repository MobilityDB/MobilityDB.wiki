# MobilityDB Wiki

This wiki collects design notes and tutorials that are too long-form for the manual but useful to understand how MobilityDB's temporal and set types extend the underlying PostgreSQL / PostGIS / extension APIs.

## Building and contributing

* [Building MobilityDB and MEOS](Building-MobilityDB-and-MEOS) — source build instructions for both targets.
* [MobilityDB Regression Tests](MobilityDB-Regression-Tests) — how the test fixture runs and how to add cases.
* [Lifting a Function in MobilityDB](Lifting-a-Function-in-MobilityDB) — the canonical recipe for extending a base-type function to its temporal counterpart.
* [Datasets](Datasets) — sample datasets used in examples and benchmarks.

## Generalizing third-party types

These pages explain how a base type from a PostgreSQL extension is lifted into MobilityDB's set + temporal vocabulary, with worked examples comparing the original API to its `*set` and `t*` counterparts.

* [Generalizing PostgreSQL JSON types in MobilityDB](Generalizing-PostgreSQL-JSON-types-in-MobilityDB) — `jsonb` → `jsonbset` + `tjsonb`.
* [Generalizing h3-pg types in MobilityDB](Generalizing-h3-pg-types-in-MobilityDB) — Uber H3 cells → `h3index` + `h3indexset` + `th3index`.
* [Generalizing pgPointCloud types in MobilityDB](Generalizing-pgPointCloud-types-in-MobilityDB) — `pcpoint` / `pcpatch` → `pcpointset` / `pcpatchset` + `tpcpoint` / `tpcpatch`.
* [Generalizing OGC GeoPose in MobilityDB](Generalizing-OGC-GeoPose-in-MobilityDB) — OGC GeoPose v1.0 → `pose` + `poseset` + `tpose` (Basic conformance classes, JSON I/O landed; SLERP, frame transforms, derived scalars in flight).

## Native temporal types

Native MobilityDB types — design notes documenting current state and open work, not third-party-extension lifts.

* [Temporal Rigid Geometries (`trgeometry`)](Temporal-Rigid-Geometries-trgeometry) — moving rigid bodies (geometry + tpose). Body-frame point sampling landed; OGC GeoPath JSON I/O, SLERP coupling, snapshot-at-time, collision-time queries in flight.

## Algorithms and data structures

* [Weighted Local Outlier Factor in PostGIS](Weighted-Local-Outlier-Factor-in-PostGIS) — the LOF implementation used in `lof()`.

## Design notes

Design notes document architectural decisions: the trade-offs considered, the option chosen, and why. They are the durable record of decisions that would otherwise live only in PR threads.

* [Design note — `tpcbox` vs `stbox + pcid`](Design-note-stbox-vs-tpcbox) — should the pgPointCloud bounding box collapse into STBox? Decision: keep separate, with an implicit cast and layout-compatibility static assertions.
* [Design note — MobilityAPI: backend-agnostic refactor](MobilityAPI-backend-agnostic-refactor) — removing the PyMEOS dependency so MobilityAPI can front MobilityDB or MobilityDuck interchangeably. Pending sign-off ([Discussion #835](https://github.com/MobilityDB/MobilityDB/discussions/835)).

## Community proposals

* [RFCs and Community Proposals](RFCs-and-Community-Proposals) — active Request for Comments documents (npoint portability, TemporalParquet, MEOS-API, pcpoint libpc exposure).

## Project

* [MobilityDB Project Steering Committee](MobilityDB-Project-Steering-Committe)
