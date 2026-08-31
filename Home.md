# MobilityDB Wiki

This wiki collects design notes and tutorials that are too long-form for the manual but useful to understand how MobilityDB's temporal and set types extend the underlying PostgreSQL / PostGIS / extension APIs.

## Building and contributing

* [Building MobilityDB and MEOS](Building-MobilityDB-and-MEOS) — source build instructions for both targets.
* [MobilityDB Regression Tests](MobilityDB-Regression-Tests) — how the test fixture runs and how to add cases.
* [Lifting a Function in MobilityDB](Lifting-a-Function-in-MobilityDB) — the canonical recipe for extending a base-type function to its temporal counterpart.
* [Datasets](Datasets) — sample datasets used in examples and benchmarks.

## Generalizing third-party types

These pages explain how a base type from a PostgreSQL extension is lifted into MobilityDB's set and temporal vocabulary, with worked examples comparing the original API to its `*set` and `t*` counterparts.

* [Generalizing PostgreSQL JSON types in MobilityDB](Generalizing-PostgreSQL-JSON-types-in-MobilityDB) — `jsonb` becomes `jsonbset` and `tjsonb`.
* [Generalizing h3-pg types in MobilityDB](Generalizing-h3-pg-types-in-MobilityDB) — Uber H3 cells become `h3index`, `h3indexset`, and `th3index`.
* [Generalizing pgPointCloud types in MobilityDB](Generalizing-pgPointCloud-types-in-MobilityDB) — `pcpoint` and `pcpatch` become `pcpointset`, `pcpatchset`, `tpcpoint`, and `tpcpatch`.
* [Generalizing OGC GeoPose in MobilityDB](Generalizing-OGC-GeoPose-in-MobilityDB) — OGC GeoPose v1.0 becomes `pose`, `poseset`, and `tpose`. The same page is the GeoPose entry under [Standards](#standards).

## Native temporal types

Native MobilityDB types beyond the third-party-extension lifts.

* [Temporal Rigid Geometries (`trgeometry`)](Temporal-Rigid-Geometries-trgeometry) — moving rigid bodies as geometry plus tpose.

## Algorithms and data structures

* [Weighted Local Outlier Factor in PostGIS](Weighted-Local-Outlier-Factor-in-PostGIS) — the LOF implementation used in `lof()`.

## Design notes

Design notes describe the current architecture of specific design decisions.

* [tpcbox vs stbox](Design-note-stbox-vs-tpcbox) — why the pgPointCloud bounding box is a distinct type from STBox.

## Standards

[Standards conformance in MobilityDB](Standards-Conformance-in-MobilityDB) carries the stance on ambiguity in a standard and the ledger of every one MobilityDB implements or extends. Each standard has its own page, and the three below are peers: a conformance claim, the points the standard leaves open, and candidate resolutions addressed to its working group.

* [Generalizing OGC GeoPose in MobilityDB](Generalizing-OGC-GeoPose-in-MobilityDB) — all eight conformance classes, eleven questions for the standards working group, and a four-point proposal.
* [Implementing OGC API — Moving Features in MobilityDB](Implementing-OGC-API-Moving-Features-in-MobilityDB) — the Part 1 service tier, its Annex A suite, and nine issues in the standard.
* [Extending GeoParquet in MobilityDB](Extending-GeoParquet-in-MobilityDB) — TemporalParquet composed with GeoParquet, and five issues in the standard.

## Community proposals

* [RFCs and Community Proposals](RFCs-and-Community-Proposals) — Request for Comments documents for ecosystem-level proposals.

## Project

* [MobilityDB Project Steering Committee](MobilityDB-Project-Steering-Committe)
