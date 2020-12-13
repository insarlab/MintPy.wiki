## Technical features

+ add example datasets for ARIA and isce/stripmapStack.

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

+ output uncertainty time-series
