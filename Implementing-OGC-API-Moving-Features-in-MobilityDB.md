# Implementing OGC API — Moving Features in MobilityDB

[MobilityAPI](https://github.com/MobilityDB/MobilityAPI) is a thin service tier that publishes MobilityDB collections through [OGC API — Moving Features — Part 1: Core](https://docs.ogc.org/is/22-003r3/22-003r3.html) (OGC 22-003r3). All temporal work happens in the database: a response is `asMFJSON` assembled in SQL, a write is `tgeompointFromMFJSON`, and the tier holds no MEOS of its own.

This page is the Moving Features counterpart of [Generalizing OGC GeoPose in MobilityDB](Generalizing-OGC-GeoPose-in-MobilityDB). It records what the implementation covers, and — the larger part — every place where the standard as published is inconsistent with itself, each with a proposed correction. Every claim below is measured against the published artifacts rather than read from the prose: the standard's HTML, the schemas at <https://schemas.opengis.net/ogcapi/movingfeatures/part1/1.0/openapi/>, and the example documents published beside them.

## Conformance status

Part 1 declares **52 requirements** in three requirements classes and **45 abstract tests** in Annex A:

| requirements class | requirements | abstract tests |
|---|---|---|
| `/req/common` | 3 | cited by tests of the other two classes |
| `/req/mf-collection` | 11 | 10 (A.1–A.10) |
| `/req/movingfeatures` | 38 | 35 (A.11–A.45) |

**Requirements coverage in Annex A is complete**: every one of the 52 requirements is cited by at least one abstract test. There is no counterpart here to GeoPose's Irregular Series class, which is normative and has no test.

There is **no executable test suite**. The `opengeospatial` organisation publishes 92 `ets-*` repositories — `ets-geopose10` and `ets-dggs10` among them — and none of them is for Moving Features, so a claim cannot be certified by running a suite the way a GeoPose claim can. What replaces it here is Annex A driven directly: MobilityAPI carries a registry of all 45 abstract tests keyed by their OGC identifiers, and a test per identifier that exercises the tier's own routing table. A test can be a route assertion, a document assertion against a scripted backend, or a live run against a fixture database, and the registry fails when an identifier goes unclaimed, so a test cannot quietly disappear.

## What backs the claim

- `ats_part1_test.go` — the registry of all 45 identifiers, the route mandates, the conformance declaration and the parameter definitions.
- `ats_response_test.go` — the `-success` document assertions, run against a scripted backend so they need no database.
- `ats_live_test.go` — the read and write lifecycles, run against a fixture database when `MFAPI_DSN` names one and skipped by name when it does not.
- `tutorial/setup/load_conformance.sql` — a fixed two-feature corpus in ETRS89 / UTM 32N with a temporal property of each stored type. It is not the tutorial's AIS loader: conformance needs a tiny offline fixture whose every value is written down, so a failure names a defect rather than a dataset.
- `openapi/ogcapi-movingfeatures-1.bundled.json` — OGC's own OpenAPI document, vendored byte for byte, against which every emitted document is validated.

Every lifecycle test creates its own subject and removes it, and a closing test reads the fixture back at two features and four temporal properties. A conformance run that reshapes the database it measures makes the next failure mean something other than what it says.

## Issues in the standard, with proposed fixes

Each is reproduced from the published artifacts, and the count is nine. They are grouped by which artifact carries the problem, because that decides who can fix it.

### The abstract tests

**1. Abstract test A.20 cannot be satisfied, because it demands two incompatible things.** `/conf/movingfeatures/tgsequence-get-success` says

> Validate that the type property is present and has a value of MovingGeometryCollection
> Validate the prism property is present and that it is populated with an array of TemporalPrimitiveGeometry items

and its own Table A.7 names the schema to validate against as `temporalGeometrySequence.yaml`. That schema gives

    "required": ["type", "geometrySequence"]
    "type": { "enum": ["TemporalGeometrySequence"] }

`type` is one string, so no document carries both `MovingGeometryCollection` and `TemporalGeometrySequence`, and a document with `prism` lacks the required `geometrySequence`. The prose is the older MF-JSON Prism vocabulary; the schema is the artefact a validator runs, and it is the one the abstract test itself points at.

*Proposed fix:* correct the test method to `TemporalGeometrySequence` and `geometrySequence`, matching the schema it cites. MobilityAPI follows the schema and records the contradiction in a test, so that a change to either side surfaces.

**2. Two abstract tests request a resource other than the one they are named for.** A.25, A.26 and A.27 test the Distance, Velocity and Acceleration queries respectively. All three carry the same instruction:

> Issue an HTTP GET request to the URL {root}/collections/{collectionId}/items/{mFeatureId}/tgsequence/{tGeometryId}/distance

so the Velocity and Acceleration tests never exercise the resources they exist for, and an implementation that serves `/distance` alone passes all three.

*Proposed fix:* `/velocity` in A.26 and `/acceleration` in A.27. The three quantities are distinct — cumulative length, speed and the derivative of speed — and MobilityAPI answers each at its own endpoint.

**3. A.27 asks for a quantity the standard's own motion model does not carry.** It requires a TReal acceleration returned with status 200. Under `Linear` interpolation, which is the standard's default motion curve, position is piecewise-linear in time; speed is therefore piecewise-constant, and acceleration is zero on the interior of every segment and undefined at each vertex where the velocity changes discontinuously. There is no non-trivial curve to return, and the same holds for `Step` and `Discrete`. Only `Quadratic` and `Cubic` make acceleration a curve, and no interpolation the enumeration offers makes it a curve that a piecewise-linear trajectory could have.

The engine says the same thing in its own voice, which is what settles it rather than the derivation above. MobilityDB publishes `derivative(tfloat)`, and the chain runs `derivative(cumulativeLength(trip))` to the speed exactly — a Step tfloat. Asking it for one more derivative answers

    ERROR:  The temporal value must have linear interpolation

so the quantity A.27 requires is one the engine's own differentiation declines for this input. An implementation that answered it would be constructing a value its algebra does not build.

*Proposed fix:* scope the test to the interpolations under which the quantity exists, or state what a piecewise-linear trajectory is expected to answer. Answering with an invented smoothing is the one thing an implementation must not do, since it reports a physical quantity the data does not contain. MobilityAPI answers 501 with the reason, which is the refusal its own engine already gives.

### The normative schemas

**4. Six `oneOf` constructs reject exactly the values the standard defines and accept the ones it does not.** `motionCurve` is

    oneOf: [ { type: string, enum: [Discrete, Step, Linear, Quadratic, Cubic], default: Linear },
             { type: string, format: uri } ]

`oneOf` admits a value matching exactly one branch. JSON Schema makes `format` an annotation unless a validator opts in, so the second branch reduces to "any string" and every one of the five interpolations matches both branches. Measured with a JSON Schema validator at the specification's default settings:

| value | published schema, default `format` | published schema, `format` asserted |
|---|---|---|
| `Discrete`, `Step`, `Linear`, `Quadratic`, `Cubic` | **rejected** | accepted |
| `http://example.org/curve` | accepted | accepted |
| `Bogus` | **accepted** | rejected |

The same shape appears at six sites in the document: `motionCurve`, the three inline `interpolation` copies inside `parametricValues`, `temporalProperty.form` and `parametricValues.*.form`.

*Proposed fix:* keep `oneOf` and give the URI branch an absolute-URI pattern, so the branches stop overlapping:

    { type: string, format: uri, pattern: "^[A-Za-z][A-Za-z0-9+.-]*:" }

Measured, this answers correctly whichever way a validator treats `format` — the five named values accepted, a URI accepted, an arbitrary string rejected — which `anyOf` does not, since `anyOf` continues to accept `Bogus`.

**5. `temporalPrimitiveValue.values` is typed as a single scalar beside an array of datetimes.**

    "required": ["datetimes", "values", "interpolation"]
    "datetimes": { "type": "array", "minItems": 2, "items": { "type": "string", "format": "date-time" } }
    "values":    { "oneOf": [ {"type": "number"}, {"type": "string"}, {"type": "boolean"} ] }

A primitive value pairs N instants with N values, and the schema admits N instants with exactly one scalar. OGC's own example document `temporalProperty.json` writes `"values": [0.0, 20.0, 50.0]` and is rejected by this schema.

*Proposed fix:* type `values` as an array mirroring `datetimes`, with the scalar `oneOf` as its `items`.

**6. A unit of measurement is an absolute URI or any three characters, and the two branches overlap.** `temporalProperty.form` is

    oneOf: [ { type: string, format: uri },
             { type: string, minLength: 3, maxLength: 3 } ]

The three-character branch is how the standard's own examples write their units: `KMH`, `MTR` and `MQS`, the UN/CEFACT Recommendation 20 common codes for kilometre per hour, metre and cubic metre per second. The schema does not say so. It admits any three characters, so `deg` and `abc` pass as units. It also shares issue 4's overlap: once `format` is only an annotation, a common code matches both branches and `oneOf` rejects it, so a validator at JSON Schema's default settings refuses the units the standard's own examples carry and admits any longer string.

*Proposed fix:* keep the branch and state what it holds, a UN/CEFACT common code, with the pattern `^[A-Z0-9]{3}$`. A code has no `:`, so it cannot match the absolute-URI branch of issue 4's fix, and the two branches partition whichever way a validator treats `format`.

**7. One concept is written three ways with two vocabularies.** How values interpolate between given instants appears as: the named schema `motionCurve`, with enum `[Discrete, Step, Linear, Quadratic, Cubic]`; `temporalPrimitiveValue.interpolation`, a plain enum `[Discrete, Step, Linear, Regression]`; and three inline copies inside `parametricValues`, each a `oneOf` over `[Discrete, Step, Linear, Regression]` and a URI. The three inline copies are not references to the named schema, which is how the two vocabularies came to differ.

*Proposed fix:* two named schemas — one for a geometry's motion curve and one for a property's value interpolation, if the vocabularies are meant to differ — and `$ref` to them everywhere. A concept spelled once cannot drift.

**9. The same concept carries two different constraints, and the weaker one contradicts the standard's own text.** `temporalPrimitiveGeometry.datetimes` gives its items `{"type": "string"}`; `temporalPrimitiveValue.datetimes` gives its items `{"type": "string", "format": "date-time"}`. So the instants of a temporal geometry are unconstrained strings while those of a temporal property are RFC 3339, and a validator run over a TemporalGeometrySequence checks nothing about the times it carries.

The prose is not silent on the point. Part 1 names RFC 3339 three times and ISO 8601 not once, twice as a requirement: *"The syntax of date-time is specified by RFC 3339, 5.6"*, and *"Server implementations SHALL interpret the date-time as specified by RFC 3339, 5.6"*. Section 5.6 writes the UTC offset as hours and minutes, so a bare-hour offset such as `+01` does not satisfy it.

*Proposed fix:* give both `datetimes` the same `format: date-time`, which is what the normative text already requires of either, and the RFC 3339 pattern beside it, since `format` constrains nothing for a validator that reads it as an annotation.

### The published example documents

**8. Ten of the sixteen published examples fail the schema they are attached to, and thirteen do under JSON Schema's default settings.** The OpenAPI document pairs sixteen examples with a named schema, eleven response bodies and five request bodies. Each is validated against that schema, against the vendored bundle, under both readings of `format`:

| example | schema | `format` asserted | default `format` | cause |
|---|---|---|---|---|
| `POST /collections`, `PUT /collections/{collectionId}` bodies | `collection-body` | pass | pass | — |
| `ServerError` | `exception` | pass | pass | — |
| `Collection`, `Collections` | `collection`, `collections` | **fail** | **fail** | the example writes `extent.spatial.bbox` flat, and the schema requires an array of arrays |
| `MovingFeature`, `MovingFeatures`, `TemporalGeometrySequence` | `movingFeature`, `movingFeatures`, `temporalGeometrySequence` | **fail** | **fail** | the example writes `trs` with `properties` a string and a `type` that is not `Link`; `namedCRS` requires `properties` to be an object and the link branch requires the type |
| `TemporalProperty`, `DistanceQuery`, `VelocityQuery`, `AccelerationQuery`, and the `POST …/tproperties/{tPropertyName}` body | `temporalProperty`, `temporalPrimitiveValue` | **fail** | **fail** | `values` as an array, which issue 5 shows the schema wrongly forbids |
| `TemporalProperties` and the `POST …/tgsequence`, `POST …/tproperties` bodies | `temporalProperties`, `temporalPrimitiveGeometry`, `temporalProperties-mfjson` | pass | **fail** | the ambiguous `oneOf` of issue 4, which rejects the standard's own interpolation vocabulary once `format` is only an annotation |

One further example is attached to an inline schema rather than a named one and is not compared. **The `LandingPage` and `Conformance` responses declare a schema and publish no example at all, so neither is a pass**: a row with nothing to validate cannot satisfy anything, and counting the two among the successes is what makes a tally read better than the material it is taken over.

The causes divide cleanly: in `Collection`, `Collections`, `MovingFeature`, `MovingFeatures` and `TemporalGeometrySequence` the **example** is wrong and the schema is right; in the five temporal-property documents the **schema** is wrong and the example is right; the remaining three fail or pass according to how a validator is configured, which is the `oneOf` defect of issue 4 acting on the standard's own material.

*Proposed fix:* correct the five examples to the schema, correct the schema for `values` and for `motionCurve`, and add a continuous-integration step to the standard's own repository that validates every published example against every published schema. Ten of sixteen failing is what an unvalidated example set converges to; the check costs one job.

## What MobilityAPI does about each

The tier follows the schema wherever prose and schema disagree, because the schema is what a validator runs and, in the one case where an abstract test names both, the schema is the artefact that test itself cites. Where the standard cannot be satisfied at all, the tier records the contradiction in a test rather than picking a side silently, so the choice is visible to a reader of the suite and a change on either side surfaces as a failure.

Concretely: the TemporalGeometrySequence document carries `type: "TemporalGeometrySequence"` and `geometrySequence`; the three geometry queries answer at their own endpoints; acceleration is answered honestly for a piecewise-linear trajectory rather than smoothed; and every emitted document is validated against the vendored normative schemas in continuous integration, so a conformance claim rests on the standard's own artefacts rather than on the fields the suite happened to name.

That validation is not decoration: it finds defects a hand-written assertion passes over. Three in this tier are of that kind, and each is closed.

A Collection's spatial extent is stated in CRS84, because `/components/schemas/extent` admits CRS84 and CRS84h alone and a client is entitled to read the bbox as longitude and latitude; a collection stored in a projected system would otherwise publish metres under that reading, and the box is transformed rather than the trajectories. A temporal property states a unit the `form` schema admits — a register URI, since that schema's other branch takes a string of exactly three characters and the metre's own symbol is one. And a document's timestamps are RFC 3339, where PostgreSQL's text rendering of a timestamptz separates the date from the time with a space and abbreviates a whole-hour offset to the hour, satisfying neither half of what section 5.6 requires.

## A proposal for the Standards Working Group

The nine issues are not equally consequential, and they divide by who can resolve them.

Issues 1, 2 and 3 are in Annex A, which is the only conformance instrument Part 1 has. With no executable test suite, an implementer's evidence is Annex A applied by hand; a test that cannot be satisfied, or that requests the wrong resource, produces claims that do not mean what they say. Only the working group can correct a test.

Issues 4 through 7 and 9 are in the normative schemas, and they are the ones an implementer must not resolve alone: a schema defect patched privately produces documents that validate against nobody else's copy, which is the interoperability failure a published schema exists to prevent. Issue 4 leads them because it inverts — a validator at JSON Schema's own default settings rejects `Linear` and accepts `Bogus`, so a conformant document fails and a meaningless one passes. Issue 8 wants a process rather than a text.

What follows is the resolution MobilityDB adopts, offered as a candidate for the standard. Each is the smallest edit that closes its issue. Resolutions 1 to 5 are implemented in MobilityAPI ([MobilityAPI #83](https://github.com/MobilityDB/MobilityAPI/pull/83), `ats_resolved_schema_test.go`), which applies them to the vendored bundle and measures, under either reading of `format`: every document MobilityAPI writes is valid against the resolved schema; 5 of the 16 published examples fail it, the five whose example is wrong (issue 8), against 10 or 13 published; and no published example or MobilityAPI document valid against the published schema fails the resolved one. Three resolutions do refuse documents the published schema admits, each one the standard's text does not admit or the resolution means to refuse: a scalar `values` (2), a three-character unit that is no common code, such as `deg` (3), and an instant that is no RFC 3339 date-time (5).

**1. Stop the six `oneOf` branches from overlapping (issue 4).** At `motionCurve`, `temporalProperty.form`, the three inline `interpolation` copies inside `parametricValues` and `parametricValues.*.form`, the URI branch takes an absolute-URI pattern:

    { "type": "string", "format": "uri", "pattern": "^[A-Za-z][A-Za-z0-9+.-]*:" }

The branches then partition: a named value matches the enum alone, an absolute URI matches the URI branch alone, and an arbitrary string matches neither. It answers the same way whichever way a validator treats `format`, which removes the dependence on a validator's configuration instead of arguing about which configuration is correct — and that ambiguity is JSON Schema's rather than something OGC introduced, since `format` is an annotation by default and an assertion by opt-in, and a schema author reasonably expects the assertion. `anyOf` does not close it: it continues to accept `Bogus`.

**2. Pair a value with every instant (issue 5).** `temporalPrimitiveValue.values` becomes an array mirroring `datetimes`, with the published scalar `oneOf` as its items:

    "values": {
      "type": "array",
      "minItems": 2,
      "items": { "oneOf": [ {"type": "number"}, {"type": "string"}, {"type": "boolean"} ] }
    }

The equal length of `values` and `datetimes` stays normative prose, since JSON Schema states no cross-property length constraint. Two points belong with this edit. The published `minItems: 2` on both members makes a primitive value at a single instant unspellable, so if the standard admits one, both bounds belong at 1. And the edit makes OGC's own `temporalProperty.json` conformant: it writes `"values": [0.0, 20.0, 50.0]`, so the standard's own example testifies to what the cell is meant to hold.

**3. State a unit as a register URI or a UN/CEFACT common code (issue 6).** `temporalProperty.form` and `parametricValues.*.form` keep both branches. The URI branch is resolution 1's, and the three-character branch takes the pattern of a common code:

    "form": { "oneOf": [
      { "type": "string", "format": "uri", "pattern": "^[A-Za-z][A-Za-z0-9+.-]*:" },
      { "type": "string", "minLength": 3, "maxLength": 3, "pattern": "^[A-Z0-9]{3}$" } ] }

The branches then partition under either reading of `format`. The standard's own examples stay conformant (`KMH`, `MTR`, `MQS`); a register URI such as `http://www.opengis.net/def/uom/UCUM/0/m` states the units no common code names; and three arbitrary characters such as `deg` stop passing as a unit.

**4. Spell each interpolation concept once (issue 7).** Two named schemas — `motionCurve` for a geometry's motion curve, and a sibling for a property's value interpolation if the two vocabularies are meant to differ — with a `$ref` to one of them at every site. The three inline copies inside `parametricValues` are what let the vocabularies drift apart; a concept spelled once cannot.

**5. Constrain every set of instants alike (issue 9).** The `datetimes` of `temporalPrimitiveGeometry`, `temporalPrimitiveValue` and `parametricValues` give their items

    { "type": "string", "format": "date-time",
      "pattern": "^[0-9]{4}-[0-9]{2}-[0-9]{2}[Tt][0-9]{2}:[0-9]{2}:[0-9]{2}(\\.[0-9]+)?([Zz]|[+-][0-9]{2}:[0-9]{2})$" }

The normative text requires RFC 3339 of each, in its own words: *"Server implementations SHALL interpret the date-time as specified by RFC 3339, 5.6"*. The format states it to a validator that asserts `format`. The pattern, the date-time of section 5.6, states it to one that reads `format` as an annotation, which is JSON Schema's default, so the instants are constrained either way.

**6. Correct the three abstract tests (issues 1, 2 and 3).** A.20 validates `type` against `TemporalGeometrySequence` and the member against `geometrySequence`, matching the schema its own Table A.7 cites. A.26 requests `/velocity` and A.27 requests `/acceleration`, each the resource its test is named for. A.27 names the interpolations under which an acceleration exists, or states what a piecewise-linear trajectory is expected to answer, since under the default `Linear` motion curve the quantity is zero on the interior of every segment and undefined at each vertex.

**7. Validate the examples against the schemas in continuous integration (issue 8).** Ten of the sixteen published examples fail the schema they are attached to, thirteen under a validator at JSON Schema's default settings, and the two directions of failure are both instructive: five examples are simply wrong, and five are right about a schema that is wrong. Neither survives a check of the two artefacts against each other. A job in the standard's own repository converts the whole class from something an implementer finds months later into something the pull request that introduces it finds. The machinery is a vendored copy of the bundled OpenAPI document and one test file, which is what MobilityAPI runs over its own documents.

The vendored copy of that document is byte-identical to the published one and is never edited, so none of the above is a local patch a reader would have to undo. What the tier does instead is write the documents these resolutions admit — `values` as one value per instant, a unit as a register URI, every datetime in RFC 3339 — and validate them against the unmodified schemas, asserting the cells that are satisfiable and recording the ones that are not in a test. An implementation adopting these resolutions exchanges documents with MobilityAPI by construction; one that does not is left where Part 1 leaves it, holding a schema its own examples fail.

## See also

- [MobilityAPI](https://github.com/MobilityDB/MobilityAPI) — the tier, the abstract-test suite and the conformance fixture.
- [Generalizing OGC GeoPose in MobilityDB](Generalizing-OGC-GeoPose-in-MobilityDB) and [Extending GeoParquet in MobilityDB](Extending-GeoParquet-in-MobilityDB) — the companion pages, whose findings are of the same class: a standard whose own published artefacts disagree.
- [Standards conformance in MobilityDB](Standards-Conformance-in-MobilityDB) — the stance both pages follow.
- OGC API — Moving Features Part 1: <https://docs.ogc.org/is/22-003r3/22-003r3.html>. Schemas: <https://schemas.opengis.net/ogcapi/movingfeatures/part1/1.0/openapi/>.
