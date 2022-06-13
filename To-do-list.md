+ add `mintpy.multilook.method = nearest, mean, median` option for observation dataset, e.g. unwrapPhase/coherence, range/azimuthOffset(Std), offsetSNR. For geometry & connComp, it's hardwired to `nearest`.

+ In `data.rsc` file, save `AZIMUTH/RANGE_PIXEL_SIZE` in full resolution, with `A/RLOOKS=1`; then in `prep_isce.prepare_stack/geometry()`, calculate A/RLOOKS on the fly, and update `AZIMUTH/RANGE_PIXEL_SIZE`. To support dataset with different resolutions, such as ionStack.h5 and timeseriesIon.h5; or offset stacks.

+ merge `unwrap_error_bridging.py` and `unwrap_error_phase_closure.py` into `unwrap_error.py`.

+ circle CI to update docker image (https://github.com/insarlab/MintPy/pull/696)

+ Move all the images from yunjunz's personal website to a github repo (mintpy wiki, mintpy-tutorial, or create a new one just for images, or yunjunz's github page?), for better independency and more robust against the firewalls from countries to wordpress.com


### Technical features

+ `mintpy.constants` module for all the used constant parameters and values.

+ Explore the GPU-speedup with [`cupy`](https://docs.cupy.dev/en/stable/reference/generated/cupy.linalg.lstsq.html#cupy.linalg.lstsq) for `ifgram_inversion.py`

+ Move the user forum to Discourse for a better interaction experience.

+ timeseries2velocity.py:
   - save the output as velocity.h5 and velocityStd.h5. This would 1) eliminate the special "--nosearch" consideration of `view.py velocity.h5 dset` and 2) improve the visualization of the velocity file because velocity and velocityStd usually has very different color range.

+ add example datasets for ISCE-2/alosStack.

+ add example datasets for ISCE-2/stripmapStack using AlosAT424 dataset on Kirishima.

+ view: support fault overlay for geocoded files from public available dataset.

+ save_kmz_timeseries:
   - customizable levels of steps/details
   - write a guide to related details to the "eye alt" on Google Earth to guide users
   - write a guide to find the memory limit of each computer and convert it to the setting of the script.
   - define the initial Y-axis range of the time-series plot for the whole image. This range is currently scaled to each point, thus difficult to have a comparable view among different points.

+ Add interactive jupyter notebook using Google Colab, so that one can run those example using a web browser only. 

+ Add unit test for the most vulnerable functions

+ add `mintpy.utils.print()` for flexible printing and logging
   - bool argument `print_msg` to replace vprint() in view.py.
   - bool argument `log` to turn on/off logging to a local file `mintpy.log` in the current directory via [`rich.console`](https://rich.readthedocs.io/en/latest/console.html#file-output)
   - str argument `syntax` such as "python", "bash", "csh", "cfg", etc. to highlight output syntax via [`rich.syntax`](https://rich.readthedocs.io/en/latest/syntax.html#)

+ add API document with usage extracted from code and with the source link, e.g. [geocube](https://corteva.github.io/geocube/stable/geocube.html#)

### Algorithm features

+ output uncertainty time-series
