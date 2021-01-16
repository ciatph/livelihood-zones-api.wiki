The shapefile to be served from this api should be processed further, to enable a smooth import to PostgreSQL.

## Content

- [Requirements](#requirements)
- Cleaning the Shapefile

---

## Requirements

1. Shapefile with SRS = EPGS 4326
   - The shapefile's GeoJSON data aims to be mostly used on a [leafletjs](https://leafletjs.com/) web map, and therefore  its SRS must be adjusted to match with those that leaflet uses, if it doesn't already. Currently, leaflet only supports displaying EPSG 4326, 3857, 3395 and 900913.
2. The shapefile should be able to be imported into PostgreSQL without errors. To ensure its validity, follow the notes and instructions on the section [**Cleaning the Shapefile**](#cleaning-the-shapefile) before proceeding with the migration.
3. PostgreSQL
   - version 9.5+
   - PostGIS extension