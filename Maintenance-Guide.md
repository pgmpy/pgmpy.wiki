# Building Docs:
Install Dependencies:
```
pip install sphinx nbsphinx numpydoc sphinx_rtd_theme sphinx-copybutton sphinx-design sphinxext-opengraph sphinx_sitemap
```

Directory structure:
```
|- pgmpy
|- pgmpy_notebook
|- pgmpy_docs
       |- html (git repo pointing to: git@github.com:pgmpy/pgmpy.github.io.git)
       |- doctrees
```
Update the pgmpy version in pgmpy/docs/conf.py.

Before building docs two symlinks need to be added:
1. `pgmpy/examples` should be symlinked to `docs/examples` dir. [run `ln -s $PWD/examples $PWD/docs/examples` in Linux]
2. `pgmpy_notebook/notebooks` should be symlinked to `docs/detailed_notebooks` dir.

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
2. Check if version is updated in `meta.yaml`.
3. Check if `CHANGELOG` has all the changes.

# Deploying to pypi:
From 0.1.10:
```
git push origin dev:release
```

The previous process was:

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
```bash
twine upload --repository-url https://test.pypi.org/legacy/ dist/*
```
Step 5: Test that everything works on testpypi. To install the package use:
```bash
python3 -m pip install --index-url https://test.pypi.org/simple/ pgmpy
```
Step 6: Upload to pypi using:
```bash
twine upload --repository-url https://upload.pypi.org/legacy/ dist/*
```

# Deploying to anaconda:
We build anaconda package from the pypi package. So, always deploy to pypi before building for conda.  
Step 1: Check if `anaconda-client`, `conda-build`, `conda-verify` are installed else:
```bash
conda install anaconda-client conda-build conda-verify
```
Step 2: Make sure `meta.yaml` files exist in the base dir. **Update the version in `meta.yaml`.**  
Step 3: Make sure `conda_builds` dir exists.  
Step 4: To build the packages run:
```bash
conda build meta.yaml --python 3.10 --output-folder conda_builds --numpy <latest_numpy_version>
conda build meta.yaml --python 3.11 --output-folder conda_builds --numpy <latest_numpy_version>
conda build meta.yaml --python 3.12 --output-folder conda_builds --numpy <latest_numpy_version>
conda build meta.yaml --python 3.13 --output-folder conda_builds --numpy <latest_numpy_version>
```
Step 4: Convert the built package for other platforms
```bash
conda convert --platform 'all' conda_builds/linux-64/pgmpy-<version>-py310_<build_no>.tar.bz2 -o conda_builds/
conda convert --platform 'all' conda_builds/linux-64/pgmpy-<version>-py311_<build_no>.tar.bz2 -o conda_builds/
conda convert --platform 'all' conda_builds/linux-64/pgmpy-<version>-py312_<build_no>.tar.bz2 -o conda_builds/
conda convert --platform 'all' conda_builds/linux-64/pgmpy-<version>-py313_<build_no>.tar.bz2 -o conda_builds/
```
Step 5: Upload package to anaconda cloud
```bash
anaconda login
# Upload all the packages to conda
for path in $(find conda_builds -name "pgmpy-<version_number. eg:0.1.9>-*.tar.bz2")
do
anaconda upload $path
done
```
# Create new release on github
Step 1: Tag the latest commit as: v0.<int>.<int>

Step 2: Push the commit to upstream:
```bash
git push upstream v0.<int>.<int>
```

Step 3: Create a new release on github and upload files from `pgmpy/dist` dir.

# Generating and deploying benchmarks

1. Clone the repository: https://github.com/pgmpy/pgmpy-benchmarks
2. Install asv using: `pip install asv`
3. Generate benchmarks using: `asv run`
4. Deploy using: `asv gh-pages`