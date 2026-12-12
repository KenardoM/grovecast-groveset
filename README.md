# Green Walls, Grey Skies: code for GROVESET-1 and GROVECAST

Code for two papers by Kenardo Matherson (independent researcher, Kingston, Jamaica):

- **Green Walls, Grey Skies: Deep-Learning Mangrove Maps from Satellite Imagery and Wind-Based Forecasts of Cyclone Damage and Recovery, Tested on Hurricane Melissa** (in preparation)
- **GROVESET-1: A Spatially Blocked Sentinel-2 Benchmark for Mangrove Segmentation with a Held-Out Caribbean Test Region** (data paper, in preparation)

The work has two parts.

1. **Mapping mangroves (Phase 1).** We build GROVESET-1, a benchmark of 20,308 Sentinel-2 patches with Global Mangrove Watch labels and spatially blocked splits, with Jamaica held out. We then train and compare six segmentation models on it.
2. **Storm impacts (Phase 3).** For 89 tropical cyclones from 2019 to 2025, we measure mangrove damage and recovery against matched unhit control cells, model it from the local wind field, and test the model on Hurricane Melissa (Jamaica, 28 October 2025). The predictions for Melissa were frozen before her outcome was examined.

**GROVECAST 1.0** is a tool built from both parts. Pick an area and a storm, and it maps the mangroves and gives the expected damage and recovery, with ranges.

Everything runs on the free tiers of **Google Colab** and **Google Earth Engine**.

## Data

| What | Where |
|---|---|
| GROVESET-1 dataset (GeoTIFFs, metadata, splits, loader) | https://doi.org/10.5281/zenodo.25134069 (CC BY 4.0) |
| Global Mangrove Watch v4.0.19 (labels) | https://doi.org/10.5281/zenodo.12756047 |
| Sentinel-2, Sentinel-1, SRTM, JRC Global Surface Water, CHIRPS, canopy height and biomass | Google Earth Engine catalogue |
| Storm tracks: IBTrACS | NOAA NCEI (downloaded by Notebook 5) |

No data are stored in this repository.

## Notebooks

The numbers follow the order in which the work was done. Each notebook starts with a short description of what it needs, what it does and what it writes.

### `phase1_mapping/`: mapping mangroves

| Notebook | What it does | Runtime |
|---|---|---|
| `01_build_groveset1` | Samples patches across ten mangrove regions, pulls cloud-masked Sentinel-2 composites (annual and monthly 2020) with GMW labels from Earth Engine, and assigns blocked splits with Jamaica held out | CPU + Earth Engine |
| `02_train_and_compare_models` | Trains gradient boosting, U-Net, MA-Net and SegFormer-B2; input study; random- vs blocked-split comparison | T4 GPU |
| `03_evaluate_prithvi` | Fine-tunes the Prithvi-EO-2.0 foundation model on the same splits | T4 GPU |
| `11_package_groveset1` | Converts the training shards into the public GeoTIFF release, checks every file and writes the metadata, checksums and zips | CPU |
| `12_label_check_groveset1` | Interactive check of 200 patches against very-high-resolution imagery, with accuracy estimates | CPU |

### `phase3_storms/`: storm impacts

| Notebook | What it does | Runtime |
|---|---|---|
| `05_storm_exposure_and_counts` | Local wind at every mangrove cell for every cyclone since 2019 (IBTrACS wind radii, Holland profile) | CPU |
| `05b_storm_count_diagnostics` | How storm counts depend on the contamination rule and storm size | CPU |
| `06_storm_impact_dataset` | Selects hit cells and matched controls and extracts event-aligned Sentinel-2 and Sentinel-1 time series | CPU + Earth Engine |
| `06b_covariates` | Elevation, water, canopy height, biomass, rainfall and a surge proxy for every cell | CPU + Earth Engine |
| `06c_canopy_loss_training` | Direct canopy loss (severe-loss pixel share) for the training storms | CPU + Earth Engine |
| `06m_melissa_holdout_extraction` | The same measurements for Hurricane Melissa, kept apart from training | CPU + Earth Engine |
| `07_damage_model` | Damage table, the model ladder (M0 to M4) scored on unseen storms, dose-response and recovery | CPU |
| `07c_edge_vs_interior_test` | Do cells at the coastal edge lose more than interior cells at the same wind? | CPU |
| `07e_weak_storms` | Tests the weak-storm hypotheses written in advance (see `docs/`) | CPU |
| `08_melissa_hindcast` | Freezes predictions for Melissa, then compares them with what happened | CPU |
| `08b_storm_offsets` | Why some storms do more damage than their winds predict (exploratory, after the hindcast) | CPU |
| `08c_regional_offsets` | Whether storm offsets are partly regional (exploratory) | CPU |
| `09_paper_figures` | Main paper figures from the saved tables | CPU (+ Earth Engine for one figure) |
| `09b_map_figures` | Map figures (mapping results, design, Melissa's wind field and damage) | CPU or GPU + Earth Engine |
| `09c_figure1_and_new_figures` | Figure 1 and the storm-offset and basin figures | CPU |

### `grovecast/`

| Notebook | What it does |
|---|---|
| `GROVECAST_1.0` | The forecasting tool: maps mangroves in an area with the Phase 1 model and forecasts damage and recovery for a chosen storm |

### `docs/`

`weak_storm_hypotheses.md` is the record of the weak-storm hypotheses, written before the data were extracted, with the results added afterwards.

## How to run

1. Open a notebook in Google Colab (**File → Upload notebook**, or open it from GitHub).
2. Earth Engine notebooks need a Google Cloud project registered for Earth Engine (free for non-commercial use). Replace `your-earth-engine-project` in the settings cell with your project ID.
3. The notebooks read and write to a Google Drive folder, `MyDrive/mangrove/`, which they create on first use. Later notebooks read what earlier ones wrote, so run them in order.
4. Earth Engine's free tier has a monthly quota. Notebooks that use much of it print an estimate first and can be run in batches that resume where they stopped.

The full pipeline takes days of Colab and Earth Engine time. To use the dataset only, download GROVESET-1 from Zenodo and use the loader `groveset1.py` included there.

## Licence

The code is released under the MIT licence (see `LICENSE`). GROVESET-1 is released separately under CC BY 4.0.

## Citation

Please cite the papers, the GROVESET-1 dataset (https://doi.org/10.5281/zenodo.25134069) and this code (DOI to be added after the first release; see `CITATION.cff`).

## Contact

Kenardo Matherson, kenardomatherson1@gmail.com
