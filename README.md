# poreallas

[![Test Python Package](https://github.com/ClimateImpactLab/poreallas/actions/workflows/python-test.yaml/badge.svg)](https://github.com/ClimateImpactLab/poreallas/actions/workflows/python-test.yaml)
[![codecov](https://codecov.io/gh/ClimateImpactLab/poreallas/graph/badge.svg?token=3VL5VTWGNV)](https://codecov.io/gh/ClimateImpactLab/poreallas)

Mortality rate projection using seasonal forecast ensembles. Loosely based on Carleton et al 2022 (https://doi.org/10.3386/w27599).

> [!WARNING]
> This is an incomplete toy prototype. This is not suitable for a production environment.

## Running

Fork/clone this repository.

You will need to have [uv](https://docs.astral.sh/uv/) installed and configured on your system to replicate this environment for analysis and development.

### Configuration

Key configurations are set through environment variables or a `.env` file (see `example.env`).

The current configurations are:
 
| Environment Variable | Description |
| --- | --- |
| `POREALLAS_TAS_FORECAST_URI` | URI to the parsed and bias-adjusted ECMWF S51 ensemble air temperature Zarr Store (1A). |
| `POREALLAS_TAS_FORECAST_RT_URI` | URI to the parsed and bias-adjusted 2026 ERA5 Zarr Store used for the running total (1B). |
| `POREALLAS_ERA5_URI` | URI to the Zarr Store of parsed and bias-adjusted daily ERA5 dataset used for historical climate and impacts analysis. |
| `POREALLAS_GAMMA_URI` | URI to the Zarr Store of "gamma" parameters used when calculating to calculate a mortality response function. |
| `POREALLAS_REGIONS_URI` | URI to the Zarr Store of region and grid weights or "segment weights". |
| `POREALLAS_SOCIOECONOMICS_URI` | URI to file with each region's GDP per capita (gdppc). |
| `POREALLAS_EFFECTS_URI` | URI to write Zarr store of projected mortality effects (1A). Will not write output if unset. |
| `POREALLAS_EFFECTS_RT_URI` | URI to write Zarr store of projected mortality effects for the ERA5 running total (1B). |
| `POREALLAS_REGIONS_POLYGONS_URI` | URI to geoparquet file with polygons for each region. Used for mapping. |
| `POREALLAS_PARSED_GMFD_URI` | URI to the Zarr Store of parsed GMFD air temperature data. |
| `POREALLAS_PARSED_ERA5_URI` | URI to the Zarr Store of parsed daily ERA5 air temperature data. |
| `POREALLAS_PARSED_FORECAST_URI` | URI to the Zarr Store of parsed ECMWF S51 ensemble air temperature. |
| `POREALLAS_PARSED_FORECAST_RT_URI` | URI to the Zarr Store of parsed 2026 ERA5 used for the running total (1B). |
| `DATA_DIR` | Directory where the Step 2 notebooks write the figure data, and where the Step 3 notebooks read it from. |
 
These are used to define the input/output paths when the prototype in `scripts/` for downloads, parsing/cleaning, bias adjustment, and projecting.
 
Each of these variables can point to data in cloud storage (`gs://this-is-an-example-gcs-bucket/with-data.zarr`) or local storage (`.data/raw/example.zarr`).

## Workflow

### Data and parsing

If you do not already have access to parsed input data you will need to download and clean input data, running the scripts in `./scripts/` in ordered sequence. This creates and populates input data in the `./data/` directory. Note this requires downloading and processing a significant amount of data. Some steps will require access to a daskhub cluster. This will be noted in script comments and documentation.

Data downloads and processing for the paper were run in the second week of October 2026.

Data downloads from Copernicus CDS (https://cds.climate.copernicus.eu/) require an ECMWF account. You will need to configure `cdsapi` with you account credentials (see https://github.com/ecmwf/cdsapi).

### Step 1 — Data Preparation + Projection
 
The mortality rate projection uses **two workflows, run in order** to compute monthly mortality rates for the 6-month SEAS5 forecast and a running total since June 2026 from ERA5 reanalysis. All scripts to download, parse, bias-adjust, and project are in `scripts/`.
 
| Workflow | Purpose |
|----------|---------|
| **1A. 6-Month Forecast** | Project monthly mortality rate for the next 6 months. Process the ERA5 baseline (1996-2025) and the GMFD bias-correction reference. |
| **1B. Running Totals** | Accumulate monthly mortality rate from June 2026 up to the September 2026 using ERA5 reanalysis. |
 
> **Note:** Run 1A before 1B. The running total depends on outputs from the main forecast workflow ([e.g., the processed GMFD reference and ERA5 baseline]).
 
Each workflow follows the same four sub-steps:
 
| Prefix | Sub-step | Description |
|--------|----------|-------------|
| `00` | **Download** | Retrieve raw source data from Copernicus CDS |
| `01` | **Parse** | Read raw files, standardize grid, units, and variable names |
| `02` | **Bias-adjust** | Correct bias against the GMFD reference using QDM |
| `05` | **Project** | Generate projected effects from the bias-adjusted data |
  
---
 
#### 1A. 6-Month Forecast
 
Produce a 6-month forecast of monthly mortality rate starting from the October 2026.
 
| Sub-step | File | Description |
|----------|------|-------------|
| Download | `scripts/00-download_forecast.py` | Download the current seasonal forecast from [source] |
| Download | `scripts/00-download_s51_hcm.py` | Download SEAS5 hindcast data for the current month (October) with 6-month lead time from CDS |
| Parse | `scripts/01-parse_era5.py` | Parse ERA5 baseline data |
| Parse | `scripts/01-parse_forecast.py` | Parse forecast data |
| Parse | `scripts/01-parse_gmfd.py` | Parse GMFD bias-correction reference data |
| Bias-adjust | `scripts/02-bias_adjust_era5.py` | Bias-adjust the ERA5 baseline against GMFD using QDM with 100 quantiles|
| Bias-adjust | `scripts/02-bias_adjust_forecast.py` | Bias-adjust the forecast against GMFD using QDM with 100 quantiles |
| Project | `scripts/05-project_effects.py` | Project effects over the 6-month forecast window |
 
**Run:**
 
```bash
# Download
python scripts/00-download_forecast.py
python scripts/00-download_s51_hcm.py
 
# Parse
python scripts/01-parse_era5.py
python scripts/01-parse_forecast.py
python scripts/01-parse_gmfd.py
 
# Bias-adjust
python scripts/02-bias_adjust_era5.py
python scripts/02-bias_adjust_forecast.py
 
# Project
python scripts/05-project_effects.py
```

---
 
#### 1B. Running Totals (to September 2026)
 
Compute cumulative monthly mortality rates from June 2026 through September 2026.
 
| Sub-step | File | Description |
|----------|------|-------------|
| Download | `scripts/00_download_era5_running.py` | Download recent ERA5 data from Copernicus CDS |
| Parse | `scripts/01_parse_era5_running_total.py` | Parse and standardize 2026 ERA5 through September 2026 with ERA5 baseline from 1A  |
| Bias-adjust | `scripts/02_bias_adjust_era5_running.py` | Bias-adjust ERA5 against GMFD |
| Project | `scripts/05_project_effects_era5_running.py` | Project effects and compute running totals up to the current month |
 
**Run:**
 
```bash
python scripts/00_download_era5_running.py
python scripts/01_parse_era5_running_total.py
python scripts/02_bias_adjust_era5_running.py
python scripts/05_project_effects_era5_running.py
```

---
 
### Step 2 — Data Preparation
 
Turn the projection outputs from Step 1 (6-month forecast and running totals) into analysis-ready data for plotting.
 
 
| Order | File | Description |
|-------|------|-------------|
| d01 | `paper_plotting/d01_prep_data_p01.ipynb` | Prepare data for Figure 1 (`p01_method_results.ipynb`) |
| d02 | `paper_plotting/d02_prep_data_p02.ipynb` | Prepare data for Figure 2 (`p02_top_impact.ipynb`) |
 

**Notes:**
- The two notebooks, d01 and d02, can run in any order.
- Outputs are .zarr files that are read by helper functions in the plotting notebooks.
---
 
### Step 3 — Figure Generation
 
**Purpose:** Make the paper figures from the data prepared in Step 2.
 
| Figure | Notebook | Description |
|--------|----------|-------------|
| Figure 1 | `paper_plotting/p01_method_results.ipynb` | Methods and results overview |
| Figure 2 | `paper_plotting/p02_top_impact.ipynb` | Top 10 impacts by country |
 
#### Figure 1 inputs
 
`p01_method_results.ipynb` reads these Zarr stores from `DATA_DIR`. Each filename starts with a version tag, `v<YYMMDD>`, the date the file was made (e.g., `v261103` = 2026-11-03). Update the paths at the top of the notebook to the versions you produced in Step 2.
 
| Variable | File | Contents | Origin |
|----------|------|----------|---------|
| `FIG1loc1_PATH` | `v<YYMMDD>_fig1b_California_3.zarr` | Response curve and tas histograms for example location 1 (Los Angeles, California) | d01 |
| `FIG1loc2_PATH` | `v<YYMMDD>_fig1b_Nigeria_3.zarr` | Response curve and tas histograms for example location 2 (Lagos, Nigeria) | d01 |
| `FIG1B_PATH` | `v<YYMMDD>_fig1a.zarr` | Temperature (tas) anomaly map | d01 |
| `FIG1C_PATH` | `v<YYMMDD>_fig1c_march.zarr` | Slope of the dose-response curve at the march baseline temperature, map | d01 |
| `FIG2A_PATH` | `v<YYMMDD>_fig2a.zarr` | Hot-only mortality rate, map | d02 |
| `FIG2D_PATH` | `v<YYMMDD>_fig2d.zarr` | Mortality by income quartile | d02 |
 
#### Figure 2 inputs
 
`p02_top_impact.ipynb` reads only the main data files below, set through the environment variables in [Configuration](#configuration).
 
| Environment Variable | Contents | Origin |
|----------------------|----------|--------|
| `POREALLAS_EFFECTS_URI` | Projected mortality effects, 6-month forecast | 1A (`scripts/05-project_effects.py`) |
| `POREALLAS_EFFECTS_RT_URI` | Projected mortality effects, running total | 1B (`scripts/05_project_effects_era5_running.py`) |
| `POREALLAS_REGIONS_POLYGONS_URI` | Region polygons for mapping | External input |
| `POREALLAS_SOCIOECONOMICS_URI` | GDP per capita by region | External input |


## Support

This is open-source software made available under the terms of the Apache License 2.0.

This repository is available online at https://github.com/ClimateImpactLab/poreallas.

Please file issues in the project's [issue tracker](https://github.com/ClimateImpactLab/poreallas/issues).
