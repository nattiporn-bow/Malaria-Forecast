# Province-level malaria forecasting in Thailand using climate-informed GeoAI and time-series models

[![DOI](https://zenodo.org/badge/github/1389335756.svg)](https://doi.org/10.5281/zenodo.25458627)

This repository contains a province-level version of the analysis pipeline of the master's thesis *Development of an Intelligent Spatial Model for Malaria Forecasting in Thailand Using Machine Learning and Deep Learning Techniques* (Kasetsart University) and the related manuscript *District-level malaria forecasting in Thailand using climate-informed GeoAI and time-series models*.

The pipeline links national malaria surveillance data with ERA5-Land climate data for 2016–2025 for each of Thailand's 77 provinces. It fills missing climate values by spatial K-nearest-neighbour (KNN) imputation, groups provinces by K-means clustering of their malaria cases in the transmission-area types of the national programme, and caps outliers using bounds estimated from 2016–2024. It then fits seven forecasting models for each province, selects the best one by expanding-window validation, forecasts monthly malaria cases for 2026 and labels each province as high risk (a 2026 forecast of at least one case that exceeds the province's 2021–2025 median annual count) or low risk.

The manuscript runs the same pipeline at district level (811 districts) on restricted case-level records. This repository uses aggregated province-level data, included here, so that the whole pipeline can be run without access to the restricted records.

## Repository contents

| Path | Description |
|---|---|
| `RunModel27.9-province-demo.ipynb` | Province-level demo notebook, without outputs. Run this one. |
| `malaria_province_monthly_2559_2568.csv` | Demo input: monthly malaria counts by province, 2016–2025 |
| `malaria_province_year_area_type_2559_2568.csv` | Demo input: yearly malaria counts by province and transmission-area type, 2016–2025 |
| `ERA5Land_Thailand_2016_2025.csv` | Demo input: monthly ERA5-Land climate by district, 2016–2025 |
| `LICENSE` | MIT License |
| `.zenodo.json` | Metadata for the Zenodo archive of each GitHub release |

The notebook is self-contained: it needs no other code file.

## Data

### Included demo data

- **`malaria_province_monthly_2559_2568.csv`**: monthly malaria counts by province from the Malaria Online system of the Division of Vector Borne Diseases, Department of Disease Control (DDC), Ministry of Public Health, Thailand. There is one row per province per month for 2016–2025 (77 provinces × 120 months). The columns are `year_be`, `year_ce`, `month`, `month_th`, `period`, `province_id` (2-digit DOPA province code), `province` (Thai name) and `All_All` (all cases: Thai and foreign patients, all species).
- **`malaria_province_year_area_type_2559_2568.csv`**: yearly malaria counts by province and transmission-area type, aggregated from the case records of the same system by province of residence and year of blood examination. There is one row per province per year for 2016–2025 (77 provinces × 10 years). The columns are `year_be`, `year_ce`, `province_id`, `province` and the number of cases in each area type. The DDC defines the area types at village level:
  - `A1`: villages with malaria cases in the current year
  - `A2`: villages with no cases for less than 3 years
  - `B1`: villages with no cases for 3 years or more, where vectors are still found
  - `B2`: villages with no cases for 3 years or more and no vectors
  - `Unknown`: cases without an area type

  For 2016–2024 the row totals equal the yearly sums of `All_All` in the monthly file. For 2025 they differ in 13 provinces, by 18 cases in total.
- **`ERA5Land_Thailand_2016_2025.csv`**: ERA5-Land monthly aggregates (Muñoz-Sabater et al., 2021), extracted through Google Earth Engine for the second-level units of the FAO Global Administrative Unit Layers 2015 (GAUL; asset `FAO/GAUL/2015/level2`, used under the FAO licence for non-commercial purposes). It has one row per district per month, with `ADM2_CODE`, `district`, `province`, `lat`, `lon`, `rain_mm_sum`, `temp_c_mean` and `RH_mean`. ERA5-Land is distributed under the Copernicus licence, which requires attribution.

The demo notebook averages the district climate values within each province (unweighted mean) and joins them to the malaria counts on `province_id` = `ADM2_CODE` // 100. The point of each province used by the spatial KNN is the mean of its district coordinates.

### Restricted data (manuscript analysis)

The district-level results in the manuscript use case-level surveillance records from the Malaria Online system. These records are not included, because access is restricted by public health data governance rules. Request access from the Department of Disease Control. The maps of the manuscript (Figures 3 and 6) were drawn in QGIS on the COD-AB administrative boundaries of Thailand (<https://data.humdata.org/dataset/cod-ab-tha>, CC BY-IGO); they are not produced by the notebook.

## Requirements

The published results were produced on Ubuntu under WSL 2 with these versions:

| Package | Version |
|---|---|
| Python | 3.13.13 |
| numpy | 2.4.6 |
| pandas | 3.0.3 |
| scikit-learn | 1.8.0 |
| statsmodels | 0.14.6 |
| xgboost | 3.3.0 |
| tensorflow | 2.21.0 |
| keras | 3.14.1 |
| matplotlib | 3.10.9 |
| nbconvert | 7.17.1 |

Install them with:

```bash
pip install numpy pandas scikit-learn statsmodels xgboost tensorflow matplotlib jupyter nbconvert
```

## Running the demo

1. Clone the repository. The three demo input files are already in the repository folder.
2. Set `PARALLEL_WORKERS` in the first code cell:
   - `PARALLEL_WORKERS > 1` runs that many provinces at once in forked worker processes on the CPU. This mode needs Linux or WSL, because it uses `fork`. The example run used 8 workers on an 8-core CPU and took about 25 minutes.
   - `PARALLEL_WORKERS = 1` runs one province at a time in the kernel and uses a GPU when TensorFlow finds one. Use this mode on Windows.
3. Run the whole notebook from the first cell:

```bash
jupyter nbconvert --to notebook --execute RunModel27.9-province-demo.ipynb --output RunModel27.9-province-demo_run.ipynb --ExecutePreprocessor.timeout=-1
```

Results are written to `outputs_model27_9_province_demo/`. For a quick trial, set `MAX_DISTRICTS` in Section A to a small integer; in this notebook it limits the number of provinces that are modelled.

Paths are relative to the folder the notebook runs from. To read data from, and write outputs to, another folder, set the `MALARIA_PROJECT_DIR` environment variable. To use other input files, set `MALARIA_FILE` (monthly counts) or `MALARIA_AREA_FILE` (yearly area-type counts) to their paths.

### Notes on the demo notebook

- The demo runs the pipeline of the district-level analysis in the revised manuscript (RunModel27.9): spatial KNN imputation, K-means on area-type case counts refitted within each validation fold, IQR outlier capping with bounds from 2016–2024, the seven models, model selection and the risk classification. The modelling code is the same. The differences are data loading, integration and descriptive text, and the input of K-means, which reads the area-type counts from the aggregated file instead of counting them from case records.
- To keep the modelling code unchanged, the unit column is still named `ADM2_CODE`, and the word "district" is kept in code, file names and figure titles. In the demo, `ADM2_CODE` holds the 2-digit province code and "district" means province.
- At district level, five island districts have no ERA5-Land values and are filled by spatial KNN. Each of them lies in a province with other districts, so no province-month is missing. In the demo, Section I still selects `k` by validation on the province points, but fills no value, and `knn_spatial_fill_log.csv` has no rows.
- K-means uses the same settings as the manuscript (k = 4; refitted on the training years of each validation fold, and fitted on 2016–2024 for the 2025 test and the 2026 forecast; year y uses the cluster of year y − 1). The clusters are fitted on province-years, so they differ from the district-level clusters.
- This notebook replaces `RunModel27.5-province-demo.ipynb` (December 2026). The changes follow the peer review of the manuscript: outlier bounds from 2016–2024 only, so the 2025 test year does not influence them; K-means refitted within each validation fold; high risk requires a 2026 forecast of at least one case; ties in validation error are broken by model parsimony (ARIMA, SARIMA, SARIMAX, XGBoost, univariate LSTM, multivariate LSTM, GRU); and the AIC search of ARIMA, SARIMA and SARIMAX skips candidates whose forecast diverges.
- The notebook keeps only the code needed to run the pipeline and the outputs that correspond to a table or figure of the manuscript or its supplementary information; each section heading names that table or figure. Sex and age (Table 1) are not produced, because the demo input is aggregated.
- The province-level results show that the tool runs end to end. They are not the district-level results reported in the manuscript.

### Main settings (Sections A and A1)

| Setting | Value | Meaning |
|---|---|---|
| `HIST_START_YEAR`–`HIST_END_YEAR` | 2016–2025 | Study period |
| `TEST_YEAR` | 2025 | External test year, not used for model selection |
| `FORECAST_YEAR` | 2026 | Forecast year |
| `EXPANDING_VALIDATION_YEARS` | 2020–2024 | Validation year of each of the five folds |
| `LOOK_BACK` | 12 | Months of history used by LSTM, GRU and XGBoost |
| `RECENT_MEDIAN_START` | 2021 | Start of the five-year baseline for risk labels |
| `KNN_CANDIDATES` | 1, 3, 5, …, 17 | k values tested for spatial KNN imputation |
| `KNN_MASK_FRACTION`, `KNN_VALIDATION_REPEATS` | 0.10, 3 | Share of units whose climate is hidden in each validation repeat, and the number of repeats |
| `KMEANS_N_CLUSTERS` | 4 | Number of K-means clusters |
| `KMEANS_AREA_TYPES` | A1, A2, B1, B2 | Area types used as K-means features |
| `FAST_MODE` | True | Uses the reduced ARIMA/SARIMA grid and one fixed LSTM specification |
| `MC_DROPOUT_ITER` | 30 | Monte Carlo dropout paths for neural network intervals |

## Outputs

Files in `outputs_model27_9_province_demo/`, with the manuscript item they correspond to (at province level):

| File or folder | Content | Manuscript |
|---|---|---|
| `study_parameters.csv` | Model specifications and run settings | Table S5a |
| `integration_summary.csv` | Records at each processing step | Fig. S1 |
| `characteristics_year_2016_2025.csv`, `characteristics_province_2016_2025.csv` | Cases by year and by province | Table 1 |
| `monthly_cases_capped_target.png` | National monthly cases after outlier capping | Figure 2 |
| `climate_line_combined.png`/`.pdf`, `climate_monthly_summary_for_line_graphs.csv` | Monthly rainfall, temperature and relative humidity | Figure 4 |
| `knn_parameter_validation_summary.csv`, `knn_parameter_validation_detail.csv`, `knn_selected_parameter.csv`, `knn_spatial_fill_log.csv` | Spatial KNN validation by k, the selected k and the filled units (no rows at province level) | Tables S3a, S3b |
| `lag_lookback_settings.csv`, `lag_feature_table.csv`, `climate_lag_correlation.csv`, `xgb_lookback_validation.csv`, `xgb_lookback_validation_detail.csv` | Climate–case correlation at lags 0–6, XGBoost look-back validation, and history and predictors by model | Tables S2a–S2c |
| `kmeans_k_diagnostics.csv`, `kmeans_cluster_profile.csv`, `kmeans_next_year_burden.csv`, `kmeans_cluster_vs_dominant_area.csv`, `kmeans_cluster_by_year.csv` | Choice of k, cluster profiles and clusters by year | Tables S4a–S4c |
| `kmeans_fold_feature_changes.csv` | Unit-years whose fold-specific cluster differs from the 2016–2024 fit | Table S4d |
| `outlier_bounds_by_district_2016_2025.csv` | IQR upper bound of each unit (2016–2024) | Methods |
| `validation_plan.csv`, `complete_validation_results_all_models.csv`, `model_summary_mean_performance.csv` | Folds, fold-level metrics on complete folds and mean validation performance by model | Table 2 |
| `parameter_selection_summary_frequency.csv` | AIC-selected orders of ARIMA, SARIMA and SARIMAX | Table S5b |
| `best_model_by_district.csv` | Selected model and mean validation errors of each unit | Table S5c |
| `test_predictions_2025_best_model.csv`, `loss_error_summary_test_dataset.csv`, `uncertainty_summary_by_best_model.csv` | 2025 test predictions, errors and 95% interval coverage | Table S9 |
| `train_test_predicted_ci_by_model/` | Training, test and predicted series with 95% interval, by selected model | Figure 5 |
| `forecast_2026_by_district_month.csv` | Monthly 2026 forecasts with 95% intervals | Table S6 |
| `risk_districts_2026_vs_recent5yrmedian.csv`, `risk_count_2026.csv` | 2026 risk class of each unit and counts by class | Figure 6, Tables S7, S8 |
| `modeling_dataset_process_aligned_2016_2025.csv`, `excluded_ambiguous_district_codes.csv` | Modelling dataset after preprocessing, and unit codes left out because they have duplicate unit-month rows (none in the demo) | – |
| `district_reports/`, `forecast_2026_reports/`, `progress_model27_9_province_demo.json` | Per-unit checkpoints used to resume an interrupted run | – |

## Reproducibility notes

- Each unit is seeded from its own `ADM2_CODE` with `keras.utils.set_random_seed`. Results therefore do not depend on the number of workers.
- CPU and GPU runs of the neural networks give slightly different numbers. The device is part of the run signature, so checkpoints from the two devices are never mixed.
- Each unit writes its own checkpoint. An interrupted run resumes from the last finished unit. A change to the parameters or to `PIPELINE_CODE_VERSION` invalidates old checkpoints and forces a full recomputation.
- In parallel mode, the notebook kernel must not import TensorFlow before Section Q. The notebook stops with an error if TensorFlow is already loaded, because forked workers would otherwise deadlock.

## License

The code is released under the [MIT License](LICENSE). The licence covers the code only. The malaria counts remain subject to the terms of the Department of Disease Control, and the ERA5-Land data to the Copernicus licence.
