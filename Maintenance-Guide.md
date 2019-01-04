# Building Docs:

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

# Deploying to pip:

# Deploying to anaconda: