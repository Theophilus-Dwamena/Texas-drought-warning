# Machine-learning complexity for county drought early warning

This repository holds the code behind the paper of the same title. It takes the study from the download of the raw data to the tables and data figures of the paper and its Supporting Information.

The study forecasts two drought events for each of the 254 counties of Texas, week by week. **Onset** is a county without drought reaching category D1 or worse on the U.S. Drought Monitor (USDM). **Intensification** is a county already in drought (D1 to D3) moving up at least one category. Each event is forecast 2, 4 and 8 weeks ahead, which gives six forecasting problems. Logistic regression, random forests and boosted trees are compared with each other, with ensembles of them and with two simple baselines (seasonal climatology and a drought-state transition model). The years 2001–2015 are used for training, 2016–2019 for validation and 2020–2025 as test years. The test years were not used to choose any model, setting or alert threshold.

## Data

All inputs are public and are downloaded by step 01.

| Source | Content | Period |
|---|---|---|
| [U.S. Drought Monitor](https://droughtmonitor.unl.edu) county statistics ([data service](https://usdmdataservices.unl.edu/api)) | weekly share of each Texas county in D0 to D4 (cumulative) | 2001–2025 |
| [gridMET](https://www.climatologylab.org/gridmet.html) ([files](https://www.northwestknowledge.net/metdata/data)) | daily precipitation, maximum temperature, vapour pressure deficit and reference evapotranspiration on a 4 km grid | 1979–2025 |
| [Census TIGER/Line 2023](https://www2.census.gov/geo/tiger/TIGER2023/COUNTY/) | county boundaries | 2023 |
| [NOAA NCEI climate divisions](https://www.ncei.noaa.gov/pub/data/cirs/climdiv/) | county-to-climate-division table | current |

## Repository layout

```
config/            settings read by the steps (study area, periods, event rules, predictors, model search, ensembles, test-year analyses)
steps/             the twelve step scripts, numbered in the order of the analysis
src/acquire/       downloads (step 01)
src/county_weeks/  county-week table, area weights and weather windows (step 02)
src/predictors/    the 83 predictors (step 03)
src/events/        drought state, events and episodes (step 04)
src/describe/      descriptive tables and the drought history (step 05)
src/modelling/     folds, baselines, learners, tuning, ensembles, calibration, alerts, bootstrap, test-year evaluation (steps 06 to 10)
src/tables/        tables of the paper and of the Supporting Information (step 11)
src/figures/       data figures (step 12)
requirements.txt   Python packages
```

The steps write to `data/` (raw downloads, intermediate tables, processed tables, fitted models and forecasts) and to `results/` (one folder per step). Neither folder is part of the repository.

## Steps

Each step reads the outputs of the earlier steps and the files in `config/`.

| Step | Script | What it does | Main outputs |
|---|---|---|---|
| 01 | `01_download_data.py` | Downloads the USDM county statistics for Texas, the daily gridMET grids, the county boundaries and the climate-division table. It also records, for each gridMET file, the last day that is final rather than provisional. | `data/raw/` |
| 02 | `02_build_county_weeks.py` | Builds one row per county and Tuesday map date (2001–2025) with the USDM coverages, the drought state at the 25%, 50% and 75% coverage rules, county averages of the daily weather (area-weighted in an equal-area projection), weather windows ending on the map date and two days earlier, the training, validation and test split with 8-week gaps, and flags for windows holding provisional weather days. | `data/processed/county_week_full*.parquet` |
| 03 | `03_build_predictors.py` | Builds the 83 predictors in six groups (USDM state, precipitation, temperature, evaporative demand, water balance and context), with anomalies and percentiles against a 1981–2000 county climatology. It also writes the three predictor sets (USDM history only, weather only, all predictors) and the group of each predictor. | `data/processed/features_v1_lag0.parquet`, `features_v1_lag2.parquet`, `feature_sets_v1.json`, `feature_groups.csv` |
| 04 | `04_build_events.py` | Gives each county-week its drought state and builds the onset and intensification events at 2, 4 and 8 weeks under the 50% coverage rule and the 25% and 75% rules, and the county drought episodes. | `data/processed/labels_v1*.parquet`, `episodes_v1.parquet` |
| 05 | `05_describe_data.py` | Counts the predictors by group, the county-weeks, events and episodes of each period for Texas and South Texas, and the weekly share of counties in each drought state with the weeks of widespread drought. | `results/05_description/` |
| 06 | `06_build_folds.py` | Builds three rolling-origin development folds over 2001–2019, with cut points in calm stretches and an 8-week gap between training and scoring weeks. | `data/processed/folds_v1.json`, `results/06_folds/` |
| 07 | `07_tune_models.py` | Repeats the search on outcomes shifted in time to measure what tuning finds by chance. Tunes logistic regression, random forests and boosted trees by out-of-fold average precision (AP), tests class-weighted variants, selects one model per problem with a tie rule based on the seed-to-seed spread, and compares it with the baselines by block bootstrap. Also fits comparators on the USDM history only and on the weather only. | `results/07_tuning/`, `data/predictions/oof_*.parquet` |
| 08 | `08_ensembles_calibration.py` | Fits combiners and calibrators on earlier folds and scores them on later ones. Chooses the calibration of each model (raw, sigmoid or isotonic), builds 16 ensembles and designates one per problem, fits the final models on 2001–2015 (and on 2001–2019 for a sensitivity analysis) and sets the alert thresholds for 2, 5, 10 and 20 alerts per 100 county-weeks. | `results/08_ensembles/`, `data/models/` |
| 09 | `09_evaluate_test_years.py` | Forecasts every county-week of 2020–2025 with the models, combiners, calibrators and thresholds of step 08 unchanged. Scores every forecast, tests the selected model against the baselines (H1) and the designated ensemble against the selected model (H2), evaluates the warnings and the reliability of the forecasts, and runs the sensitivity analyses. Intervals come from a block bootstrap over statewide drought clusters. | `results/09_test_years/`, `data/predictions/test_predictions_*.parquet` |
| 10 | `10_further_analyses.py` | Compares the three horizons (H3), refits the models with each climate division left out of training, scores the comparators and all 16 ensembles, refits with other seeds, runs the data variants (25% and 75% coverage, weather two days late, no evaporative-demand predictors), scores parts of the data (summer, widespread drought, South Texas, starting state, each division and county) and computes permutation importance, SHAP values and logistic coefficients by predictor group. | `results/10_further_analyses/` |
| 11 | `11_make_tables.py` | Gathers the result files of steps 09 and 10 and writes every table of the paper and of the Supporting Information. | `results/11_tables/` |
| 12 | `12_make_figures.py` | Draws the data figures of the paper and of the Supporting Information as PDF and PNG files. | `results/12_figures/` |

## Where each table and figure comes from

Tables 1 to 5, S1 to S3, S8 and S9 are written as CSV files. Tables S4 to S7 and S10 to S17 are written as LaTeX tables.

| Paper item | Content | Computed in | Written by step 11 or 12 as |
|---|---|---|---|
| Table 1 | predictors by group | step 05 | `main/table1_predictors.csv` |
| Table 2 | county-weeks, events and episodes by period | step 05 | `main/table2_data_points_and_events.csv` |
| Table 3 | scores of every forecast at 4 weeks | step 09 | `main/table3_scores_4_weeks.csv` |
| Table 4 | warnings from the fixed thresholds of the selected model | steps 08 and 09 | `main/table4_warnings_fixed_thresholds.csv` |
| Table 5 | gain in AP over the transition baseline, in parts and variants of the data | steps 09 and 10 | `main/table5_gain_over_transition.csv` |
| Table S1 | settings searched | `config/tuning.toml` | `supplementary/S01_settings_searched.csv` |
| Table S2 | selected model per problem | step 07 | `supplementary/S02_selected_models.csv` |
| Table S3 | gain over the transition baseline against the gain from tuning alone | step 07 | `supplementary/S03_gain_against_chance.csv` |
| Tables S4, S5 | scores at every horizon, onset and intensification | step 09 | `supplementary/S04_scores_onset.tex`, `S05_scores_intensification.tex` |
| Tables S6, S7 | H1 and H2 at every horizon | step 09 | `supplementary/S06_h1.tex`, `S07_h2.tex` |
| Table S8 | calibration choice | step 08 | `supplementary/S08_calibration_choice.csv` |
| Table S9 | designation of the ensembles and their weights | step 08 | `supplementary/S09_designation_and_weights.csv` |
| Table S10 | the 16 ensembles in the test years | step 10 | `supplementary/S10_ensembles.tex` |
| Table S11 | warnings at every budget | step 09 | `supplementary/S11_warnings.tex` |
| Table S12 | permutation importance | step 10 | `supplementary/S12_importance.tex` |
| Table S13 | models on USDM history only and on weather only | step 10 | `supplementary/S13_ablation.tex` |
| Table S14 | warnings of these comparators | step 10 | `supplementary/S14_comparator_warnings.tex` |
| Table S15 | spatial transfer | step 10 | `supplementary/S15_transfer.tex` |
| Table S16 | parts of the data | step 10 | `supplementary/S16_subsets.tex` |
| Table S17 | sensitivity analyses | step 09 | `supplementary/S17_sensitivity.tex` |
| Figure 1 | study area | steps 01 and 05 | `figure1_study_area` |
| Figure 4 | drought in Texas, 2001–2025 | step 05 | `figure4_drought_history` |
| Figure 5 | reliability | steps 09 and 10 | `figure5_reliability` |
| Figure 6 | warnings | step 09 | `figure6_warnings` |
| Figure 7 | what information the models use | steps 09 and 10 | `figure7_information` |
| Figure 8 | longer horizons and unseen divisions | step 10 | `figure8_horizons_transfer` |
| Figure S1 | gain over the transition baseline by county | step 10 | `figureS1_county_skill` |

Figures 2 (time layout of the study) and 3 (workflow) are schematic drawings and are not produced by this code.

## Configuration

| File | Content |
|---|---|
| `project.toml` | study area, period, coverage rules, horizons, splits, download sources and the contact address sent with download requests |
| `county_weeks.toml` | county-week table, weather variables and windows |
| `predictors.toml` | predictor definitions and climatology |
| `description.toml` | regions, episode and drought-history rules of step 05 |
| `evaluation.toml` | input files, event rules, folds, bootstrap and alert budgets |
| `tuning.toml` | problems, search spaces and budgets, seeds, tie rule, search on shifted outcomes |
| `ensembles.toml` | members, combiners, calibration and designation rules, alert thresholds |
| `test_years.toml` | test-year analyses, sensitivity analyses, transfer, variants, subsets and interpretation |

## Software

The code is written in Python (3.11 or later) and uses the packages in `requirements.txt` (numpy, pandas, pyarrow, scipy, scikit-learn, LightGBM, Optuna, xarray, netCDF4, geopandas, requests and matplotlib).
