# RFCs and Community Proposals

Request for Comments documents for MobilityDB ecosystem proposals. Each RFC has a
GitHub Discussion for community sign-off and a branch in the main repository containing
the full proposal document.

## Active RFCs

| RFC | Topic | Discussion | Status |
|-----|-------|-----------|--------|
| **npoint portability** | Stable network location identifiers across OSM/pgRouting versions — proposes replacing pgRouting `rid` with `osm_way_id` so `tnpoint` trajectories survive map updates and are portable across organisations | [#863](https://github.com/MobilityDB/MobilityDB/discussions/863) | Open |
| **TemporalParquet** | Parquet footer convention for MobilityDB temporal types — defines a `temporal` metadata key (analogous to GeoParquet's `geo`) so temporal columns survive a Parquet export→import round-trip with structure intact | [#870](https://github.com/MobilityDB/MobilityDB/discussions/870) · Issue [#830](https://github.com/MobilityDB/MobilityDB/issues/830) · PR [#831](https://github.com/MobilityDB/MobilityDB/pull/831) (reference implementation) · PR [#911](https://github.com/MobilityDB/MobilityDB/pull/911) (spec doc) | Open |
| **MEOS-API** | Versioned JSON catalog for MEOS's C-library public API — ratifies `meos-api.json` as a stable, citable schema so language bindings (PyMEOS, JMEOS, meos-rs, …) can generate code from a single machine-readable source | [#920](https://github.com/MobilityDB/MobilityDB/discussions/920) · Issue [#836](https://github.com/MobilityDB/MobilityDB/issues/836) (history) · PR [#845](https://github.com/MobilityDB/MobilityDB/pull/845) | Open |
| **Temporal Data Lake** | Edge-to-cloud architecture for MobilityDB temporal data — standard pattern for storing and querying temporal data in a Parquet data lake, spanning edge ingest (MEOS / MobilityDuck) → TemporalParquet lake → cloud analytics (MobilitySpark) | [#913](https://github.com/MobilityDB/MobilityDB/discussions/913) | Open |
| **SQL Portability** | Portable named-function SQL dialect for the MobilityDB ecosystem — one `.sql` file that runs unchanged on MobilityDB (PostgreSQL), MobilityDuck (DuckDB), and MobilitySpark (Spark), using named function aliases in place of operator symbols | [#861](https://github.com/MobilityDB/MobilityDB/discussions/861) | Open |
| **pcpoint libpc exposure** | Expose four serialize/deserialize functions in `libpc.a` so MEOS and other non-PostgreSQL consumers can decompose `pcpatch` values in C without the PG extension — upstream PR [pgpointcloud/pointcloud#381](https://github.com/pgpointcloud/pointcloud/pull/381) filed against the `cmake` branch | [#869](https://github.com/MobilityDB/MobilityDB/discussions/869) | Open |
| **100% Cross-Type Parity** | All six temporal spatial types (`tgeometry`, `trgeometry`, `tcbuffer`, `tpose`, `th3index`, `tpcpoint`) now share a uniform function surface — constructors, comparison ops, topological/positional ops, temporal functions, aggregates, and spatial rels — closing every known parity gap | [#868](https://github.com/MobilityDB/MobilityDB/discussions/868) | Announcement |

## Full proposal documents

All RFC documents live in branches of the main repository under `doc/rfc/`:

- [`rfc/npoint-portability`](https://github.com/estebanzimanyi/MobilityDB/blob/rfc/npoint-portability/doc/npoint-portability/README.md) — npoint portability proposal
- [`rfc/temporal-parquet`](https://github.com/estebanzimanyi/MobilityDB/blob/rfc/temporal-parquet/doc/temporal-parquet/README.md) — TemporalParquet proposal
- [`rfc/meos-api`](https://github.com/estebanzimanyi/MobilityDB/blob/rfc/meos-api/doc/meos-api/README.md) — MEOS-API proposal
- [`rfc/temporal-data-lake`](https://github.com/estebanzimanyi/MobilityDB/blob/rfc/temporal-data-lake/doc/rfc/temporal-data-lake/README.md) — Temporal Data Lake proposal
- [`rfc/sql-portability`](https://github.com/estebanzimanyi/MobilityDB/blob/rfc/sql-portability/doc/rfc/sql-portability/README.md) — SQL Portability proposal
- [`rfc/pcpoint-libpc`](https://github.com/estebanzimanyi/MobilityDB/blob/rfc/pcpoint-libpc/doc/rfc/pcpoint-libpc/README.md) — pcpoint libpc RFC + RFC index

## RFC process

1. Author opens a branch `rfc/<name>` and adds `doc/rfc/<name>/README.md` using the
   canonical structure: **The Problem → Why Now → Proposal → Alternatives Considered →
   Open Questions → Related**
2. Author opens a GitHub Discussion (category: **Ideas**) linking to the branch
3. Community comments on the Discussion; the document is revised in-branch
4. Maintainers close the Discussion with an outcome:
   - **Accepted** — an implementation PR follows
   - **Deferred** — valid idea, not now
   - **Withdrawn** — author retracts

Cross-project RFCs (like pcpoint libpc) first gather MobilityDB community context via a
Discussion here, then the author files a PR against the upstream project citing the Discussion.
