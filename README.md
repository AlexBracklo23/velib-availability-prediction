# Vélib Bike Availability Prediction | Paris

A spatiotemporal machine learning project investigating short-term
bike availability across the Vélib bike-sharing network in Paris.

The project combines urban mobility analysis, geospatial data,
station behavioural clustering and time-series forecasting to
predict station occupancy up to 60 minutes in advance.

Originally developed as a university machine learning project,
the analysis was subsequently refactored to improve reproducibility,
temporal validation and model evaluation.

## Project Overview

| | |
|---|---|
| Location | Paris Metropolitan Area, France |
| Raw dataset | 14.2 million observations |
| Active station observations | 13.69 million |
| Stations analysed | 1,466 |
| Observation period | July, August and October 2024 |
| Original sampling frequency | Approximately 5 minutes |
| Forecast horizons | 15, 30, 45 and 60 minutes |
| Station behavioural clusters | 6 |

## Research Questions

- How does bicycle availability vary across locations and times of day?
- Can stations be grouped according to their characteristic occupancy patterns?
- Can machine learning outperform simple persistence forecasting?
- What additional predictive value do historical occupancy, weather
  and neighbouring stations provide?
- Does forecasting performance vary across different station types?

For the academic background and previous research motivating
this project, see the [Literature Review](docs/literature_review.md).

## Key Findings

- Residual learning combined with historical occupancy features
  improved forecasting performance at longer prediction horizons.
- At the 60-minute horizon, the MAE-optimised model reduced mean
  absolute error by 4.0% compared with persistence.
- An alternative residual model without weather features reduced
  RMSE by 8.0%.
- The MAE-optimised model outperformed persistence across all six
  station behavioural clusters.
- Persistence remained highly competitive for short-term forecasting
  and identifying extreme occupancy conditions.

## Exploratory Data Analysis

Station occupancy exhibits distinct temporal patterns between
weekdays and weekends, reflecting differences in urban mobility
behaviour.

![Weekday and weekend occupancy](results/figures/weekday_weekend_occupancy.png)

## Station Behavioural Clustering

Stations were grouped using historical weekday and weekend
occupancy profiles at 15-minute intervals.

Principal Component Analysis (PCA), K-Means and K-Medoids
were evaluated before selecting a six-cluster K-Means solution
based on behavioural interpretability and clustering performance.

![Station occupancy profiles](results/figures/clustering_profiles_comparison.png)

The spatial distribution of these clusters illustrates the
geographical heterogeneity of bicycle availability patterns
across the Paris metropolitan area.

![Spatial distribution of station clusters](results/figures/station_clusters_map.png)

## Forecasting Methodology

The forecasting target is the station occupancy ratio, defined as
the number of available bicycles divided by estimated station capacity.

The feature engineering pipeline combines:

- Calendar and temporal information
- Current station occupancy
- Historical station occupancy lags
- Weather conditions
- Historical occupancy of the three closest stations

Both regression and five-category occupancy classification
were evaluated.

### Models

- Persistence benchmark
- Random Forest
- LightGBM
- Residual LightGBM
- Residual LightGBM with historical occupancy lags

Residual learning predicts the expected change in occupancy
rather than the absolute future occupancy level.

### Evaluation Strategy

Model development uses expanding-window temporal cross-validation,
with a reserved test period starting on 14 October 2024.

Station capacities are estimated using training-period observations.
Prediction targets are matched using exact temporal intervals,
and historical neighbour features are constructed to prevent
future-information leakage.

Ablation experiments evaluate the contribution of historical
occupancy, weather, neighbouring stations and alternative
training objectives.

## Final Model Performance

![Model performance comparison](results/figures/model_test_performance.png)

### Results at the 60-Minute Forecast Horizon

| Metric | Persistence | Residual + Lags (MAE) | Residual without Weather |
|---|---:|---:|---:|
| MAE | 0.0899 | **0.0863** | 0.0866 |
| RMSE | 0.1361 | 0.1293 | **0.1252** |
| R² | 0.8134 | 0.8317 | **0.8421** |
| Accuracy | 68.81% | **70.01%** | 69.19% |
| Macro F1 | **0.6569** | 0.6468 | 0.5995 |

The results demonstrate modest but meaningful improvements over
persistence, particularly at longer forecasting horizons.

The improvement in overall classification accuracy comes with
a trade-off in the detection of extreme occupancy conditions.

## Forecasting Performance by Station Type

The additional predictive value of machine learning varies
according to station behaviour.

The largest reductions in MAE were observed at consistently
low-availability stations (5.6%) and moderate-to-low availability
stations (5.3%).

![Model performance by station cluster](results/figures/model_performance_by_cluster.png)

For a detailed interpretation of the findings, methodological
limitations and future research opportunities, see the
[Discussion and Conclusion](docs/discussion_and_conclusion.md).

## Repository Structure

```text
velib-availability-prediction/
├── notebooks/
│   ├── 01_data_preparation.ipynb
│   ├── 02_exploratory_analysis.ipynb
│   ├── 03_station_clustering.ipynb
│   ├── 04_feature_engineering.ipynb
│   └── 05_model_training.ipynb
├── data/
│   ├── raw/
│   ├── processed/
│   └── sample/
├── results/
│   ├── figures/
│   ├── clustering_evaluation.csv
│   ├── cv_results.csv
│   ├── cv_summary.csv
│   ├── ablation_results.csv
│   ├── final_test_results.csv
│   └── model_performance_by_cluster.csv
├── src/
├── requirements.txt
├── .gitignore
└── README.md
```

## Technologies

| Area | Tools |
|---|---|
| Programming | Python |
| Data processing | Pandas, NumPy, DuckDB, PyArrow |
| Machine learning | Scikit-learn, LightGBM |
| Dimensionality reduction | PCA |
| Clustering | K-Means, K-Medoids |
| Geospatial analysis | GeoPandas |
| Visualisation | Matplotlib, Seaborn |
| Development | Jupyter Notebooks, VS Code, Git |

## Installation

Python 3.11 is recommended.

Create and activate a virtual environment:

```bash
python3.11 -m venv .venv
source .venv/bin/activate
```

Install the project dependencies:

```bash
python -m pip install -r requirements.txt
```

Open the notebooks using the virtual environment as the
Jupyter kernel and execute them in numerical order.

## Data

The analysis uses historical Vélib station-status observations,
station location metadata and hourly weather observations for Paris.

The original input files are:

- `velib_data_merged.csv`
- `velib-emplacement-des-stations.csv`
- `Paris 2024-07-24 to 2024-08-24.csv`
- `Paris 2024-10-01 to 2024-10-24.csv`

The raw dataset and generated intermediate datasets are excluded
from version control due to their size.

Full reproduction requires access to the original input data.
Aggregated evaluation results and generated figures are included
in the repository.

### Data Sources and Attribution

- **Vélib station availability:** Historical station-status data
  collected by the author in 2024 using the
  [Vélib Métropole GBFS API](https://www.velib-metropole.fr/donnees-open-data-gbfs-du-service-velib-metropole).

- **Station location data:** [Vélib Métropole — Paris Open Data](https://opendata.paris.fr/explore/dataset/velib-emplacement-des-stations/),
  published under the Open Database License (ODbL).

- **Weather data:** [Weather Data Provided by Visual Crossing](https://www.visualcrossing.com/).

Third-party raw datasets are not distributed with this repository
and remain subject to their respective licensing conditions.

To reproduce the analysis, place the original input files in
`data/raw/`. The data preparation notebook automatically converts
the occupancy CSV into Parquet format when necessary.

## Limitations

- The observation period covers selected dates in 2024 rather
  than a complete year.
- The timestamps require an assumed timezone interpretation.
- Station capacities are estimated from historical observations.
- Occupancy ratios above 100% are retained to accommodate
  possible overflow parking and capacity estimation uncertainty.
- The models have limited ability to identify extreme station
  occupancy conditions at longer prediction horizons.
- Historical forecasting performance does not establish
  performance under current operating conditions.

The project is a retrospective research analysis rather than
a deployed real-time forecasting service.

## Author

Alexander Bracklo

Interests: Urban Data Science, Smart Cities, Geospatial Analytics
and Machine Learning.

## License

The original source code is released under the
[MIT License](LICENSE).

Third-party datasets are not covered by this software license
and remain subject to their respective licensing conditions.