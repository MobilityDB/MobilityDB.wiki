<img src="https://docs.mobilitydb.com/pub/mobilitydb-logo.png" width="200" alt="MobilityDB Logo" />

<img src="https://docs.mobilitydb.com/pub/meos-logo.png" width="200" alt="MEOS Logo" />

[MobilityDB](https://www.mobilitydb.com) is a database management system for moving object geospatial trajectories, such as GPS traces. It adds support for temporal and spatio-temporal objects to the [PostgreSQL](https://www.postgresql.org/) database and its spatial extension [PostGIS](http://postgis.net/).

[MEOS](https://www.libmeos.org) (Mobility Engine, Open Source) is a C library which enables the manipulation of temporal and spatio-temporal data. It is based on MobilityDB's data types and functions.

This document explains the software architecture for enabling the generation of both MobilityDB and MEOS libraries using the same codebase.

<img src="https://docs.mobilitydb.com/pub/mobilitydb_meos.png" width="400" alt="MobilityDB MEOS architecture" />

The figure above shows the three main code directories of the MobilityDB repository.
* ```meos``` contains code specific to MEOS
* ```postgis``` contains code from PostGIS
* ```mobilitydb``` contains code specific to MobilityDB

The figure also shows how these directories are used for building the MobilityDB and the MEOS libraries.

* MEOS includes code from the ```meos``` and ```postgis``` directories
* MobilityDB includes code from the ```meos```, ```postgis```, and ```mobilitydb``` directories

As can be seen in the figure, some code in the ```meos``` directory is not used for MobilityDB. This includes
* the ```postgres``` directory containing some code borrowed from PostgreSQL. The directory contains code for manipulating base data types (```boolean```, ```integer```, ```float```, and ```text```) and time data types (```timestamptz``` and ```Interval```), as well as hash and sort functions.
* some function wrappers that hide the internal implementation details. Such code can be found in files whose suffix is ```_meos.c``` or functions that are conditionally compiled  using```#if MEOS ... #endif```.

Similarly, some code in the ```postgis``` directory is not used for MEOS. This includes
* the ```libpgcommon``` directory containing code specific to PostgreSQL.

The advantage of this architecture is to enable the use of a single basecode for both libraries MobilityDB and MEOS. This ensures that programs using MEOS have the same behaviour as MobilityDB. A typical use case is in streaming applications that process the more recent observations of mobility data in main memory and when these observations are no longer needed then can be sent to a MobilityDB database.



