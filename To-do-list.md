## Technical features

+ add `ref_file` to `writefile.layout_hdf5()` to write the auxliary dataset, similar to the `writefile.write(ref_file)`, so that one could focus on write the primary 2/3D data with `writefile.write_hdf5_block()`

+ detailed instruction on the input data requirements, how it's implemented for the current supported products and suggestions to currently un-supported products.

+ `conda install mintpy`

+ Add documents on using [Panoply](https://www.giss.nasa.gov/tools/panoply/) to visualize HDF5 files, similar to [ARIA example](https://aria.jpl.nasa.gov/node/100).

+ Add interactive jupyter notebook using Google Colab, so that one can run those example using a web browser only. 

+ Setup circle CI to do:
  - add unit test for the most vulnerable functions
  - update docker image
  - (maybe even) update conda build

+ add `utils/writefile/write_binary()` similar to read_binary() to be generic, and retire those individual functions.

## Algorithm features

+ support multilooking during load_data, to better handle the large dataset.
  - for unwrapPhase, complex multilooking should be applied; and spatial coherence should be re-estimated based on the multilooked unwrapped interferogram because averaging spatial coherence does not make sense.
  - for geometry, nearest neighbor sampling should be used instead of averaging.

+ output uncertainty time-series
