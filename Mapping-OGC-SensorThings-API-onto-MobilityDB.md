# Mapping OGC SensorThings API onto MobilityDB

[OGC SensorThings API 2.0](https://docs.ogc.org/is/23-019/23-019.html) (OGC 23-019, approved 2026-09-14, published 2026-11-04) is the OGC standard for serving observations: a Thing, its Locations, its Datastreams and their Observations, read and written over OData 4.01 and MQTT. It rests on [Observations, Measurements and Samples](https://www.ogc.org/standards/om/) (ISO 19156:2023) and describes the result of an observation in [SWE Common 3.0](https://docs.ogc.org/is/24-014/24-014.html).

MobilityDB does not implement SensorThings API. This page states how the SensorThings data model maps onto MobilityDB's temporal types, what the standard leaves to a server, and the points it leaves open, each quoted from OGC 23-019 and resolved by the [stance](Standards-Conformance-in-MobilityDB).

SensorThings and [OGC API — Moving Features](Implementing-OGC-API-Moving-Features-in-MobilityDB) describe the same data from two sides. SensorThings keeps the observations of a Thing, one row per instant. Moving Features keeps the Thing's movement and properties as functions of time. MobilityDB stores the second form, and every SensorThings entity set listed below is a reading of it.

## The conformance classes

| class | URI under `http://www.opengis.net/spec/sensorthings/2.0/conf-class/` |
|---|---|
| A.1 HTTP | `binding/http`, prerequisites A.4 and A.5 |
| A.2 WebSub | `binding/http/websub`, prerequisite A.1 |
| A.3 MQTT | `binding/mqtt`, prerequisites A.4 and A.5 |
| A.4 Data Model | `datamodel/core` |
| A.5 Abstract API | `api/abstract`, tested through A.6 Read (`api/read`) and A.7 Create, Update and Delete (`api/cud`) |

Clause 12 states how a SensorThings service joins the OGC API family:

> None of the elements specified conflict with any elements specified by the OGC SensorThings API Standard, and can thus be added to the Service Document (Clause 9.9.2.2) for OGC API — Common compatibility.

The landing page it names, `http://www.opengis.net/spec/ogcapi-common-1/1.0/req/landing-page`, is the one [MobilityAPI](https://github.com/MobilityDB/MobilityAPI) already serves ([Implementing OGC API — Common in MobilityDB](Implementing-OGC-API-Common-in-MobilityDB)).

## The data model in MobilityDB's types

| SensorThings 2.0 | MobilityDB |
|---|---|
| The HistoricalLocations of a Thing, each a `time` (`TM_Instant`) and its Locations | the instants of one temporal value: a `tgeompoint` or `tgeogpoint` when every Location is a point, a `tgeometry` otherwise, a `tpose` when the Locations are GeoPose |
| Location with `encodingType` `application/geo+json`, `application/vnd.ogc.wkt` or `application/vnd.ogc.fg+json` | the geometry of one instant |
| Location with `encodingType` `application/geopose+json` (Listing 6: `position` and `quaternion`) | a `pose`; the listing is a GeoPose Basic-Quaternion document, the class `pose_as_geopose` writes by default ([Generalizing OGC GeoPose in MobilityDB](Generalizing-OGC-GeoPose-in-MobilityDB)) |
| Datastream whose `resultType` is a SWE Common `Quantity`, `Count`, `Boolean` or `Category`/`Text` | a `tfloat`, `tint`, `tbool` or `ttext` |
| Datastream whose `resultType` is a `DataRecord` | one temporal value per field, over the same instants |
| Observation `phenomenonTime` (`TM_Object`) | the timestamp of an instant, or a `tstzspan` |
| Observation `validTime` (`TM_Interval`) | a `tstzspan` |
| Observation `resultTime` (`TM_Instant`) | a `timestamptz` |

The interval a `phenomenonTime` writes has the bounds a `tstzspan` has by default. Section 9.3.3 states:

> If the end time is present, the TM_Object is a time interval with an "open" end, meaning that the end-time is not part of the interval.

So `[start, end)`, which is how a `tstzspan` is written when its bounds are left unstated.

The filter functions a SensorThings server declares in its service document (Section 9.9.2.2, Listing 39) are `geo.distance`, `geo.intersects`, `geo.length` and `st_contains` to `st_within`, each over two geometries. None takes a time, so none asks where a Thing is during a period, when it enters an area, or how near two Things come. Those are the questions MobilityDB answers over the temporal values above, and Moving Features is where it publishes them.

## Points SensorThings API 2.0 leaves open

### 1. The position of a Thing between two HistoricalLocations

Section 8.4 defines a Location by the present alone:

> A Thing's Location entity is defined as the last known location of the Thing.

Section 8.5 gives the HistoricalLocations of a Thing the role of modelling "the path observed by a moving Thing", with a drone that records "the trajectory through which it flies". Nothing in the standard says where the Thing is between two of them. OGC 23-019 contains no statement of interpolation.

Each reading says something about the Thing. Step says the drone holds its last observed position until the next fix. Linear says it flies straight at a constant speed between fixes. Neither is known from the HistoricalLocations. A discrete reading says the Thing was at each Location at its time and asserts nothing in between.

*Resolution:* rule 2 of the stance. OGC Moving Features writes the interpolation of every temporal geometry as an explicit `interpolation` member, with values among them `Discrete`, `Step` and `Linear`. MobilityDB requires that member when reading MF-JSON. The HistoricalLocations of a Thing are read as `Discrete` unless the Thing states otherwise. That is the one reading that asserts nothing the observations do not show.

*Candidate for the standard:* an optional `interpolation` attribute on Thing, with the values of OGC Moving Features, read as `Discrete` when absent.

### 2. The value of a Datastream between two Observations

The same silence holds for results. An Observation provides "a value for an ObservedProperty of a Feature" at its `phenomenonTime`, and SWE Common's `resultType` describes the value's structure and unit, not how it varies between two Observations. A temperature read every minute is a continuous quantity. A door's open state is a step function. A count of passing vehicles has no value between its Observations. A client cannot tell these apart from a Datastream.

*Resolution:* rule 2, as in point 1. A Datastream is read as `Discrete` unless it states otherwise, and OGC Moving Features' `interpolation` member says how its temporal property varies.

*Candidate for the standard:* an optional `interpolation` attribute on Datastream, with the values of OGC Moving Features, read as `Discrete` when absent.

### 3. Several Locations of one Thing at one instant

A HistoricalLocation links to its Locations with multiplicity `1..*` (Table 9), and Section 7.7.3 states:

> For a Thing having multiple Locations, these Locations MAY be in same encodingTypes OR the encodingTypes MAY be in different spaces (e.g., one encodingType in Geometrical space and one encodingType in Topological space).

Locations in different spaces describe one position twice, such as coordinates and a room. Locations in the same space at the same instant are not explained: the standard does not say whether they form one extent or several alternatives.

*Resolution:* rule 2. A temporal geometry of OGC Moving Features has one geometry at each instant. The Locations of one HistoricalLocation form one temporal value per space, and several Locations in the same space are read as one geometry, their collection, which is the place the Thing occupies.

*Candidate for the standard:* state that the Locations of one HistoricalLocation in one space describe together the place the Thing occupies at its `time`.

### 4. Whether a read-only service conforms to the Abstract API

Every requirement of the class Create, Update and Delete is conditional on the service modifying data. Requirement 22 states:

> A service that supports data modification SHALL advertise the requirements class http://www.opengis.net/spec/sensorthings/2.0/req-class/api/cud in its service document.

Requirements 23 to 32 open the same way: "A service that supports data modification SHALL support …". A read-only service is therefore one the requirements admit.

The abstract test suite does not say so. Conformance class A.5, Abstract API (`conf-class/api/abstract`), lists two conformance tests, A.6 Read and A.7 Create, Update and Delete, and A.7's first test, A.38, validates "that the CUD capability is advertised". Abstract test A.2 of the HTTP binding has A.5 as its prerequisite. Read literally, a read-only service passes A.6, fails A.38, and so cannot claim A.5 or, through A.2, the HTTP binding it answers over.

The standard's own example does not read it that way. The service document of Section 9.9.2.2 (Listing 39) advertises the modification requirements one by one, `cud/deep_update`, `cud/filtered_delete`, `cud/json_patch` and `cud/replace`, so a server states which parts of the class it supports rather than taking the class whole.

*Resolution:* rule 1 of the stance. Requirements 22 to 32 are the normative statements, and each applies to "a service that supports data modification". A service that advertises no `req-class/api/cud` conforms to A.5 through A.6 alone, and A.7 applies to a service that advertises it.

*Candidate for the standard:* state in conformance class A.5 that A.7 applies to a service advertising `http://www.opengis.net/spec/sensorthings/2.0/req-class/api/cud`, and that a service advertising none conforms to A.5 through A.6.

## See also

- [Standards conformance in MobilityDB](Standards-Conformance-in-MobilityDB): the stance and the ledger.
- [Implementing OGC API — Moving Features in MobilityDB](Implementing-OGC-API-Moving-Features-in-MobilityDB): the trajectory side of the same data.
- [Generalizing OGC GeoPose in MobilityDB](Generalizing-OGC-GeoPose-in-MobilityDB): the pose a GeoPose Location carries.
- OGC SensorThings API 2.0: <https://docs.ogc.org/is/23-019/23-019.html>.
