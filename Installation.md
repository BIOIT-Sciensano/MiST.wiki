## Conda installation

MiST and all associated dependencies can be installed through `conda`.

```bash
conda create -n mist python=3.11
conda activate mist
conda install bioconda::mist_typing -c bioconda -c conda-forge
```

Alternatively, faster package managers such as `mamba` or `pixi` can be used. 

```bash
mkdir mist
cd mist
pixi init
pixi config set default-channels '["conda-forge", "bioconda"]'
pixi add mist_typing
```

-----

## Manual installation

### Dependencies

The following dependencies are required.

- [Minimap2](https://github.com/lh3/minimap2)
- [CD-HIT](https://github.com/weizhongli/cdhit)
- [MUMmer4](https://github.com/mummer4/mummer)

The corresponding binaries should be in your PATH to run the workflow.

```bash
export PATH=$PATH:/path/to/minimap2_dir
```

### Installing MiST from pip

Python >=3.11 is recommended for manual installation via Pip.

```
virtualenv mist_env --python=python3.11
source mist_env/bin/activate
pip install mist_typing
```

### Installing MiST from source

```
virtualenv mist_env --python=python3.11
source mist_env/bin/activate
git clone https://github.com/BioinformaticsPlatformWIV-ISP/MiST.git
cd MiST
pip install .
```

This method ensures you get the most recent updates and bug fixes.

-----

## Verifying the installation

After installation, `mist_query` should be available in the `PATH`. The following command can be used to verify that 
the installation was successful.

```
mist_index --version # checks the dependencies required for indexing
mist_query --version # checks the dependencies required for querying
```

**Note:** MLST and cgMLST databases are not included in the installation and must be downloaded separately, see 
[Downloading schemes](downloading-schemes) for more information.
