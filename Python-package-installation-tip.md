**Use `conda` pacakge management system**: `conda` is a convenient package management software that can install both python non-python programs. See [here](https://docs.conda.io/projects/conda/en/latest/user-guide/install/index.html) for the installation. Alternatively, you can also use [virtualenv](https://www.google.com/search?sca_esv=558180114&sxsrf=AB5stBiUwosEJnYsbElD68kEms-JZbUs5g:1692384504234&q=pip+virtualenv&spell=1&sa=X&ved=2ahUKEwifxMrJ7-aAAxUklIkEHa86AdwQkeECKAB6BAgKEAE).


**Create the virtual environment**: Create a Python virtual environment for each project to prevent dependency issues. You can create a virtual environment by
```bash 
conda create -n <any environment name you like> python=<version you like>
```
and enter the environment by 
```bash 
conda activate <any environment name you like>
```

**Use `mamba` to save time**: `conda` is notoriously slow when installing a new package. Use `mamba` to save your time, which offers the same functionality as conda but is substantially faster.
```bash
conda install -c conda-forge mamba -y
```


**Record your python package essentials**: It is often a good idea to create a list of essential python packages for your projects. Here is mine.
```
mamba install -c conda-forge graph-tool scikit-learn numpy numba scipy pandas polars networkx seaborn matplotlib gensim ipykernel tqdm python-igraph jupytext -y
```