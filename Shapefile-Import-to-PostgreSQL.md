## Requirements

1. PostgreSQL 9.5+
   - with PostGIS extensions installed and enabled on the target database
2. Error-free shapefile
   - the shapefile should be able migrate seamlessly to the postgres DB
   - follow the steps mentioned in the [**Shapefile Preparation**](https://github.com/ciatph/livelihood-zones-api/wiki/Shapefile-Preparation) guide for more information

## Steps

1. Create a database in which to import the shapefile.
2. Enable the available PostGIS extensions for the database. Minimum extension to activate is: `postgis`. 
   - This can be activated using the PgAdmin GUI, under **Servers** -> **[SERVER_NAME]** -> **Databases** -> **[DATABASE_NAME]** -> **Extensions**.
3. Run postgresql's **shp2pgsql** utility to import the shapefile as SQL data into PostgreSQL. Follow the format below:  
   `shp2pgsql -I -s 4326 -W "latin1" CleanShapefile.shp <TABLE_NAME> | psql -d <DB_NAME> -U postgres -h <HOST_NAME>`