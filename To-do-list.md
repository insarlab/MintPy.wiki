## Technical features

+ add `mintpy.load.autoPath` for isce, aria

+ support .unw file input in tropo_pyaps3.py

+ Conda installation

+ Add interactive jupyter notebook using Google Colab, so that one can run those example using a web browser only. 

+ Setup circle CI to do:
  - run $MINTPY_HOME/test/test_smallbaselineApp.py
  - add unit test for the most vulnerable functions
  - test PyAPS
  - update docker image
  - (maybe even) update conda build

+ add `save_geotiff.py` to export products to .tiff format, then one can use gdal to export them to a various GIS format.

+ add `utils/writefile/write_binary()` similar to read_binary() to be generic, and retire those individual functions.

## Algorithm features

+ support multilooking during load_data, to better handle the large dataset.
  - for unwrapPhase, complex multilooking should be applied; and spatial coherence should be re-estimated based on the multilooked unwrapped interferogram because averaging spatial coherence does not make sense.
  - for geometry, nearest neighbor sampling should be used instead of averaging.

+ output uncertainty time-series
