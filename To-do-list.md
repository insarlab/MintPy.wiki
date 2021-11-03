## version 1.3.2

+ Move all the images from yunjunz's personal website to mintpy's GitHub wiki repo, for better independency and more robust against the firewalls from countries to wordpress.com

+ PyAPS code cleanup:
   - move pyaps to insarlab
   - support reading credential from HOME dir
   - remove obsolete test script and convert test_ECMWF.ipynb to test_pyaps.py [re-check test data and upload to zenodo if necessary]
   - update conda-forge version/url and install note on github

+ mintpy installation note update:
   - remove pyaps dependencies from mintpy repo
   - add `conda -c conda-forge install mintpy` on README
   - use installation.md for `pip install` and `install from source`, with Linux as the example, followed by account setups; and extra notes for macOS and windows.


## Technical features

+ timeseries2velocity.py:
   - rename to ts2time_func.py
   - save the output as timeFunc.h5 and timeFuncStd.h5. This would 1) eliminate the special "--nosearch" consideration of `view.py velocity.h5 dset` and 2) improve the visualization of the velocity file because velocity and velocityStd usually has very different color range.

+ add example datasets for ISCE-2/alosStack.

+ add example datasets for ISCE-2/stripmapStack using AlosAT424 dataset on Kirishima.

+ view: support fault overlay for geocoded files from public available dataset.

+ save_kmz_timeseries:
   - customizable levels of steps/details
   - write a guide to related details to the "eye alt" on Google Earth to guide users
   - write a guide to find the memory limit of each computer and convert it to the setting of the script.
   - define the initial Y-axis range of the time-series plot for the whole image. This range is currently scaled to each point, thus difficult to have a comparable view among different points.

+ Add documents on using [Panoply](https://www.giss.nasa.gov/tools/panoply/) to visualize HDF5 files, similar to [ARIA example](https://aria.jpl.nasa.gov/node/100).

+ Add interactive jupyter notebook using Google Colab, so that one can run those example using a web browser only. 

+ Setup circle CI to do:
  - add unit test for the most vulnerable functions
  - update docker image
  - (maybe even) update conda build

+ add `mintpy.utils.print()` for flexible printing and logging
   - bool argument `print_msg` to replace vprint() in view.py.
   - bool argument `log` to turn on/off logging to a local file `mintpy.log` in the current directory via [`rich.console`](https://rich.readthedocs.io/en/latest/console.html#file-output)
   - str argument `syntax` such as "python", "bash", "csh", "cfg", etc. to highlight output syntax via [`rich.syntax`](https://rich.readthedocs.io/en/latest/syntax.html#)

+ add API document with usage extracted from code and with the source link, e.g. [geocube](https://corteva.github.io/geocube/stable/geocube.html#)

## Algorithm features

+ output uncertainty time-series
