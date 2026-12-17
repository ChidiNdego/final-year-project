# Monthly oil-production forecasting

This repository is an undergraduate group capstone (final-year) project. It forecasts **monthly oil production** from a historical drainage-point table, using a cleaned field-wide series and two Azure Automated ML forecasting runs. Gas and water are recorded in the same table and are passed to the model as input columns. The modelled target is oil.

The numbers in this file come from the committed CSVs and from cell outputs saved in the notebooks. Nothing here was re-trained for this write-up. Where a quantity was calculated from a committed file, that is stated.

The files do not name a university, department, supervisor, or field. `SCL` appears only in the source filenames `For SCL.xlsx` and `For SCL.csv`.

## Problem statement

The modelling target is `MonthlyOil (bbl)` on a single monthly series. Each row of that series is the sum of drainage-point volumes for one month. The practical question the notebooks implement is: given history through December 1986, how close are Automated ML forecasts to the later monthly oil totals?

The raw table also contains `MonthlyGAS (scf)`, `MonthlyWATER (bbl)`, `CONDENSATE (M3)`, and `PROD_DAYS`. Condensate is empty in every source row and is dropped before modelling. Producing days are dropped as well. Gas and water remain as columns on the modelling table.

## What this repository contains

| Path | Role |
| --- | --- |
| `For SCL.xlsx` | Source workbook, one sheet named `Sheet1`. |
| `For SCL.csv` | CSV export of that table (3,582 data rows). This is what the cleaning notebook reads. |
| `data+cleaning.ipynb` | Inspection, filtering, and aggregation. Kernel recorded as Python 3.9.4. |
| `oil_data.csv` | Aggregated monthly series used for modelling (236 rows). |
| `AutoML Oil Prediction.ipynb` | First Azure AutoML forecasting run, with saved training and test output. Kernel recorded as Python 3.6.9 (`Python 3.6 - AzureML`). |
| `AutoML Oil Prediction (v2).ipynb` | Second run: longer timeout, three model families blocked, saved training and test output. Same kernel. |
| `README.md` | This file. |

There is no `requirements.txt`, environment file, Azure workspace config, saved `predictions.csv`, or per-well workbook. The cleaning notebook writes `oil_wells.xlsx` and does not commit it. The remote-inference cells that would download `predictions.csv` are commented out.

## Dataset

### Source table

`For SCL.csv` has 3,582 rows and these columns:

| Column | What the file shows |
| --- | --- |
| `DRAINAGE POINT` | 35 identifiers, shaped like `WELL001L-RES1`. The file does not define the letter or the `RES` suffix. |
| `Date` | Month-end stamps from `1973-11-30` through `1994-03-31`, written as `M/D/YYYY`. |
| `MonthlyOil (bbl)` | Oil volume. 51 cells empty, all on `WELL010T-RES6`. Two cells are the text `-` (`WELL005L-RES2` and `WELL005S-RES4`). |
| `MonthlyGAS (scf)` | Gas volume. 51 cells empty, on the same rows as the empty oil cells. |
| `MonthlyWATER (bbl)` | Water volume. 51 cells empty, on those same rows. |
| `CONDENSATE (M3)` | Empty on all 3,582 rows. |
| `PROD_DAYS` | Integer days from 28 to 31. Populated on every row. |

Twenty-seven rows are stamped `2/29/1991`. 1991 is not a leap year, so that day does not exist. Those rows are spread across 25 drainage points (two points have two such rows). Sixteen of them have oil `0`; the others have positive oil volumes or, in one case, an empty oil cell. No source row has a valid February 1991 date.

May through December 1989 are absent from the source file. January through April 1989 are present (18 rows in each of those four months).

109 drainage-point/date pairs occur twice. 108 of those pairs are identical on oil, gas, water, producing days, and condensate. They are concentrated on `WELL014L-RES2` (51 repeated months) and `WELL014S-RES4` (51), with 7 repeated months on `WELL009L-RES2`. One repeated pair is not identical: `WELL009L-RES2` on `4/30/1990` has oil `177.373` and oil `0`.

### Drainage points

Row counts below are raw CSV rows, so they include repeated months and the `2/29/1991` stamps. The dates are the earliest and latest stamps that parse.

| Drainage point | Rows | Earliest valid date | Latest valid date |
| --- | ---: | --- | --- |
| `WELL001L-RES1` | 236 | 1973-11-30 | 1994-03-31 |
| `WELL001S-RES3` | 186 | 1973-11-30 | 1989-04-30 |
| `WELL002L-RES2` | 8 | 1973-11-30 | 1974-06-30 |
| `WELL002T-RES2` | 63 | 1982-01-31 | 1987-03-31 |
| `WELL003L-RES2` | 149 | 1973-11-30 | 1986-03-31 |
| `WELL003S-RES4` | 208 | 1973-11-30 | 1994-03-31 |
| `WELL003T-RES2` | 87 | 1986-04-30 | 1994-03-31 |
| `WELL004L-RES6` | 167 | 1973-11-30 | 1987-09-30 |
| `WELL004S-RES5` | 116 | 1973-11-30 | 1983-06-30 |
| `WELL005L-RES2` | 189 | 1977-10-31 | 1994-03-31 |
| `WELL005S-RES4` | 189 | 1977-10-31 | 1994-03-31 |
| `WELL006S-RES4` | 73 | 1977-10-31 | 1988-03-31 |
| `WELL006T-RES4` | 53 | 1983-01-31 | 1987-05-31 |
| `WELL007L-RES2` | 97 | 1978-04-30 | 1986-04-30 |
| `WELL007S-RES4` | 99 | 1978-02-28 | 1986-04-30 |
| `WELL008L-RES2` | 185 | 1978-03-31 | 1994-03-31 |
| `WELL008S-RES5` | 185 | 1978-03-31 | 1994-03-31 |
| `WELL009L-RES2` | 108 | 1985-03-31 | 1994-03-31 |
| `WELL009S-RES4` | 94 | 1985-03-31 | 1994-03-31 |
| `WELL010T-RES6` | 87 | 1986-05-31 | 1994-03-31 |
| `WELL011L-RES2` | 88 | 1986-04-30 | 1994-03-31 |
| `WELL011S-RES4` | 88 | 1986-04-30 | 1994-03-31 |
| `WELL012T-RES4` | 74 | 1987-06-30 | 1994-03-31 |
| `WELL013T-RES6` | 58 | 1988-10-31 | 1994-03-31 |
| `WELL014L-RES2` | 110 | 1988-09-30 | 1994-03-31 |
| `WELL014S-RES4` | 110 | 1988-09-30 | 1994-03-31 |
| `WELL015L-RES2` | 59 | 1988-09-30 | 1994-03-31 |
| `WELL015S-RES4` | 59 | 1988-09-30 | 1994-03-31 |
| `WELL016T-RES2` | 51 | 1990-01-31 | 1994-03-31 |
| `WELL017T-RES2` | 51 | 1990-01-31 | 1994-03-31 |
| `WELL018T-RES2` | 51 | 1990-01-31 | 1994-03-31 |
| `WELL019T-RES6` | 51 | 1990-01-31 | 1994-03-31 |
| `WELL020T-RES5` | 51 | 1990-01-31 | 1994-03-31 |
| `WELL021T-RES3` | 51 | 1990-01-31 | 1994-03-31 |
| `WELL022T-RES2` | 51 | 1990-01-31 | 1994-03-31 |

The cleaning notebook lists the 13 points with more than 100 rows: `WELL001L-RES1` (236), `WELL001S-RES3` (186), `WELL003L-RES2` (149), `WELL003S-RES4` (208), `WELL004L-RES6` (167), `WELL004S-RES5` (116), `WELL005L-RES2` (189), `WELL005S-RES4` (189), `WELL008L-RES2` (185), `WELL008S-RES5` (185), `WELL009L-RES2` (108), `WELL014L-RES2` (110), `WELL014S-RES4` (110). That filter is used only to build the uncommitted per-well workbook. The modelling series still sums every drainage point that survives the dash-and-date filters, including the 36 non-empty months of `WELL010T-RES6`.

### Modelling table

`oil_data.csv` is the table both AutoML notebooks load. It has 236 rows, from `1973-11-30` to `1994-03-31`, and four columns:

- an unnamed index written by `DataFrame.to_csv` (0 through 235), which Azure ML reads as `Column1`
- `Date`
- `MonthlyOil (bbl)`
- `MonthlyGAS (scf)`
- `MonthlyWATER (bbl)`

Within that span, nine months are missing: May–December 1989, and February 1991. Two months are zero on oil, gas, and water together: `1993-06-30` and `1993-07-31`.

Ranges stored in the file:

| Series | Minimum | Maximum | Mean (calculated) |
| --- | ---: | ---: | ---: |
| `MonthlyOil (bbl)` | 0 | 182114.36982 (1988-11-30) | 79125.59 |
| `MonthlyGAS (scf)` | 0 | 60978763.6565 (1994-02-28) | 13044767.98 |
| `MonthlyWATER (bbl)` | 0 | 322614.09991000005 (1989-04-30) | 116227.57 |

The water maximum is the literal value in the CSV. Means are the arithmetic means of the 236 stored rows, rounded to two decimal places.

The first five aggregated oil totals, as displayed when the AutoML notebook loaded the file, are 152613.87, 125818.61, 124302.96, 125497.97, and 142682.13 barrels for November 1973 through March 1974.

## Methodology

### Cleaning

`data+cleaning.ipynb` does the following, and the committed `oil_data.csv` matches this procedure row for row:

1. Load `For SCL.csv` (3,582 rows, 35 drainage points).
2. Note that every empty oil value belongs to `WELL010T-RES6` (51 of that point’s 87 rows). The other 34 points have no empty oil cells. `WELL010T-RES6` still has 36 rows with oil values; those rows stay in the aggregate.
3. Count points with more than 100 rows and write each of those points to its own sheet in `oil_wells.xlsx`. That file is not in the repository, and this step does not filter the modelling table.
4. Drop rows whose oil value is the text `-` (2 rows).
5. Parse oil as a float and parse `Date` with format `%m/%d/%Y` and `errors='coerce'`. The 27 impossible `2/29/1991` stamps become missing dates and drop out of the aggregate. February 1991 is therefore absent from `oil_data.csv`.
6. Sum oil, gas, and water by date, skipping empty numeric cells, and drop `PROD_DAYS` and `CONDENSATE (M3)`.
7. Sort by date and write `oil_data.csv`, including the DataFrame index.

3,553 source rows enter the sum (3,582 minus 2 dashes minus 27 unparseable dates). Empty oil, gas, and water cells add nothing. Identical duplicate rows are both summed, so the repeated months on `WELL014L-RES2`, `WELL014S-RES4`, and `WELL009L-RES2` are counted twice. The conflicting April 1990 pair on `WELL009L-RES2` contributes both the recorded volume and zero.

The notebook was executed far enough to show these intermediate results: 3,582 rows, 35 drainage points, 34 points once `WELL010T-RES6` is set aside because it contains empty oil cells, and 236 aggregated dates. It also emits `SettingWithCopyWarning` on the in-place column updates.

### Train and test split

Both forecasting notebooks load

`https://github.com/ChidiNdego/final-year-project/raw/main/oil_data.csv`

and set:

- target column: `MonthlyOil (bbl)`
- time column: `Date`
- forecast horizon: 24

The split is a cut on the timestamp:

- **Train:** `time_before(1987-01-01)`, boundary included. The last training month shown is `1986-12-31`. That is 158 consecutive month-ends, November 1973 through December 1986.
- **Test:** `time_between(1987-02-01, 1994-04-01)`. The saved output has 77 rows, from `1987-02-28` through `1994-03-31`.

`1987-01-31` is in `oil_data.csv` and falls in neither slice. The test window includes the eight-month gap in 1989 and the missing February 1991.

### Azure Automated ML

The notebooks use the Azure ML Python SDK v1 (`azureml.core`, `azureml.train.automl`). A workspace is loaded with `Workspace.from_config()`. The executed cells record:

| | First notebook | Second notebook |
| --- | --- | --- |
| Experiment | `oil_prediction` | `oil_prediction` |
| Workspace | `knowledge-session` | `knowledge-session` |
| Resource group | `Stanbic` | `Stanbic` |
| Region | `eastus2` | `eastus2` |
| Compute target | `forecast-compute` (already existed) | `aml-forcast` (already existed) |
| Run id | `AutoML_6bacc556-4f44-4c9c-bce2-22e37f1d21f5` | `AutoML_324acf08-2693-4ba9-9880-33f7759ad6cf` |
| Status | `Completed` | `Completed` |
| Start (UTC) | 2021-07-10 22:08:46 | 2021-07-14 15:42:31 |
| End (UTC) | 2021-07-10 22:32:42 | 2021-07-14 16:48:01 |

The create-cluster branch, which did not run, requests `STANDARD_DS12_V2` with `max_nodes=6`. The notebooks do not print the VM size of the clusters that were actually reused.

Shared `AutoMLConfig` settings:

- `task='forecasting'`
- `primary_metric='normalized_root_mean_squared_error'` (lower is better)
- `n_cross_validations=3`
- `enable_early_stopping=True`
- `forecast_horizon=24`
- `freq='D'`
- `short_series_handling=True`

The comment next to `freq='D'` says the frequency is hourly. The timestamps in the data are month-ends. Run properties record `num_iterations` of 1000, with experiment timeouts of 18 minutes (0.3 hours) and 60 minutes (1 hour). The search stopped at the timeout.

The first run leaves every forecasting model available to Automated ML. A commented line would have blocked `ExtremeRandomTrees`, `AutoArima`, and `Prophet`. The second run blocks those three and raises the timeout from 0.3 hours to 1 hour. `enable_dnn=True` is commented out in the second run.

Both runs print the same data-guardrail results: short-series handling passed, frequency detection passed (“all data points are aligned with detected frequency”), and no missing feature values were detected in training.

The fitted forecasting pipeline recorded in both notebooks uses `max_horizon=24`, `seasonality=7`, daily frequency, `target_lags=[0]`, and `target_rolling_window_size=0`. Calendar features kept for `Date` are year, half, quarter, month, day, weekday, day-of-quarter, and week. `Column1`, gas, and water are kept as numeric inputs, each with a median imputer and a missingness marker. The imputer values stored on the fitted pipeline are `Column1` 78.5, gas 10153062.5, and water 74630.85. The target column itself only gets a missingness marker. No raw feature is marked dropped.

### How forecasts were scored

After training, each notebook takes the best run, builds `X_test` from the 77-row test table, and removes the oil column into `y_test`. It then calls `fitted_model.forecast(X_test)`. The frame passed into `forecast` still contains that month’s gas, water, date, and `Column1`.

Scores are computed with `azureml.automl.runtime.shared.score.scoring.score_regression` over Azure ML’s scalar regression metric set, and printed to three decimal places. The scikit-learn metric functions imported at the top of the notebooks are not what produced those prints. Each notebook also draws one matplotlib figure of training oil, test oil, and the 77 predictions. The figures are embedded in the notebook outputs. There is no separate image or predictions file.

`len(y_predictions)` is 77 in both notebooks, the same length as the test dates. The configured horizon is 24.

## Results

Two different scores appear in the notebooks. The training log’s `METRIC` is cross-validation `normalized_root_mean_squared_error` during model search. The block labelled `[Test data scores]` is the 77-month holdout. Quote the training log for the search, and the test-score block for the holdout.

### Training search

Preset forecasters and the best logged pipeline from `AutoML Oil Prediction.ipynb` (validation normalized RMSE):

| Iteration | Pipeline | Validation normalized RMSE | Best so far |
| ---: | --- | ---: | ---: |
| 0 | AutoArima | 0.2328 | 0.2328 |
| 1 | ProphetModel | 0.2350 | 0.2328 |
| 2 | Naive | 0.2441 | 0.2328 |
| 3 | SeasonalNaive | 0.2551 | 0.2328 |
| 4 | Average | 0.1613 | 0.1613 |
| 5 | SeasonalAverage | 0.2300 | 0.1613 |
| 6 | ExponentialSmoothing | 0.2441 | 0.1613 |
| 11 | VotingEnsemble | 0.1488 | 0.1488 |

Iterations 7–10 are scaled decision-tree and LassoLars pipelines. Their validation scores are between 0.1651 and 0.2316, all above the Average model’s 0.1613. The log ends at iteration 11. The best fitted model is a `PreFittedSoftVotingRegressor` of iterations 4, 9, 8, 10, and 7 (Average, then three decision trees, then LassoLars) with weights 0.5333333333333333, 0.06666666666666667, 0.26666666666666666, 0.06666666666666667, and 0.06666666666666667.

Preset forecasters and the best logged pipelines from `AutoML Oil Prediction (v2).ipynb`:

| Iteration | Pipeline | Validation normalized RMSE | Best so far |
| ---: | --- | ---: | ---: |
| 0 | Naive | 0.2441 | 0.2441 |
| 1 | SeasonalNaive | 0.2551 | 0.2441 |
| 2 | Average | 0.1613 | 0.1613 |
| 3 | SeasonalAverage | 0.2300 | 0.1613 |
| 4 | ExponentialSmoothing | 0.2441 | 0.1613 |
| 29 | StandardScalerWrapper GradientBoosting | 0.1443 | 0.1443 |
| 36 | VotingEnsemble | 0.1406 | 0.1406 |

The captured log lists iterations 0–8 and 12–36. Iterations 9, 10, and 11 are not in that log. Later iterations are mostly decision trees, with RandomForest, ElasticNet, LassoLars, and gradient boosting. The best single pipeline in the log is iteration 29. The best fitted model is a `PreFittedSoftVotingRegressor` of iterations 29, 33, 2, and 20 (two gradient-boosting pipelines, Average, and a min-max-scaled decision tree) with weights 0.07142857142857142, 0.42857142857142855, 0.35714285714285715, and 0.14285714285714285.

On the validation metric the search was optimizing, the second ensemble (0.1406) is lower than the first (0.1488). In both searches the Average baseline, at 0.1613, beat Naive, SeasonalNaive, SeasonalAverage, ExponentialSmoothing, and, in the first run, AutoArima and Prophet.

### Holdout metrics

Printed `[Test data scores]` for the 77 test months. Absolute errors are in barrels, the unit of `MonthlyOil (bbl)`.

| Metric | First run | Second run |
| --- | ---: | ---: |
| explained_variance | 0.108 | 0.115 |
| mean_absolute_percentage_error | 89.967 | 87.173 |
| median_absolute_error | 35989.671 | 35605.289 |
| normalized_median_absolute_error | 0.198 | 0.196 |
| mean_absolute_error | 34938.764 | 34439.504 |
| normalized_mean_absolute_error | 0.192 | 0.189 |
| normalized_root_mean_squared_error | 0.219 | 0.214 |
| root_mean_squared_error | 39909.947 | 38948.181 |
| r2_score | −0.427 | −0.359 |
| spearman_correlation | 0.273 | 0.298 |
| normalized_root_mean_squared_log_error | 0.156 | 0.155 |
| root_mean_squared_log_error | 1.895 | 1.872 |

Holdout normalized RMSE moved from 0.219 to 0.214, and mean absolute error from 34938.764 to 34439.504 barrels. Both R² values are negative. An R² of zero is the score of predicting the test-set mean, so these forecasts scored below that constant on the R² definition used by the metric. Mean absolute percentage error stays near 90 and 87 as printed. Spearman correlation on the holdout is 0.273 and 0.298.

The holdout normalized RMSE is worse than the cross-validation score of the selected ensemble in both runs (0.219 against 0.1488, and 0.214 against 0.1406).

## Project context and individual contribution

This is an undergraduate group capstone, stored as a final-year project. Git history is the only record of who did what. Six commits, July 2021, all on `main`:

| Commit | Date | Author | What was added |
| --- | --- | --- | --- |
| `d26f663` | 2021-07-10 | Success | The original one-line README title. |
| `500a9ed` | 2021-07-10 | Generalsoi | `For SCL.xlsx`, described as the dataset to be used for the prediction. |
| `7df9207` | 2021-07-10 | Chidi Ndego | `For SCL.csv`. |
| `4f4f368` | 2021-07-10 | Chidi Ndego | `data+cleaning.ipynb` and `oil_data.csv`. |
| `e85e5ee` | 2021-07-11 | Chidi Ndego | `AutoML Oil Prediction.ipynb`, including the executed first run. |
| `fb50f63` | 2021-07-14 | Chidi Ndego | `AutoML Oil Prediction (v2).ipynb`, including the executed second run. |

Success and Generalsoi are the git author names on the first two commits; both commits use the same email address. This GitHub repository is a fork of [Generalsoi/final-year-project](https://github.com/Generalsoi/final-year-project).

From that history, Chidi Ndego’s committed work is the CSV export, the cleaning notebook, the aggregated modelling series, and both Azure AutoML notebooks, including the second experiment that blocked AutoArima, Prophet, and ExtremeRandomTrees and trained for up to one hour. The source workbook was committed by Generalsoi. No report, literature review, or other group member’s analysis is in this repository.

## Limitations and reproducibility

The holdout scores above are the results this repository actually stores. Reading them against the pipeline:

- The model is fit to a field-wide sum, so the forecast is not a forecast for one drainage point. Duplicate well-months are added twice, and one well-month contributes both a measured volume and a zero.
- `1987-01-31` is used in neither training nor test. The test period is 77 months with two gaps, while `forecast_horizon` is 24 and `freq` is daily. The fitted pipeline records weekly seasonality (`seasonality=7`) on monthly stamps.
- At score time the test frame still carries that month’s gas and water, plus `Column1`, the row index from the CSV. `Column1` is a numeric model input. It tracks time order, and its recorded median fill is 78.5, the median of the training indexes 0–157.
- The training log and the holdout disagree in level. Cross-validation preferred the ensembles over Average by a modest margin (0.1488 and 0.1406 against 0.1613). On the holdout, R² is negative and absolute errors are about 34,000–40,000 barrels per month against a series whose mean is about 79,000 barrels.
- Both notebooks print an Azure subscription id and a tenant id in their cell output. Those identifiers are not repeated here. Re-running the search needs `Workspace.from_config()`, which depends on a local Azure ML config that is not committed, plus access to the recorded workspace and compute targets. The SDK calls are the v1 `azureml.train.automl` API as used in July 2021.
- No package versions are pinned. Cleaning was executed on Python 3.9.4 and the AutoML notebooks on Python 3.6.9. No random seed is set in the notebook code. The full child-run list for iterations that the log skips is not saved outside the Azure ML run.
- Prediction vectors and the matplotlib figures exist only as notebook outputs. `oil_wells.xlsx` and `predictions.csv` are not in the tree.

To reproduce the aggregate from the committed source: run `data+cleaning.ipynb` with `For SCL.csv` in the working directory. The AutoML notebooks, as written, then download `oil_data.csv` from the `main` branch of this GitHub repository and submit a new remote run.
