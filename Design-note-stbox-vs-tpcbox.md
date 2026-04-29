# Design note — should `tpcbox` collapse into `stbox + pcid`?

A standing question on the `tpcpatch` work: `tpcbox` and `stbox` carry the same eight spatial+temporal numbers (period + xyz min/max + srid + flags). The only material difference is that `tpcbox` also carries a `pcid` (the pgPointCloud schema identifier the box describes). Should we collapse the two into a single `stbox` with an optional `pcid` field, or keep them separate?

This note states the trade-offs explicitly so the decision is durable. The recommendation at the end is **keep separate**, with two specific mitigations.

## The structures, side by side

```c
typedef struct {
  Span period;          /* time span                      */
  double xmin, ymin, zmin;
  double xmax, ymax, zmax;
  int32_t srid;
  int16   flags;
} STBox;                /* 80 bytes after struct padding  */

typedef struct {
  Span period;
  double xmin, ymin, zmin;
  double xmax, ymax, zmax;
  int32_t srid;
  uint32_t pcid;        /* pgPointCloud schema id         */
  int16   flags;
  char    padding[6];
} TPCBox;               /* 88 bytes (8-byte aligned)      */
```

Identical except for `pcid`. The 6 bytes of explicit padding in `TPCBox` keep the on-disk layout 8-aligned across architectures.

## Surface measurement

* `meos/src/pointcloud/{tpcbox.c, tpcbox_index.c, tpc_boxops.c}` plus the mobilitydb-side counterparts and the GiST / SP-GiST opclasses: **~3,878 LOC**, ~57 SQL `CREATE FUNCTION`s, 2 index opclass definitions.
* `stbox.c`: ~4,494 LOC across MEOS + mobilitydb.

So `tpcbox`'s infrastructure is approximately **86% of `stbox`'s** in code volume — almost a parallel implementation, differing only where `pcid` enters: construction, comparison, aggregation, and a few accessors.

## Where `pcid` actually changes behaviour

Not many places, and the changes are small. Searching `tpcbox.c` and `tpc_boxops.c`:

* **Equality / mismatch checks.** `tpcbox_eq` rejects boxes with mismatched non-zero `pcid`. `pcid == 0` means "agnostic" and matches any.
* **Aggregation merging.** `tpcbox_extent_agg` propagates the box's `pcid` into the accumulator if the accumulator is agnostic, otherwise asserts pcid equality.
* **Construction from `pcpatch` / `pcpoint`.** The constructor reads `pcid` from the source value. Generic `tpcbox(xmin, …)` constructors take it as an explicit parameter, defaulting to 0.
* **Text I/O.** `TPCBOX(pcid 1) X(…) Y(…) Z(…) T(…)` includes the pcid in the textual form so dumps round-trip.

That's effectively the entire pcid-aware surface. Everything else (overlap predicates, gist consistent / penalty / picksplit, distance, cast paths, period / span accessors) is mechanical reuse of stbox-style logic.

## Option A — keep separate (status quo, this branch's choice)

**For:**

1. **Type discipline.** `WHERE traj <@ tpcbox '…'` is rejected at parse / type-check time if a user accidentally hands an `stbox`. Conversely, code that wants to treat all spatial-temporal extents uniformly can declare `stbox` and refuse to think about pcid. Errors land at compile / planning time, not at execution.
2. **Index opclass purity.** `tpcbox`'s GiST / SP-GiST opclasses prune on pcid implicitly — every entry in a `tpcbox`-indexed column belongs to one schema family. Index lookups can short-circuit cross-schema pruning before any geometric work. A merged stbox with optional `pcid` would have to encode the same prune at runtime against a key whose semantics differ depending on whether `pcid` is set.
3. **Aggregation semantics are localised.** `tpcbox_extent_agg` enforces "all input pcids agree (or one is agnostic)" without polluting `stbox_extent_agg`'s contract. Merging would require either dropping the invariant from the merged aggregator or having `stbox_extent_agg` change behaviour conditionally.
4. **Wire-format stability for stbox.** `stbox` is already shipped, indexed, dumped, and round-tripped in production user databases. Growing its on-disk layout by 4–8 bytes (or even by a flag bit that gates conditional pcid) breaks `pg_dump` round-trip across versions and forces every existing PostGIS-flavoured user to rewrite indexed columns.

**Against:**

1. **3,878 LOC of near-duplicate code** to track bug fixes and refactors from `stbox` going forward.
2. **API duplication for end users.** Every spatial-temporal predicate that takes `stbox` needs a sibling that takes `tpcbox`. Reviewer pushback on this from prior PRs has been real (#778, #790 simplifying spatial APIs).
3. **Cast ergonomics.** Cross-type composition ("compute the spatial extent across all my trajectories regardless of pcid") needs an explicit `tpcbox::stbox` cast.

## Option B — collapse into `stbox + pcid`

**For:**

1. ~3,878 LOC removed; one fewer type to teach; one fewer index opclass to maintain.
2. Cross-type composition becomes free.
3. Reviewer-friendly direction (continues #778 / #790's "fewer types, simpler API" philosophy).

**Against:**

1. **Wire-format break.** Every existing `stbox` column in a user database has to be rewritten on upgrade. Dump/restore from a pre-merge MobilityDB into a post-merge MobilityDB is no longer a no-op — needs a migration path.
2. **Pay for `pcid` everywhere.** A `pcid` field (4 bytes) plus alignment overhead (4 bytes on x86_64) costs **~10%** of an stbox's on-disk size for every row of every spatial-temporal column. Indexed `stbox` columns are typically large.
3. **Runtime invariants where compile-time was enough.** Any operator that previously took `stbox` and trusted "no pcid" must now either ignore pcid (silently mis-handle pointcloud users) or check it (cost shifted into every box op).
4. **Mixed-pcid aggregation regresses.** `stbox_extent_agg` currently accepts any inputs; the merged version would have to either reject mixed pcids (regression for existing users) or carry a "result has no pcid" flag (extra branch in every accumulator update).

## Recommendation: **keep separate**

The win from collapse is real but priced in maintenance LOC. The losses are priced in correctness invariants (type discipline, index opclass purity), wire-format stability, and the dump/restore contract — losses that are paid by *every* MobilityDB user, including the ones who never touch pointcloud. That is the wrong trade.

The "fewer types" philosophy from #778 / #790 absolutely applies, but those PRs simplified APIs *within* a type family, not across distinct invariants. `pcid` is a real invariant: a tpcbox describes a schema-bound point cloud, an stbox does not. Burying that distinction inside a flag bit on a single struct loses information that the type system was correctly tracking.

## Two mitigations to address the "Against" column for Option A

These should land alongside the decision to keep separate. They reduce the maintenance and ergonomics cost without giving up the invariants.

### M1. Canonical `tpcbox → stbox` cast

Drop `pcid`, keep everything else. Lets users compose `tpcbox` values into `stbox`-only operators without writing a manual constructor:

```sql
CREATE CAST (tpcbox AS stbox)
  WITH FUNCTION tpcbox_to_stbox(tpcbox)
  AS IMPLICIT;
```

This is one new SQL function (~10 LOC) and removes the bulk of the cross-type-composition friction. A reverse cast (`stbox → tpcbox`) requires a pcid argument and stays explicit.

### M2. Layout-compatibility static assertion

Lock `tpcbox`'s field layout to "`stbox` + pcid + flags + padding" at the C level so:

* future audit tooling can assume byte-level compatibility,
* the cast in M1 can be implemented as a memcpy of the leading bytes plus a flags zero,
* a future merge (if and when the wire-format stability cost goes away) is a one-week refactor instead of a multi-month one.

```c
_Static_assert(offsetof(TPCBox, period) == offsetof(STBox, period),
               "TPCBox/STBox period offset must match");
_Static_assert(offsetof(TPCBox, xmin)   == offsetof(STBox, xmin),
               "TPCBox/STBox spatial offset must match");
_Static_assert(offsetof(TPCBox, srid)   == offsetof(STBox, srid),
               "TPCBox/STBox srid offset must match");
```

Cheap and reviewer-visible — signals the design intent.

## What the upstream reviewer is likely to ask

* "Why duplicate the box?" — answer: pcid is a real invariant, listed above.
* "Couldn't pcid be a flag bit?" — answer: it's a uint32, not a bool; flag-bit encoding doesn't apply.
* "What's the migration story if you ever merge them?" — answer: M2's static assertions make the eventual merge mechanical; the gating cost is wire-format stability, not code complexity.

## Decision

Keep `tpcbox` as a distinct type. Add the `tpcbox → stbox` implicit cast and the layout-compatibility static assertions in this PR or as an immediate follow-up.
