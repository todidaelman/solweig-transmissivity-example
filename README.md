# SOLWEIG with tree cover transmissivity: example

Example of running SOLWEIG ([umep-solweig](https://github.com/todidaelman/umep-solweig),
branch `feat/treecover-transmissivity`) with `vegetationscheme = 2`: a full-pixel
vegetation shadow and a Lambert-Beer transmissivity per tree, from a tree cover
raster and a leaf area density per tree id.

## Getting the example

```
git clone https://github.com/todidaelman/solweig-transmissivity-example.git
cd solweig-transmissivity-example
```

Without git: on GitHub, choose **Code → Download ZIP** and unzip the folder.

## Installation

The package needs GDAL, which is best installed with conda (pip often fails on
Windows).

```
conda create -n solweig-veg python=3.11
conda activate solweig-veg
conda install -c conda-forge gdal scikit-learn matplotlib rasterio jupyter

pip install "git+https://github.com/todidaelman/umep-solweig.git@feat/treecover-transmissivity"
```

Check the installation:

```
python -c "import umep_solweig.skyviewfactor; print('umep-solweig installed')"
```

## Running the example case

Open `showcase_transmissivity.ipynb` from this folder (with the `solweig-veg`
environment as kernel) and run all cells. The inputs are in `example_case/`;
the outputs are written to `example_case/output_intermediate/` and
`example_case/output_solweig/`. 

The notebook takes you through the steps to setup a simulation.

## Contents

| Folder / file | |
|---|---|
| `solweig_transmissivity_example.ipynb` | the example case, step by step |
| `example_case/input_spatial/` | DSM, DEM, CDSM, TDSM and tree cover raster |
| `example_case/input_meteo/` | meteorological forcing file |
| `example_case/input_settings/` | SOLWEIG config and parameters JSON (with `treecover_lut`) |