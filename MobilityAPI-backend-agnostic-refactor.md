# Design note — MobilityAPI: removing the PyMEOS dependency

> **Discussion [#835](https://github.com/MobilityDB/MobilityDB/discussions/835)** — full plan + reviewer thread  
> **Status:** pending sign-off (Sirine, Maxime)

## Context

[MobilityAPI](https://github.com/MobilityDB/MobilityAPI) is the OGC API – Moving Features
reference server built on top of MobilityDB. It consumes **PyMEOS** to convert between the
OGC MovingFeaturesJSON wire format and the in-database temporal representation.

As MobilityAPI moved to the MobilityDB Ecosystem organisation, this is the natural moment to
also remove that dependency — not primarily for the sake of fewer packages, but because the
dependency keeps MobilityAPI **locked to MobilityDB**.

## The strategic gain

Today, MobilityAPI uses PyMEOS (which uses psycopg2) to call functions such as
`TGeomPointSeq.from_mfjson(…)` on the Python side before inserting into the database.
That means the server cannot front a **MobilityDuck** (DuckDB) backend, because DuckDB
does not speak the psycopg2 wire protocol.

If the conversions move to SQL — where MEOS already provides them as standard functions —
the server becomes:

- **Backend-agnostic.** Both MobilityDB and MobilityDuck expose `tgeompointFromMFJSON` /
  `asMFJSON` as SQL. Switching backends becomes a connection-driver swap.
- **Thinner.** Python code handles HTTP routing, SQL composition, and JSON serialization only.
  Temporal-type semantics live in the database, where they belong.
- **More portable.** Smaller dependency footprint; straightforward deployment.

## What changes

The migration replaces four kinds of PyMEOS call sites with SQL equivalents:

| Layer | Before | After |
|---|---|---|
| Connection | `pymeos_initialize()` + PyMEOS pool | Plain `psycopg2` / `asyncpg` pool |
| INSERT | `TGeomPointSeq.from_mfjson(body).as_wkt()` | `tgeompointFromMFJSON(%s)` inline in SQL |
| SELECT | `.as_mfjson()` on the Python object | `asMFJSON(traj)` in the SELECT |
| Bbox/time | Python-side extent computation | `stbox(traj)`, `timeSpan(traj)` in `RETURNING` |

All required SQL functions are already shipped by MobilityDB and MobilityDuck:

```sql
tgeompointFromMFJSON(text)  RETURNS tgeompoint  -- and analogues for all temporal types
asMFJSON(tgeompoint)        RETURNS text
stbox(tgeompoint)           RETURNS stbox
timeSpan(tgeompoint)        RETURNS tstzspan
```

## Trade-offs

| Concern | Assessment |
|---|---|
| Error messages | PostgreSQL exceptions replace Python-side PyMEOS errors; an error-translator shim (Step 7 of the plan) keeps the HTTP API surface identical |
| Object-attribute access | MobilityAPI never uses PyMEOS object attributes in application code — text in / text out throughout — so there is no real loss |
| SQL verbosity | One extra function call per row; negligible runtime cost |
| Test suite | PyMEOS can be kept as a test-only dependency (Option A) so the existing test fixtures continue to work while the production path is cleaned up |

## Effort summary

~5 hours (Option A — keep PyMEOS as test-only dep) or ~6–7 hours (Option B — full rewrite
of tests). The recommendation is A first, B as a follow-up once the production path is stable.

## Recommended approach

Do the refactor **as part of** the move to the MobilityDB Ecosystem organisation, so the
Ecosystem-hosted version is dependency-free from day one.

## Open questions (from the plan)

1. **Tests path** — Option A (keep PyMEOS as test-only dep) or Option B (full rewrite)?
2. **Bbox / time-range computation** — currently Python-side or already SQL-side?
3. **Non-OGC endpoints** — any debug or management endpoints that legitimately need PyMEOS surfaces?
4. **Timing** — before, as part of, or after the Ecosystem-repo move?

See [Discussion #835](https://github.com/MobilityDB/MobilityDB/discussions/835) for the
complete step-by-step migration plan, code examples, and the reviewer thread.
