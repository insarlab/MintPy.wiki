PySAR includes the ability to generate KMZ (Keyhole Markup Zip) files from raw data for easy offline viewing via the `save_kmz_timeseries.py` script. The script takes the data file for which a KMZ file is to be generated as well as a few view parameters and outputs a KMZ file, which contains a series of resources and sub-KML files of the data at various levels of detail (LODs), which can be loaded into a GIS program, such as Google Earth for geospatial analysis.

## What are KML and KMZ files?
KML files, also known as Keyhole Markup Language files, are a specialized, XML based, file standard, developed by Google, to allow for the display of geographic data in Earth Viewer programs, such as its own Google Earth. KML files can hold placemark elements, ground overlays, paths, polygons, and many more specialized elements.

Meanwhile, KMZ files are a compressed ZIP file containing at least one, and often more, KML file(s) as well as various auxiliary resources. They are of particular use when KML files depend on local files, such as specific placemark icons or javascript files, that need to be referenced standardly within the KML files. They are also useful when wanting to load a variety of KML files into an earth viewer program at once.   

[Keyhole Markup Language Docs](https://developers.google.com/kml/)

## `save_kmz_timeseries.py`
The `save_kmz_timeseries.py` script within PySAR takes raw geodetic data files and outputs a KMZ file of that data at multiple levels of detail for loading within a local earth viewer program. It handles reading in the data file, subsetting of the data into regionalized boxes, writing the required KML files, referencing the appropriate auxiliary resources, and zipping all of the files together into a KMZ file. 

The script also embeds a javascript-based interactive plot of the timeseries deformation at each latitude-longitude point included in the original dataset. This allows for the user to select any of the onscreen placemarks and view a timeseries chart displaying the timeseries data from that unique geographic coordinate. The Placemarks are colored onscreen based on their deformation velocity, as computed from a velocity data file.

## A Note on KML and KMZ Performance
KML files are capable of holding a very large amount of data, but earth viewer programs, such as Google Earth, often struggle to display extremely large datasets effectively. As such, a few tradeoffs and specialized file structures have been enabled within `save_kmz_timeseries.py` to increase Google Earth's performance with large data sets.

**1. Multiple Levels of Detail**

By default, PySAR will read in the provided dataset and then subset the data into three separate levels of details: a low resolution, a high-resolution, and a full-resolution. The low-resolution LOD contains 1 point for every 20x20 points in the original file. The high-resolution LOD contains 1 point for every 3x3 points in the original file. And the full-resolution LOD contains every point in the original file. 

Each LOD is displayed at a different zoom-level within Google Earth. On startup, the low-resolution LOD is displayed, while the high-resolution LOD becomes visible around 20km in altitude, and the full-resolution LOD at around 10km in altitude. This ensures that Google Earth only has to load as many Placemark as are on screen currently, which drastically increases performance as fewer Placemarks are onscreen at higher zoom levels.

The full-resolution LOD is presently calculated and presented only for those actions showing signs of active deformation so as to further increase performance.

**2. Regionalized Network Links**

To further increase performance, PySAR splits each LOD into 300x300 point subsets known as regions. Each region is written to a separate KML file, and are then referenced via a "Network Link" in a master level KML file. Google Earth specifically has the ability to load conditionally load Network Link elements based on whether or not the the coordinates dictating their bounding box are on screen at a given moment, so this method ensures that, at high zoom-levels, only as many placemarks as are onscreen at the time are loaded.

## Modifying `save_kmz_timeseries.py`
If you wish to add or modify the levels of detail or other aspects of the KMZ generation process, the function `generate_network_link(inps, ts_obj, box_list, step, lod, output_file=None)` handles the generation and reference linking of the required files. Be sure to handle the the initial reading of the data and filesystem cleanup afterwards.