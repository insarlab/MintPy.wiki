### Before the new release

+ Add a released version tag in `version.release_history`
   - except for pyaps and pysolid, which use `setuptools-scm` based on git.

+ Check potential typos:
   - Go to `MintPy` directory
   - Delete the existing `fix_typos` directory if exists
   - Run `scripts/fix_typos.sh`

### After the new release

+ Update PyPI archive following [PyPI distribution](https://github.com/insarlab/MintPy/wiki/PyPI-distribution-with-pip-install)
   - This is auto-triggered via GitHub Actions for mintpy, pysolid and pyaps.

+ Update conda-forge archive in https://github.com/conda-forge/mintpy-feedstock
   - This is auto-triggered in the conda-forge feedstock repo for mintpy, pysolid and pyaps.
   - Manually changes are required if:
       - If there are changes in dependencies (in setup.py, requirements.txt files, etc.)
       - [For MintPy only] If new executable scripts are added, or existing executable scripts are removed, update the `meta.yaml/build/entry_points` in the feedstock repo.