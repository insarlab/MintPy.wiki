

We recommend installing MintPy with pip in development mode, a.k.a. `pip install --editable .`. The development mode allows you to install the package without copying files to your interpreter directory (e.g. the `site-packages` directory), thus allowing you to modify/update your source code and have the changes take effect without having to rebuild and reinstall.


### 2. [Generating distribution archives](https://packaging.python.org/tutorials/packaging-projects/#generating-distribution-archives)

```bash
cd $MINTPY_HOME
rm -r *egg-info build dist
python3 setup.py sdist bdist_wheel
python3 -m twine upload --repository testpypi dist/* --verbose
```

### 3. Install via pip

```bash
pip install --index-url https://test.pypi.org/simple/ --no-deps mintpy_test4==1.2.3
```
