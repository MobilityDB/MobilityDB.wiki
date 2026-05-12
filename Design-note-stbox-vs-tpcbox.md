# tpcbox vs stbox

`tpcbox` and `stbox` are distinct types in MobilityDB. They share the same spatial and temporal fields (period, xyz min/max, srid, flags). `tpcbox` additionally carries a `pcid` that identifies the pgPointCloud schema the box describes.

`pcid` affects four behaviours on `tpcbox`:

- **Equality.** `tpcbox_eq` rejects boxes with mismatched non-zero `pcid`. A zero `pcid` is agnostic and matches any.
- **Aggregation.** `tpcbox_extent_agg` propagates the box's `pcid` into the accumulator if the accumulator is agnostic, otherwise asserts pcid equality.
- **Construction.** Constructing a `tpcbox` from a `pcpatch` or `pcpoint` reads `pcid` from the source value. Generic `tpcbox(xmin, ...)` constructors take it as an explicit parameter, defaulting to 0.
- **Text I/O.** The textual form `TPCBOX(pcid 1) X(...) Y(...) Z(...) T(...)` includes the pcid so dumps round-trip.

Other operations on `tpcbox` (overlap predicates, GiST consistent / penalty / picksplit, distance, cast paths, period / span accessors) are pcid-agnostic and reuse the stbox-style logic.

A canonical cast `tpcbox::stbox` drops the `pcid` field and produces an `stbox` with identical spatial and temporal extents.
