# mccusker_seasonal_2026

[![DOI](https://zenodo.org/badge/github/1436317883.svg)](https://doi.org/10.5281/zenodo.24850768)
[![Test Python Package](https://github.com/ClimateImpactLab/mccusker_seasonal_2026/actions/workflows/python-test.yaml/badge.svg)](https://github.com/ClimateImpactLab/mccusker_seasonal_2026/actions/workflows/python-test.yaml)


Replication code for **"Seasonal early warning of heat-related mortality: the 2026-2027 Super El Niño"**
_Kelly E. McCusker, Emily J. Zuetell, Steven B. Malevich, Tamma Carleton, Robert E. Kopp and Michael Greenstone_ (Submitted)




## Running

Fork/clone this repository.

You will need to have [uv](https://docs.astral.sh/uv/) installed and configured on your system to replicate this environment for analysis and development.

The core projection code resides in `scripts/`. Run each set in numbered order from the root of this repository. For example `uv run scripts/05-project_effects.py`.

Especially difficult and resource-intense scripts, such as downloading and parsing input data, may require significantly more effort to run. We've added comments within the scripts to note these challenges.

Post-processing and figure generation code is in `analysis/` and `paper_plotting/`. We recommend running these notebooks with a local jupyterlab instance run through `uv`. For example `uv run --with jupyter jupyter lab`.

Projections generally follow these steps: 
- data download
- data parsing (cleaning/regridding/harmonization)
- bias adjustment
- mortality projections

There are two mortality projection components:
- **Forecast** (forward-looking mortality projections, Oct 2026 - Mar 2027)
- **"Running totals"** (RT) with recent reanalysis (backward-looking mortality projections, Jun 2026 - Sep 2026)


### Configuration

Key configurations are set through environment variables or a `.env` file (see `example.env`).

The current configurations are:
 
| Environment Variable | Description |
| --- | --- |
| `POREALLAS_TAS_FORECAST_URI` | URI to the parsed and bias-adjusted ECMWF S51 ensemble air temperature Zarr Store. |
| `POREALLAS_TAS_FORECAST_RT_URI` | URI to the parsed and bias-adjusted 2026 ERA5 Zarr Store used for the running total. |
| `POREALLAS_ERA5_URI` | URI to the Zarr Store of parsed and bias-adjusted daily ERA5 dataset used for historical climate and impacts analysis. |
| `POREALLAS_GAMMA_URI` | URI to the Zarr Store of "gamma" parameters used to calculate a mortality response function. |
| `POREALLAS_REGIONS_URI` | URI to the Zarr Store of region and grid weights or "segment weights" for regionalizing grids to polygons. |
| `POREALLAS_SOCIOECONOMICS_URI` | URI to Zarr Store of each region's GDP per capita (gdppc) and population. |
| `POREALLAS_EFFECTS_URI` | URI to write Zarr store of projected mortality effects (1A). Will not write output if unset. |
| `POREALLAS_EFFECTS_RT_URI` | URI to write Zarr store of projected mortality effects for the ERA5 running total. |
| `POREALLAS_REGIONS_POLYGONS_URI` | URI to geoparquet file with polygons for each region. Used for mapping. |
| `POREALLAS_PARSED_GMFD_URI` | URI to the Zarr Store of parsed GMFD air temperature data. |
| `POREALLAS_PARSED_ERA5_URI` | URI to the Zarr Store of parsed daily ERA5 air temperature data. |
| `POREALLAS_PARSED_FORECAST_URI` | URI to the Zarr Store of parsed ECMWF S51 ensemble air temperature. |
| `POREALLAS_PARSED_FORECAST_RT_URI` | URI to the Zarr Store of parsed 2026 ERA5 used for the running total. |
| `DATA_DIR` | Directory where the post-processing notebooks write and read intermediate data for figures. |
 
These are used to define the input/output paths when running the steps in `scripts/` for downloads, parsing/cleaning, bias adjustment, and projecting. They are also used for later analysis and post-processing in `analysis/` and `paper_plotting/`.
 
Each of these variables can point to data in cloud storage (`gs://this-is-an-example-gcs-bucket/with-data.zarr`) or local storage (`.data/raw/example.zarr`).

Note: data for `POREALLAS_REGIONS_URI` comes from [cil_regionalization](https://github.com/ClimateImpactLab/cil_regionalization/tree/v0.6.0/examples/s51) and for `POREALLAS_SOCIOECONOMICS_URI` comes from [socioeconomics](https://github.com/ClimateImpactLab/socioeconomics/releases/tag/v1.0.0) GitHub repos.

### Data access

If you do not already have access to parsed input data you will need to download and clean input data, running the scripts in `./scripts/` in ordered sequence. This creates and populates input data in the `./data/` directory. Note this requires downloading and processing a significant amount of data. Some steps will require access to a daskhub cluster. This will be noted in script comments and documentation.

Data downloads and processing for the paper were run in the second week of October 2026.

Data downloads from Copernicus CDS (https://cds.climate.copernicus.eu/) require an ECMWF account. You will need to configure `cdsapi` with you account credentials (see https://github.com/ecmwf/cdsapi).

> **Note:** Because downloading and parsing all of the data is time and resource intensive, we have prepared and saved all of the parsed datasets and will add links here in a future release.

### A note on units
The mortality projections output a mortality rate "effect" in units of deaths per 100k people, which is not a useful object until it is made relative to the baseline. "Effect" is the mortality rate change _relative to being exposed to the optimal temperature in each location every day_, which is an abstract concept. The mortality rate "impact" is produced in post-processing as `forecast - baseline`, which is the mortality rate change in the forecast _relative to the baseline mortality rate_, i.e., due to the forecast temperature anomalies.


## Support

This is open-source software made available under the terms of the Apache License 2.0.

This repository is available online at https://github.com/ClimateImpactLab/mccusker_seasonal_2026.

Please file issues in the project's [issue tracker](https://github.com/ClimateImpactLab/mccusker_seasonal_2026/issues).
