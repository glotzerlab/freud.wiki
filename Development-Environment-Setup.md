# Development Environment Setup
This script sets up a freud development environment.

*This requires anaconda or miniconda.*

```bash
# Set up channels with conda-forge at the top
conda config --add channels conda-forge

# Create the conda environment for freud-dev
conda create --yes -n freud-dev \
    cython tbb tbb-devel numpy scipy \
    sphinx sphinx_rtd_theme \
    matplotlib bokeh pillow \
    ipython ipykernel jupyterlab \
    tqdm flake8

# Activate the environment
source activate freud-dev

# Pins numpy at the blas version
echo "blas=*=openblas" > $CONDA_PREFIX/conda-meta/pinned
```