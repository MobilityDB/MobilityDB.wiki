
Unzip the file (e.g. in the home directory):

tar -xjvf brussels.tar.bz2


Connect to the DBMS:

`psql`

Create a proper database or skip to create a schema.

`create database mydb;`

`\c mydb`

`create extension postgis;`

`create extension pgrouting;`

Create a schema:

`create schema brussels;`

Import data:

`\i ~/brussels_configuration.sql`

`\i ~/brussels_pointsofinterest.sql`

`\i ~/brussels_ways_vertices_pgr.sql`

`\i ~/brussels_ways.sql`
