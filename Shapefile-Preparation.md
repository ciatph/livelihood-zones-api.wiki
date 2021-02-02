
## Content

- [Requirements](#requirements)
- [Cleaning the Shapefile for PostgreSQL Input](#cleaning-the-shapefile-for-postgresql-input)

---

## Requirements

1. Shapefile with SRS = EPGS 4326
The shapefile's GeoJSON data aims to be mostly used on a [leafletjs](https://leafletjs.com/) web map, and therefore  its SRS must be adjusted to match with those that leaflet uses, if it doesn't already. Currently, leaflet only supports displaying EPSG 4326, 3857, 3395 and 900913.
2. The shapefile should be able to be imported into PostgreSQL without errors. To ensure its validity, follow the notes and instructions on the section [**Cleaning the Shapefile for PostgreSQL Input**](#cleaning-the-shapefile-for-postgresql-input) before proceeding with the migration.

## Cleaning the Shapefile for PostgreSQL Input

Check the final shapefile to enable a smooth import to PostgreSQL. Often, it needs be processed further to ensure an error-free migration.

1. Open QGIS and load the shapefile as a **Layer**.
2. Update the CRS to 4326.
   - Right + click the layer, select Properties
   - Select Source
   - Edit the CRS and Save.
   > **INFO:** This step looks to be not working correctly, when editing the SRS of an existing non-4326 shapefile
3. Delete the miscellaneous attributes
   - Right + click the layer, select **Properties**
   - Select **Fields** from the left tabs.
      - Press the Edit button at the top bar.
      - Select all fields that are not needed to be displayed on the web map.
      - Press the Delete button on the top bar.
4. Scan the shapefile for errors.
   - Open the **Toolbox** button on the topmost right menu.
   - Select **Vector geometry** -> **Check validity**
   - Check that the layer is selected. Use default values for other input.
   - Press the Run button
   - Wait for the process to finish.
5. (3) layer logs will be created after step #4.
   - Open the **Attributes Table** of the "Error output" layer to view the errors.
6. Fix the erroneous layers, if any are reported on the Attributes Table of the "Error output" layer. This is necessary because they will halt the import to PostgreSQL, or the import may succeed but leafletjs will not render the erroneous GeoJSON. 
   - Highlight/select the original layer
   - Go to **Vector geometry** -> **Fix geometries**
   - A fixed layer will be created.
7. Save the fixed layer from step #6 into a new shapefile.