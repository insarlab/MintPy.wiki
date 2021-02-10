## Technical features

+ add example datasets for ISCE-2/alosStack.

+ add example datasets for ISCE-2/stripmapStack using AlosAT424 dataset on Kirishima (with GACOS correction test).

+ view: support fault overlay for geocoded files from public available dataset.

+ detailed instruction on the input data requirements, how it's implemented for the current supported products and suggestions to currently un-supported products.

+ `conda install mintpy`

+ Add documents on using [Panoply](https://www.giss.nasa.gov/tools/panoply/) to visualize HDF5 files, similar to [ARIA example](https://aria.jpl.nasa.gov/node/100).

+ Add interactive jupyter notebook using Google Colab, so that one can run those example using a web browser only. 

+ Setup circle CI to do:
  - add unit test for the most vulnerable functions
  - update docker image
  - (maybe even) update conda build

+ add `utils/writefile/write_binary()` similar to read_binary() to be generic, and retire those individual functions.

+ add `mintpy.utils.print()` for flexible printing and logging
   - bool argument `print_msg` to replace vprint() in view.py.
   - bool argument `log` to turn on/off logging to a local file `mintpy.log` in the current directory via [`rich.console`](https://rich.readthedocs.io/en/latest/console.html#file-output)
   - str argument `syntax` such as "python", "bash", "csh", "cfg", etc. to highlight output syntax via [`rich.syntax`](https://rich.readthedocs.io/en/latest/syntax.html#)

+ add API document with usage extracted from code and with the source link, e.g. [geocube](https://corteva.github.io/geocube/stable/geocube.html#)

## Algorithm features

+ output uncertainty time-series
