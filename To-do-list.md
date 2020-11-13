## Technical features

+ add example datasets for ARIA and isce/stripmapStack.

+ test the IO speed of indexing in h5py dataset for the 1st dimension of 3D matrix, considering different slicing scenarios in time/space dimension.
   - ds[flag, r0:r1, c0:c1]
   - ds[flag.nonzero()[0], r0:r1, c0:c1]
   - ds[:, r0:r1, c0:c1][flag]

+ beat down the memory/runtime for 1) dem_error.py following the style of ifgram_inversion.py and 2) geocode.py with very large dataset.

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
