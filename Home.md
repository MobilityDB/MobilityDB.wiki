# Welcome to the MobilityDB wiki!


***
## Dataset: Belgian administrative areas
March 11th, 2019

Requirements: regions

Prerequisites: PostgreSQL, PostGIS, shp2pgsql

Download:

http://biogeo.ucdavis.edu/data/diva/adm/BEL_adm.zip

Unzip and execute the commands below.

_Thiago_
***


***
## A dataset for Bakli (China)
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

Belgian admnistrative areas

_Thiago_
***

