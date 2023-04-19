### Before new release

+ add a released version tag in `version.release_history`
   - except for pyaps and pysolid, which are using `setuptools-scm` based on git.

### After new release

+ update pypi archive following [PyPI distribution](https://github.com/insarlab/MintPy/wiki/PyPI-distribution-with-pip-install)
   - This is auto-triggered via GitHub Actions for mintpy, pysolid and pyaps.

+ update conda-forge archive in https://github.com/conda-forge/mintpy-feedstock
   - This is auto-triggered in the conda-forge feedstock repo for mintpy, pysolid and pyaps.
   - Manually changes are required if:
       - If there are changes of dependencies (in setup.py, requirements.txt files, etc.)
       - [For MintPy only] If new executable scripts are added, or existing executable scripts are removed, update the `meta.yaml/build/entry_points` in the feedstock repo.