# SOLWEIG with per-pixel tree cover transmissivity: example
# SOLWEIG with per-pixel tree cover transmissivity: example

This repository takes you through the steps to run a simulation 
using the python implementation of SOLWEIG ([umep-solweig](https://github.com/todidaelman/umep-solweig), 
branch `feat/treecover-transmissivity`) with the new vegetation shadow 
scheme and the per-pixel computed Lambert-Beer transmissivity. 

New input required compared to the legacy SOLWEIG version:
a tree cover raster giving each and a leaf area density per tree id.
This repository takes you through the steps to run a simulation 
using the python implementation of SOLWEIG ([umep-solweig](https://github.com/todidaelman/umep-solweig), 
branch `feat/treecover-transmissivity`) with the new vegetation shadow 
scheme and the per-pixel computed Lambert-Beer transmissivity. 

New input required compared to the legacy SOLWEIG version:
a tree cover raster giving each and a leaf area density per tree id.

#### Simulation input example

<table>
  <tr>
    <td align="center"><img src="example_case/figures/DSM.png" width="260"><br>DSM</td>
    <td align="center"><img src="example_case/figures/CDSM.png" width="260"><br>Canopy height (CDSM)</td>
    <td align="center"><img src="example_case/figures/treecover.png" width="260"><br>Treecover (<b>new</b>)</td>
  </tr>
<table>

#### Simulation output example

<table>
  <tr>
    <td align="center"><img src="example_case/figures/PathLength_1500D.png" width="260"><br>Path length through vegetation, 15:00</td>
    <td align="center"><img src="example_case/figures/Transmissivity_1500D.png" width="260"><br>Per-pixel transmissivity, 15:00</td>
    <td align="center"><img src="example_case/figures/Tmrt_1500D.png" width="260"><br>Tmrt, 15:00</td>
  </tr>
</table>

## Installation

Run in terminal:

```
git clone https://github.com/todidaelman/solweig-transmissivity-example.git
cd solweig-transmissivity-example
```

Or without git: on GitHub, choose **Code → Download ZIP** and unzip the folder.

## Setting up the environment and installing umep-solweig
## Setting up the environment and installing umep-solweig

The package needs GDAL, which is best installed with conda. 
I suggest you create a new virtual environment (eg "solweig-veg") to 
install the package and its dependencies.
The package needs GDAL, which is best installed with conda. 
I suggest you create a new virtual environment (eg "solweig-veg") to 
install the package and its dependencies.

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

Open `showcase_transmissivity.ipynb` from the solweig-transmissivity-example folder 
(with the `solweig-veg` environment as kernel) and run all cells. 
The inputs are in `example_case/`; the outputs are written to 
`example_case/output_intermediate/` and `example_case/output_solweig/`.
Open `showcase_transmissivity.ipynb` from the solweig-transmissivity-example folder 
(with the `solweig-veg` environment as kernel) and run all cells. 
The inputs are in `example_case/`; the outputs are written to 
`example_case/output_intermediate/` and `example_case/output_solweig/`.

The notebook takes you through the steps to setup a simulation.

## Contents

| Folder / file | |
|---|---|
| `solweig_transmissivity_example.ipynb` | step by step example of how to run a solweig simulation |
| `solweig_transmissivity_example.ipynb` | step by step example of how to run a solweig simulation |
| `example_case/input_spatial/` | DSM, DEM, CDSM, TDSM and tree cover raster |
| `example_case/input_meteo/` | meteorological forcing file |
| `example_case/input_settings/` | SOLWEIG config and parameters JSON (with `treecover_lut`) |