# Connection points: MobilityDB ↔ FARI CAVE ↔ LISA / PANORAMA

This page lays out the concrete connection points between MobilityDB's pgPointCloud temporal types and two distinct Brussels-area partners that both use [Potree](https://potree.org/) (an open-source WebGL multi-resolution point-cloud renderer with a companion octree builder, `PotreeConverter`):

1. **FARI CAVE Brussels** — immersive Cave Automatic Virtual Environment run by the FARI institute, currently driving a real-time city-traffic / digital-twin project in collaboration with the **MLG** group at ULB. <https://www.fari.brussels/news-and-media-article/cave>
2. **PANORAMA** — the ULB interfaculty 3D imaging platform run jointly by **LISA + CReA-Patrimoine + ALICe + ATM**, used for archaeology / heritage / architecture scans. Public gallery: <https://panorama.ulb.ac.be/potree/>

Audience: MobilityDB team. The page is split into three parts:
* **Part A — Software-stack architecture.** A layered view of the technical stack with formats and APIs, so the reader can locate each connection point by layer.
* **Part B — Connection points with FARI.**
* **Part C — Connection points with LISA / PANORAMA.**

The TL;DR is the same for both partners: **complementary, not redundant** — Potree renders, MobilityDB stores and queries, we sit at different points in the same pipeline.

---

## Part A — Software-stack architecture

### A.1 Layered view of the combined stack

```
         L0  ACQUISITION
             - PANORAMA: laser scanners, photogrammetry, drones
             - FARI/MLG: traffic LiDAR / sensor stream
                                        │
                                        │ raw scans, LAS / LAZ / E57 / proprietary
                                        ▼
         L1  STORAGE + TEMPORAL QUERY                                ← MobilityDB
             - pgPointCloud: pcpatch column (varlena)
             - MobilityDB:  tpcpatch column (sequence of timestamped pcpatch)
             - indexes:     tpcbox (3D + time bbox), GiST, SP-GiST, B-tree
             - queries:     atTime, atTpcbox, KNN, span operators
             - wire:        libpq text / binary protocol
                                        │
                                        │ SQL → SETOF (timestamp, pcpatch, pcid)
                                        │ pcpatch is hex-encoded WKB
                                        ▼
         L2  ETL                                                     ← MobilityDB (contrib/pdal)
             - PDAL pipelines
             - readers.tpcpatch  (libpq → pcpatch hex → libpc.a pc_patch_from_wkb
                                  → PointView with time_t dim)
             - writers.tpcpatch  (PointView → libpc.a pc_patch_to_wkb → INSERT
                                  via tpcpatch(pcpatch, timestamptz) /
                                  tpcpatchSeq(pcpatch[]))
             - all 3 compressions handled (PC_NONE / PC_DIMENSIONAL / PC_LAZPERF)
                                        │
                                        │ LAS 1.4 (point format 6: XYZ + GPS time
                                        │ + intensity + classification)
                                        ▼
         L3  ALGORITHMS (optional)                                   ← MobilityDB (contrib/pcl)
             - pcpatch_to_pcd(pcpatch) → bytea           (PCL PCD binary)
             - pcpatch_from_pcd(bytea, pcid) → pcpatch
             - tpcpatch_to_pcd_array, tpcpatch_from_pcd_array (per-instant)
             - Future: ICP, voxel grid, statistical outlier removal as SQL fns
                                        │
                                        │ LAS / LAZ files (post-processed)
                                        ▼
         L4  TILING                                                  ← shared with partner
             - PotreeConverter: LAS / LAZ → multi-resolution octree
             - one-shot or incremental (sub-second windows)
                                        │
                                        │ octree files on disk (metadata.json + nodes)
                                        ▼
         L5  RENDERING                                               ← partner-owned
             - Potree web viewer       (PANORAMA — heritage gallery)
             - FastPoints in Unity     (FARI — CAVE immersive vis)
             - CAVE projection system  (FARI — Be Central 4F)
```

Six layers. **MobilityDB's territory is L1–L3**; PotreeConverter at **L4** is shared infrastructure run on either side; **L0 and L5** are partner-owned. No row appears twice — the two stacks compose, they do not overlap.

### A.2 The data contract between layers

Each layer's output is a stable, well-defined format:

* **L1 → L2** — SQL result set with three columns: `t bigint` (microseconds since epoch), `pcp pcpatch` (hex-encoded WKB on the wire), `pcid integer`.
* **L2 → L3** — PDAL `PointView` with `time_t Unsigned64` plus the schema's named dims (`X`, `Y`, `Z`, `Intensity`, `Red`, `Green`, `Blue`, …).
* **L2/L3 → L4** — LAS 1.4 file, point format 6, GPS time in seconds since UNIX epoch.
* **L4 → L5** — Potree octree directory with a `metadata.json` and per-node `.bin` files; consumed unchanged by Potree, FastPoints, and any other Potree-format reader.

These are PUBLIC contracts. A change at any layer (e.g. a new compression in pgPointCloud, or a new dim in the LAS schema) propagates through the others without touching connection points the partner owns.

### A.3 Why the layering matters for the partners

* **No partner-side rebuild needed.** Each connection point sits at one or two specific layers. We don't ask FARI to retire FastPoints, or LISA to retire CloudCompare — we add a layer they don't have today (L1) or stay invisible behind an artifact they already consume (LAS at L2/L3).
* **Multi-tenant by design.** L1's tables can host both partners' data side by side under different schemas. We don't have to fork the stack per project.
* **Replaceable layers.** If a partner one day swaps Potree for Cesium 3D Tiles, only L4 changes; the rest of the stack is untouched.

### A.4 Capabilities table — who provides what

| Capability | Layer | Provided by |
|---|---|---|
| Acquisition (laser, drone, photogrammetry) | L0 | Partner |
| Patch storage + spatial indexing | L1 | MobilityDB / pgPointCloud |
| Time-windowed query (`atTime span '[t0, t1]'`) | L1 | MobilityDB |
| Spatial-temporal query (`atTpcbox`) | L1 | MobilityDB |
| KNN over patches | L1 | MobilityDB |
| Multi-source SQL aggregation | L1 | MobilityDB |
| LAS / LAZ I/O | L2 | PDAL + `contrib/pdal` |
| Compression-aware pcpatch encode/decode | L2 | `contrib/pdal` + libpc.a |
| PCL filter as SQL (ICP, voxel grid, SOR…) | L3 | `contrib/pcl` (foundation in place; filters as future work) |
| Multi-resolution tiling | L4 | PotreeConverter (shared) |
| WebGL rendering | L5 | Partner (Potree / FastPoints / CAVE) |
| Cleaning & registration of raw heritage scans | L0–L1 boundary | LISA / PANORAMA (CloudCompare and bespoke scripts) |
| Sensor ingest + traffic-domain modelling | L0–L1 boundary | FARI / MLG |
| Domain interpretation (heritage / traffic / archaeology) | post-L5 | Partner |

---

## Part B — Connection points with FARI CAVE

### B.0 Their workflow in one paragraph

The FARI CAVE is a Computer Augmented Virtual Environment on the 4th floor of Be Central. The "Modelling Traffic" project (with the MLG group at ULB) builds a digital twin of the Tulipe neighborhood in Ixelles and visualizes it inside the CAVE in Unity, with FastPoints / Potree multi-resolution octrees handling point-cloud streaming. The visualization is **real-time** in the sense that they want to display sliding windows of incoming traffic data, not static one-shot scenes. The natural query against their data is "everything that arrived between t-W and t, optionally filtered by spatial region".

### B.1 Connection point — Indexed temporal-spatial windowed query *(L1)*

The CAVE's central data demand maps directly to MobilityDB's `tpcpatch atTime tstzspan` + `atTpcbox` predicates: index-backed retrieval of a sliding window. This is the textbook use case for `tpcpatch` and the largest single value-add we can offer FARI. *Touch surface:* they expose a SQL connection (or a thin HTTP shim wrapping it); we provide an indexed `tpcpatch` table populated from their ingest stream.

### B.2 Connection point — PDAL export pipeline as the bridge *(L2)*

[`contrib/pdal/examples/potree_export.json`](https://github.com/MobilityDB/MobilityDB/blob/master/contrib/pdal/examples/potree_export.json) is a runnable PDAL pipeline that runs a `tstzspan`-windowed query against a `tpcpatch` column, decodes per-instant patches via `readers.tpcpatch`, and emits LAS 1.4 (point format 6, GPS time + scaling) ready for PotreeConverter. *Touch surface:* the only thing FARI has to change is the connection string and the column name; the rest is parameterised.

### B.3 Connection point — Sliding-window real-time loop *(L1 → L2 → L4)*

[`contrib/pdal/examples/potree_export.md`](https://github.com/MobilityDB/MobilityDB/blob/master/contrib/pdal/examples/potree_export.md) documents both one-shot and sliding-window invocation, with a measured latency budget per layer (L1 ~10–100 ms / window, L2 ~50 ms / 1 M points, L2 → file ~100 ms / 1 M points, L4 ~1 s / 1 M points). For typical traffic LiDAR (a few × 100 k points per window) the loop sustains ~1 Hz CAVE updates without optimisation. *Touch surface:* a polling shell loop or an inotify-driven daemon — either fits, depending on how FARI prefers to wire deployment.

### B.4 Connection point — Multi-source mosaicking on the SQL side *(L1)*

When the CAVE eventually composes a scene from multiple sensors / multiple trajectories, it stays one SQL query thanks to `pcpatchset` and `array_agg`. *Touch surface:* the SQL view that produces the export query is the only place the multi-source logic lives — Unity / FastPoints sees one LAS.

### B.5 Connection point — Replay scrub *(L1)*

A future "rewind the CAVE 30 minutes" knob is a UI parameter over the same `atTime` query. No replay infrastructure required. *Touch surface:* a CAVE UI control feeds the `tstzspan` lower bound; the rest of the pipeline is identical.

### B.6 Connection point — PCL-backed traffic filters *(L3, future)*

Once `contrib/pcl` grows ICP and voxel-grid as SQL functions, FARI can compose them into pre-render pipelines (e.g. occupancy-density downsampling before the CAVE update; ICP-aligning two consecutive windows for ego-motion estimation). *Touch surface:* additional SQL functions; no L4/L5 changes.

### B.7 What we'd bring to a first meeting with FARI

- The runnable export pipeline ([`contrib/pdal/examples/potree_export.json`](https://github.com/MobilityDB/MobilityDB/blob/master/contrib/pdal/examples/potree_export.json)) and its [design document](https://github.com/MobilityDB/MobilityDB/blob/master/contrib/pdal/examples/potree_export.md).
- A 5-minute live demo: a synthetic 10-second tpcpatch trajectory → windowed query → LAS → PotreeConverter → a Potree URL.
- One concrete question to drive their decision: **"What window size and refresh rate does the CAVE need? And how should we hand off — shared filesystem, HTTP endpoint, or a mounted volume?"**

---

## Part C — Connection points with LISA / PANORAMA

### C.0 Their workflow in one paragraph

PANORAMA is an interfaculty 3D imaging platform launched by LISA + CReA-Patrimoine + ALICe (architecture school LOCI), with ATM joining in 2021. They run an acquisition + processing + visualization pipeline for heritage and archaeology: laser scanners, photogrammetry, drones, cleaning and registration in CloudCompare and bespoke scripts, then one PotreeConverter pass per site. Each scan is published as a static `panorama.ulb.ac.be/potree/<site>/` URL. Sites in the public gallery span Bruxelles Hôtel de Ville, ULB campus buildings, Namur Beffroi, French sites (Preuilly), Corsican sites (Lavezzi, Cavallo, San Baizo), and major archaeological campaigns (Itanos 2006, El Castillo 2007).

### C.0a Honest framing of the fit

Each PANORAMA scan is, in their *current* workflow, a **frozen artifact**: 1 site × 1 campaign × 1 Potree URL. They do not have a temporal axis to index, and they don't need queries — they need static URLs. We don't compete for any of their layers; we also don't extend any of them. **Today, the two workflows are largely orthogonal.** That said, there are three specific directions in which their workflow *might* grow, and each opens a sharp connection point at a specific layer of our stack.

### C.1 Connection point — Longitudinal scans of the same site *(L1, primary; L2, L4 unchanged)*

A heritage site rescanned every year, after restoration, after damage, or as part of monitoring (settlement, erosion, vegetation regrowth). Today they would publish multiple parallel Potree pages. With MobilityDB those become one `tpcpatch` row whose instants are the campaigns. *Touch surface:* for any site that gets rescanned, we expose three SQL-driven URLs — `?campaign=2018`, `?campaign=2024`, and `?diff=2018-vs-2024` — that all feed the same Potree viewer they already have. Their L4 + L5 don't change; we just add an L1 + L2 path that materialises into the same artifact (a LAS file, then an octree). **Highest-value pitch.**

### C.2 Connection point — Site catalogue at scale *(L1)*

As PANORAMA grows past several dozen sites, the static-pages-on-disk model becomes hard to query: "all scans within 50 km of Brussels, sorted by date", "sites scanned in 2019 *and* 2024 with significant change between them", "all campaigns of UNESCO-listed buildings since 2010". A `pcpatchset` indexed by `tpcbox` answers each in one SQL line. *Touch surface:* PANORAMA contributes their existing per-site metadata; we contribute the indexed catalogue and a small admin UI / CLI for catalogue queries. **Medium-value, kicks in once their archive crosses ~100 sites.**

### C.3 Connection point — PCL-backed change detection / classification as SQL *(L3)*

Our `contrib/pcl` bridge already round-trips a patch through PCL. Future filters (`pcl::registration::ICP`, voxel grid, statistical outlier removal, surface reconstruction) become SQL functions composable over the `tpcpatch` time series. For heritage, the most interesting case is ICP-aligning two campaign scans of the same site to compute a 6-DOF displacement field, then materialising "points that moved more than ε between campaigns" as a third `tpcpatch` instant — which goes back through the same export pipeline to a Potree change-visualization scene. *Touch surface:* a small library of `tpcpatch_*` SQL functions wrapping PCL operations; PANORAMA's heritage-domain expertise drives the choice of which filters matter.

### C.4 Connection point — Acquisition-side bridge (low priority) *(L0/L1 boundary)*

PANORAMA has acquisition expertise (laser, photogrammetry, drones) we do not have. If at any point they want to ingest a fresh scan campaign directly into a `tpcpatch` table without manual intermediate files, our `writers.tpcpatch` plugin already accepts arbitrary PDAL pipelines as input and inserts a tpcpatch row in one step. *Touch surface:* their existing PDAL post-processing pipeline gains `writers.tpcpatch` as the last stage, with a `compression` option. **Low-value today; useful once C.1–C.3 are running.**

### C.5 What we'd bring to a first meeting with LISA

- The same export pipeline as for FARI (it's domain-agnostic).
- A 5-minute synthetic demo of two timestamped scans round-tripping through `tpcpatch → PDAL → LAS → PotreeConverter → two URL-addressable Potree scenes from a single SQL row`.
- One concrete question to drive their decision: **"do you have, or expect to soon have, the same site scanned in multiple campaigns?"** If yes, scenario C.1 sells itself in five minutes. If no, the conversation is friendly but doesn't lead anywhere immediately, and that's fine.

---

## Cross-cutting comparison

| | FARI CAVE | PANORAMA (LISA et al.) |
|---|---|---|
| Domain | City traffic, urban digital twin | Heritage, archaeology, architecture |
| Data nature | Streaming, time-windowed, sliding | Static, archival, one campaign per site |
| Renderer | Potree-style FastPoints in Unity, in CAVE | Potree web viewer |
| Temporal axis today | Yes (real-time stream) | None (frozen artifacts) |
| MobilityDB fit today | **Directly complementary** at L1, L2 | **Orthogonal** at L1; potential at L1, L2, L3 |
| Driving question | "What window size + refresh rate does the CAVE need?" | "Do any of your sites get rescanned across campaigns?" |
| Ready artifacts | [`contrib/pdal/examples/potree_export.json`](https://github.com/MobilityDB/MobilityDB/blob/master/contrib/pdal/examples/potree_export.json), [`potree_export.md`](https://github.com/MobilityDB/MobilityDB/blob/master/contrib/pdal/examples/potree_export.md) | Same export pipeline; [`panorama_export.md`](https://github.com/MobilityDB/MobilityDB/blob/master/contrib/pdal/examples/panorama_export.md) is future work |

---

## What MobilityDB explicitly does NOT do (read aloud at any meeting to avoid overpromising)

- **No rendering.** We do not produce pixels, octrees, or geometry. PotreeConverter / Potree / FastPoints / Unity / CAVE remain authoritative for L4–L5.
- **No acquisition.** We do not run scanners, drones, photogrammetry, or registration of raw scans. PANORAMA's acquisition + cleaning expertise is upstream of where we plug in. FARI/MLG's sensor ingest is similarly upstream.
- **No domain knowledge.** Heritage classification, archaeological interpretation, traffic semantics — those live in the partner's tools and researchers' heads.
- **No replacement of CloudCompare-style heritage workflows.** PCL filters via SQL are an *additive* alternative for things they want to script against indexed data, not a wholesale rewrite.

---

## Concrete deliverables already in the fork

All on the `pointcloud-review` branch of `estebanzimanyi/MobilityDB`:

- [`contrib/pdal/`](https://github.com/MobilityDB/MobilityDB/tree/master/contrib/pdal) — `readers.tpcpatch` and `writers.tpcpatch` PDAL plugins. Live-tested round-trip on PostgreSQL 17.8 + pgPointCloud 1.2.5 + PCL 1.14. PC_NONE + PC_DIMENSIONAL verified end-to-end; PC_LAZPERF wired through `libpc.a`.
- [`contrib/pdal/examples/potree_export.json`](https://github.com/MobilityDB/MobilityDB/blob/master/contrib/pdal/examples/potree_export.json) — windowed export pipeline, ready for either partner.
- [`contrib/pdal/examples/potree_export.md`](https://github.com/MobilityDB/MobilityDB/blob/master/contrib/pdal/examples/potree_export.md) — full integration design document.
- [`contrib/pcl/`](https://github.com/MobilityDB/MobilityDB/tree/master/contrib/pcl) — `mobilitydb_pcl` extension exposing `pcpatch_to_pcd(pcpatch)` and `pcpatch_from_pcd(bytea, pcid)`. Live-verified round-trip through `pcl::PointCloud<PointXYZ>`.
- DocBook + Doxygen + wiki coverage of the above: the **Temporal Point Clouds → PDAL integration** section in the [MobilityDB manual](https://mobilitydb.github.io/MobilityDB/master/), and the `pdal_plugin` group in the [Doxygen API](https://mobilitydb.github.io/MobilityDB/master-dev/).

---

## Reference URLs

- PANORAMA gallery: <https://panorama.ulb.ac.be/potree/>
- FARI CAVE: <https://www.fari.brussels/news-and-media-article/cave>
- FARI Modelling Traffic: <https://www.fari.brussels/research-and-innovation/project/modelling-traffic>
- FARI Brussels Digital Twin (Unity / Cesium): <https://github.com/FARI-brussels/Fari-Brussels-Digital-Twin-Unity>
- Potree: <https://potree.org/>
- PotreeConverter: <https://github.com/potree/PotreeConverter>
- FastPoints (Potree-in-Unity): <https://github.com/eliasnd/FastPoints>
- Our `contrib/pdal/` and `contrib/pcl/`: `pointcloud-review` branch on `estebanzimanyi/MobilityDB`
