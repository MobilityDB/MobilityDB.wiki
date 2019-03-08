# Welcome to the MobilityDB wiki!


***
## A dataset for Bakli
March 8th, 2019

Requirements: diverse geometry types and around 1GB of data
Prerequisites: PostgreSQL, PostGIS, shp2pgsql

Download:

`wget -N --progress=dot:mega "http://download.geofabrik.de/asia/china-latest-free.shp.zip`

Unzip:

`bunzip2 china-latest-free.shp.zip`

Import (creates and inserts into the table roads):

`shp2pgsql -s 4326 -S gis_osm_roads_free_1 roads | psql -d berlinshp`

Query!


_Thiago_
***

