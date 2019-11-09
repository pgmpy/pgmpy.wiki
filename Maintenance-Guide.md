# Building Docs:
Dependencies:
1. sphinx
2. nbsphinx
3. numpydoc

Directory structure:
```
|- pgmpy
|- pgmpy_docs
       |- html (git repo pointing to: git@github.com:pgmpy/pgmpy.github.io.git)
       |- doctrees
```
For building docs:

```bash
cd pgmpy/docs
make html
```

After the docs are built:
```bash
cd pgmpy_docs/html
git add *
git commit -m
git push origin master
```
# Checklist before creating package to deploy:
1. Check if `pgmpy.__version__` has been updated.
2. Check if `CHANGELOG` has all the changes.

# Deploying to pypi:
Step 1: Verify that the file `.pypirc` exists. If not create one with the following content:
```
[distutils]
index-servers=
    testpypi
    pypi
 
[testpypi]
repository = https://testpypi.python.org/pypi
username = name_of_the_user
password = hunter2
 
[pypi]
repository = https://pypi.python.org/pypi
username = name_of_the_user
password = hunter2
```
Step 2: Make sure the `dist/` dir is clean. Build the distribution package using: `python setup.py sdist bdist_wheel`. This should generate a couple of files in `dist/`.  
Step 3: Install `twine` with `conda install twine`.  
Step 4: Upload package to testpypi using:
```
twine upload --repository-url https://test.pypi.org/legacy/ dist/*
```
Step 5: Test that everything works on testpypi. To install the package use:
```
python3 -m pip install --index-url https://test.pypi.org/simple/ pgmpy
```
Step 6: Upload to pypi using:
```
twine upload dist/*
```

# Deploying to anaconda:
We build anaconda package from the pypi package. So, always deploy to pypi before building for conda.
Step 1: Check if `anaconda-client`, `conda-build`, `conda-verify` are installed else:
```
conda install anaconda-client conda-build conda-verify
```
Step 2: Make sure `meta.yaml` files exist in the base dir. Update the version and sha256 fields.
Step 3: Make sure `conda_builds` dir exists.
Step 4: To build the packages run:
```
conda build meta.yml --python 3.5 --python 3.6 --python 3.7 --output-folder conda_builds --numpy <latest_numpy_version>
```
Step 4: Convert the built package for other platforms
```
conda convert --platform {osx-64,linux-32,linux-64,win-32,win-64} conda_builds/linux-64/pgmpy-<version>-py35_0.tar.bz2 -o conda_builds/
conda convert --platform {osx-64,linux-32,linux-64,win-32,win-64} conda_builds/linux-64/pgmpy-<version>-py36_0.tar.bz2 -o conda_builds/
conda convert --platform {osx-64,linux-32,linux-64,win-32,win-64} conda_builds/linux-64/pgmpy-<version>-py37_0.tar.bz2 -o conda_builds/
```
Step 5: Upload package to anaconda cloud
```
anaconda login
# Do this for each build package
anaconda upload /conda-builds/linux64/pgmpy<version_etc>.tar.bz2
```