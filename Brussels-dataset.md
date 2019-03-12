**Compatibility:** OpenStreetMap, PostgreSQL/PostGIS, pgRouting

**Steps:**

1. Unzip the file (e.g. in the home directory):

`tar -xjvf brussels.tar.bz2`


2. Connect to the DBMS:

`psql`

3. Create a proper database or skip to step 4.

`create database mydb;`

`\c mydb`

`create extension postgis;`

`create extension pgrouting;`

4. Create a schema:

`create schema brussels;`

5. Import data:

`\i ~/brussels_configuration.sql`

`\i ~/brussels_pointsofinterest.sql`

`\i ~/brussels_ways_vertices_pgr.sql`

`\i ~/brussels_ways.sql`

The tables are brussels.configuration, brussels.pointsofinterest, brussels.ways_vertices_pgr and brussels.ways


_Thiago_

March 12th, 2019
***
