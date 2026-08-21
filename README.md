# Modeling Monthly Soil Surface Water Content

Submission for the **OpenGeoHUB Summer School Hackathon** — Kaggle competition
[*Modeling Monthly Soil Surface Water Content*](https://www.kaggle.com/competitions/modeling-monthly-soil-surface-water-content/leaderboard).


## Task

Predict **`sswc_m`** — monthly soil surface water content (%) — at station
locations across the study area, using MODIS land-surface remote sensing
covariates and climate reanalysis data. The target is observed at a network
of ground stations (train) and must be predicted at held-out
stations/pixels (test).

## Approach

The final pipeline, in [`final_model.ipynb`](final_model.ipynb):

1. **Data preparation** — merges station observations with `(x, y)` pixel
   lookups and joins monthly MODIS/ERA5-Land climate predictors (see
   [Acknowledgements](#acknowledgements) for how those predictors were
   built).
2. **Lag features** — previous 1–3 months' soil moisture at the same
   station (train only), kept only where the calendar gap truly matches.
   Used for exploratory scenario screening in items 4/6 below, but
   **not** part of the final model — see item 7.
3. **Exploratory analysis** — Spearman feature correlation matrix, full
   and with pixel-window-averaged duplicates removed (see
   [Figures](#figures)).
4. **Feature scenarios** — several candidate feature sets are screened,
   from a minimal "core" LST/EVI/seasonality set up to sets that add
   lag features, radiation, and ERA5/MODIS evapotranspiration.
5. **Cross-validation** — `GroupKFold` grouped by station, and a
   **spatially-blocked** variant (KMeans over station coordinates) to guard
   against spatial leakage between folds that are geographically close
   (see [Figures](#figures)).
6. **Model screening** — a fixed Random Forest is scored on every scenario
   under both CV strategies, to rank feature sets and check for spatial
   leakage.
7. **Hyperparameter tuning & final feature set** — the final feature set
   is `CORE` plus every `pix_*` monthly predictor (**no lag features** —
   they're screened above but not used in the final model).
   `RandomForestRegressor` is tuned over it with `HalvingRandomSearchCV`
   (resourced on `n_estimators`) under the spatially-blocked folds.
8. **Final model & submission** — refit on the full training set with the
   tuned parameters, predict on `test`, and write the submission file.
9. **Alternative: ExtraTreesRegressor** — the same feature set from item
   7, re-tuned and refit with `ExtraTreesRegressor` instead of
   `RandomForestRegressor`, for comparison.

## Figures

**Monthly time series by station**

![Monthly soil surface water content, all stations](plots/monthly_timeseries_by_station.png)

Every station's `sswc_m` trajectory (light grey) plus the cross-station
mean (bold) and ±1 std band, showing the shared seasonal cycle and the
spread between stations — see Section 4 of the notebook.

**Cross-validation fold comparison**

![Per-station vs. spatially-blocked fold comparison](plots/FoldingMethodComparision.png)

Per-station folds (left) scatter validation stations throughout the
training area; spatially-blocked folds (right) hold out contiguous
geographic regions instead, guarding against spatial leakage — see
Section 6 of the notebook.

**Feature correlation**

![Feature correlation matrix](plots/correlation_matrix_full.png)

Spearman correlation across all engineered predictors and the target —
see Section 4 of the notebook.

## Results (cross-validation)

Spatially-blocked 5-fold CV RMSE for each of the two submitted models,
both on the same `CORE` + `pix_*` feature set (lower is better; `sswc_m`
is in the original % units):

| Model | CV RMSE |
|---|---|
| RandomForest (Section 9) | 37.05 |
| ExtraTrees (Section 10) | 39.83 |

Lag-containing feature scenarios scored much lower in the earlier
screening (RMSE ~21–24) than any non-lag scenario (~37–39), but were
deliberately left out of the final feature set — see item 7 in
[Approach](#approach) — so that gap is expected and isn't a sign either
final model underperforms its screening.

## Persistence Baseline

Section 4 of the notebook also scores a **persistence baseline**: with
no model at all, predict next month's `sswc_m` as exactly this month's
value (the true `sswc_m_lag1` from Section 3).

| Baseline | RMSE | MAE |
|---|---|---|
| Persistence (predict = previous month) | 32.716 | 22.812 |

Persistence is the standard floor for any time-series forecasting
task — a real model needs to beat "nothing changed since last month."
Its RMSE (32.7) sits well below the non-lag scenarios from Section 7
(RMSE ~37–39), confirming there's strong month-to-month autocorrelation
in soil moisture; that's the same signal the lag-feature scenarios pick
up on to reach RMSE ~21–24 (see [Results](#results-cross-validation)).

It can't be computed for the actual Kaggle submission, though: the
held-out test stations never appear in `train` (Section 6 confirms
`stations in both: 0`), so there's no "previous month" to look up for
any test row. That's exactly why lag features — and persistence along
with them — are left out of the final feature set in Section 9, even
though they're clearly informative in-sample.

## Repository Structure

```
Hackhaton-EOSummerSchool2026/
├── README.md
├── requirements.txt
├── final_model.ipynb
├── GEE_dataResampling.txt
├── data/
│   ├── train.csv
│   ├── test.csv
│   └── sample_submission.csv
├── produced_data/
│   ├── stations.csv
│   ├── stations_4326.csv
│   └── monthly_predictors_2001_2024.csv
├── plots/
│   ├── monthly_timeseries_by_station.png
│   ├── FoldingMethodComparision.png
│   └── correlation_matrix_full.png
└── submissions/
    ├── final_model_submission.csv
    └── final_model_submission_extratrees.csv
```

`monthly_predictors_2001_2024.csv` is not pushed to this repo — see [Data](#data) below for the Google Drive link.

## Data

The competition files (`data/train.csv`, `data/test.csv`,
`data/sample_submission.csv`) and the small station lookup tables in
`produced_data/` are included in this repository as-is.

The large engineered monthly predictor table
(`produced_data/monthly_predictors_2001_2024.csv`) — built from MODIS and
ERA5-Land data on Google Earth Engine using the script in
[`GEE_dataResampling.txt`](GEE_dataResampling.txt) (see
[Acknowledgements](#acknowledgements)) — along with the resulting
submitted prediction files, is available on Google Drive:

📁 **[Google Drive folder](https://drive.google.com/drive/folders/1Rn2TKUTIj6mWOS0R8U3AoS5QCpzF9ZFW?usp=sharing)**

Download the data needed to reproduce the model and the resulting
submission files directly from there.

## Setup

```bash
python -m venv .venv
.venv\Scripts\activate            # Windows
# source .venv/bin/activate       # macOS/Linux

pip install -r requirements.txt
jupyter notebook final_model.ipynb
```

Requires the large `produced_data/` predictor table described above to be
present locally before running the data-preparation cells.

## Acknowledgements

The additional predictors were derived using Google Earth Engine. Monthly
evapotranspiration, precipitation, temperature and solar radiation
variables were extracted at each station location from MODIS and
ERA5-Land archives for the period 2001–2024. The full processing chain is
provided in *__GEE_dataResampling.txt__*. The data retrieval code was
written primarily with the assistance of AI tools (Claude Code and
Codex) and was subsequently reviewed and verified by the author.

AI assistance (Claude Code) was also used more broadly across this
project for code review and bug fixing, and for drafting/structuring the
documentation (markdown) throughout the notebook and this README. All
modeling decisions and data collection were carried out by the author.
