# Solar Power Plant Analytics — Generation Forecasting, Maintenance & Fault Detection

Author: **Jabrail Atakishiyev**

## Overview

This project analyzes 34 days of operational data from two solar power plants (Plant 1 and Plant 2). Each plant has two data sources:

- **Generation data** — collected at the **inverter level** (DC power, AC power, daily yield, total yield), 15-minute intervals.
- **Weather sensor data** — collected at the **plant level** (ambient temperature, module temperature, irradiation), 15-minute intervals.

The task (per the technical brief) was to:

1. Explain how solar power plants work (technical presentation).
2. Build an algorithm to **forecast power generation** for the next several days.
3. Use data analysis to identify the **need for panel cleaning / maintenance**.
4. Build an algorithm to **detect faulty or underperforming inverters**.

## Repository Structure

```
├── Stage 1 Data Preparation/
│   └── Stage_1_Data_Preparation.ipynb       # Cleaning, merging, missing-data handling
│                                             # (outputs plant1/2_merged_clean.csv locally, not committed — see .gitignore)
│
├── Stage 2 Exploratory Data Analysis & Visualization/
│   └── Stage_2_Visualization.ipynb          # Trends, correlations, cleaning-need &
│                                             # fault-detection analysis
│
├── Stage 3 Forecasting/
│   ├── Stage_3_Forecasting_Plant_1.ipynb    # Model training + 7-day forecast, Plant 1
│   ├── Stage_3_Forecasting_Plant_2.ipynb    # Model training + 7-day forecast, Plant 2
│   ├── models/                              # Saved trained models (.joblib)
│   └── forecast datas/                      # 7-day forecast output (.csv)
│
├── README.md                                # this file
└── Presentation.pdf                         # technical presentation
```

> **Note:** Raw source data (`data/`) and the original task brief (`Description.docx`) are excluded from this repository (see `.gitignore`) — they were provided externally and are not the author's own material. Run Stage 1 locally with the original CSVs to regenerate `plant1_merged_clean.csv` / `plant2_merged_clean.csv`, which the later stages consume.

## Pipeline

### Stage 1 — Data Preparation
- Resolves a date-format mismatch between files.
- Removes duplicates, builds a complete 15-minute time grid per inverter (so missing timestamps don't skew later stages).
- Fills missing values (forward/backward fill for power columns; day-aware handling for the cumulative `DAILY_YIELD` column).
- Merges generation + weather data per plant on `DATE_TIME` + `PLANT_ID`.
- Adds helper columns: `DATE`, `HOUR`, `IS_DAYTIME`, `EFFICIENCY` (AC/DC ratio).
- Saves `plant1_merged_clean.csv` and `plant2_merged_clean.csv` (local output, not committed).

### Stage 2 — Exploratory Data Analysis & Visualization
- Daily and hourly generation trends per plant.
- Inverter-to-inverter output comparison and outlier detection (boxplots).
- Weather-vs-generation relationships (irradiation, temperature) and correlation heatmaps.
- **Panel cleaning / maintenance need**: a *performance ratio* is computed per inverter (actual output vs. the plant average at the same irradiation level). Inverters whose ratio is below a statistical (IQR-based) threshold, or whose ratio trends steadily downward over the 34 days, are flagged as needing cleaning.
- **Faulty inverter detection**: a *combined fault score* blends the performance-ratio shortfall with the percentage of unexpected zero-output readings during daytime. This distinguishes a **gradual decline** (soiling → cleaning) from a **sudden, non-recovering drop** (equipment fault → repair).

### Stage 3 — Forecasting
For each plant, independently:
- Aggregates inverter-level data to plant level and engineers calendar features (hour, day of week, cyclical hour encoding) and lag/rolling features of `AC_POWER`.
- Trains and compares **11 regression models** (Linear/Ridge/Lasso/ElasticNet, KNN, SVR, Decision Tree, Random Forest, Extra Trees, Gradient Boosting, XGBoost) with a **time-based train/test split** (no shuffling, since this is time-series data).
- Tunes the best model with `GridSearchCV` using `TimeSeriesSplit` (prevents lag features from leaking future information into training).
- Because a real multi-day forecast can't use future ground-truth weather, three **separate weather-forecasting models** (irradiation, ambient temperature, module temperature) are trained from calendar + short-horizon lag features only.
- Runs a **recursive 672-step (7-day, 15-min interval) forecast**: at each step, weather is predicted first, then fed into the power model together with the AC power lags built from the forecast itself.
- **Validates the approach with a backtest** against real held-out data before producing the true future forecast, and checks whether recursive error compounds over the 7-day horizon.
- Saves the tuned models (`models/*.joblib`) and the final 7-day forecast (`forecast datas/*.csv`).

**Result highlights (one-step-ahead test performance):**

| Plant | Best model for AC_POWER | Test R² | Test RMSE |
|---|---|---|---|
| Plant 1 | XGBoost | 0.997 | 458.7 |
| Plant 2 | Gradient Boosting | 0.909 | 1677.2 |

**Recursive 7-day forecast reliability (backtest against real held-out data):**

| Plant | Backtest RMSE | Backtest MAE | Backtest MAPE (daytime) |
|---|---|---|---|
| Plant 1 | 3340.7 | 1855.2 | ~190% |
| Plant 2 | 2815.3 | 1700.5 | ~207% |

> **Note:** One-step-ahead metrics above reflect the model's accuracy predicting a single 15-minute step forward using real lag inputs. The actual deliverable — a 672-step *recursive* 7-day forecast — is a substantially harder task, since each step's prediction feeds into the next as a lag input, allowing error to compound. The backtest above shows this compounding is significant: horizon-degradation analysis (Section 13 of the Stage 3 notebooks) shows accuracy declining day-over-day into the forecast window. This gap between one-step and multi-step accuracy is expected behavior for recursive forecasting on a 34-day dataset, and is flagged here explicitly rather than only in the notebook, so it isn't mistaken for the headline result.

## How to Run

1. Install dependencies: `pandas`, `numpy`, `matplotlib`, `seaborn`, `scikit-learn`, `xgboost`, `joblib`.
2. Place the original `data/` folder (Plant 1/2 Generation & Weather Sensor CSVs) alongside the `Stage 1 Data Preparation/` folder — it is not included in this repository.
3. Run the notebooks in order — **Stage 1 → Stage 2 → Stage 3** — since each stage consumes the previous stage's output CSV.
4. Stage 3 notebooks are run independently per plant and write their trained models/forecasts into `models/` and `forecast datas/`.

## Deliverables

- `README.md` — this file.
- `Presentation.pdf` — technical presentation (how solar plants work + project results).
- Source notebooks (Stages 1–3) and saved models/forecasts, as included in this repository.
