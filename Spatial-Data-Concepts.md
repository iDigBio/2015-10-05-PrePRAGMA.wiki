Reed and Aimee

## Vector Data:  

Geospatial data best represented in vector format is usually thought of as points, lines, or polygons.  Depending on the scale, different types of data are appropriate to be represented as points.  Species occurrences, Administrative boundaries, like country, state, or other geo-political units are examples of polygon data.

## Raster Data:  

Geospatial data best represented in raster format generally has values at every point.  The area to be represented is split up into a grid, with each grid cell containing a value. Elevation, temperature, precipitation are examples of data generally represented as raster.

## Sample Datasets:

Available on your Windows Virtual Box Desktop in the Data folder
* Elevation: alt.tif
* Country boundaries: TM_WORLD_BORDERS_SIMPL-0.3.shp
* Indonesia: IDN_adm
* Malaysia: MYS_adm 
* Philippines: PHL_adm
* Thailand: THA_adm
* Multiple levels of Bathymetry: ne_10m_bathymetry_all
* Coastline: ne_10m_coastline
* Marine areas: ne_10m_geography_marine_polys
* Geographic regions: ne_10m_geography_regions_polys
* Lakes: ne_10m_lakes
* Land masses: ne_10m_land
* Minor islands: ne_10m_minor_islands
* Oceans: ne_10m_ocean
* Populated places/cities: ne_10m_populated_places
* Reefs: ne_10m_reefs
* Rivers and Lakes: ne_10m_rivers_lake_centerlines

### Some resources: 
**World borders:**  http://thematicmapping.org/downloads/world_borders.php
**Global administrative boundaries:**  http://www.gadm.org/country 
**Natural earth data:** http://www.naturalearthdata.com/ 


## QGIS tools: 

The QGIS application has several ways to do most common operations in QGIS:  from the top menu, from the button bar, and from the shortcut on the left side of the table of contents.  The large area on the right is called the canvas.

You can modify the tools available as shortcuts by choosing the View menu item at the top of QGIS, then choosing ‘Toolbars’.  Panels will open when you begin a task for which they are appropriate, such as the ‘Identify’ function on the button bar.  If you accidentally close the listing of layers on the canvas, you can turn that on again by choosing ‘Layers’ option under Panels.

### Symbolize 
 
Either double click on the layer name or right click, then choose ‘Properties’.  
* The **General** tab will give you name, filename, and projection information (Coordinate Reference System, CRS)
* The **Style** tab will allow you to change symbols and colors to be displayed on the canvas
