# Literature Review

Forecasting bicycle availability in bike-sharing systems (BSS) has been widely studied within urban mobility and smart city research. While existing studies address similar forecasting challenges, they differ in their data sources, temporal granularity, prediction targets, feature selection and modelling approaches. This literature review provides a foundation for selecting relevant explanatory variables and machine learning models for station-level bicycle availability forecasting.

Ashqar et al. [1, 2] conducted two studies using station-level data from San Francisco's bike-sharing system. Their analysis incorporated minute-level occupancy information, weather conditions and engineered temporal features. In their subsequent study, they compared Random Forest and Least Squares Boosting (LSBoost) for station-level forecasting, as well as Partial Least Squares Regression (PLSR) for network-level prediction. Random Forest slightly outperformed LSBoost in station-level predictions, while PLSR successfully captured regional patterns. Their findings highlighted the predictive value of neighbouring station information and short forecasting horizons, with prediction accuracy declining as the forecast horizon increased.

Similarly, Cortez-Ordonez et al. [3] investigated bicycle-sharing activity in Barcelona using differencing methods to estimate hourly station activity. Their inclusion of spatial features resulted in relatively limited improvements in overall forecasting performance. In contrast, Faghih-Imani et al. [6] demonstrated the importance of the built environment and public transport accessibility in explaining bicycle-sharing demand, suggesting that spatial relationships may extend beyond geographical proximity alone.

Several studies have applied unsupervised learning methods to distinguish stations according to their characteristic usage patterns [5, 10]. In the context of Paris, previous research identified eight main behavioural clusters of Vélib stations [5]. Such approaches provide an opportunity to examine spatial and temporal heterogeneity within a bicycle-sharing network rather than treating all stations as behaviourally equivalent.

Beyond continuous occupancy forecasting, Dias et al. [4] investigated the prediction of station availability categories, including full, empty and normal conditions, up to 48 hours ahead. They argued that predicting precise bicycle counts over longer horizons may be less useful than forecasting operationally meaningful availability categories. Their Random Forest classifier outperformed Seasonal ARIMA (SARIMA) in identifying critical station conditions. Similarly, Jaber and Csonka [8] reported favourable performance of Random Forest compared with SARIMA, particularly when data availability was limited.

Other studies have evaluated alternative machine learning architectures. Ruffieux et al. [12] compared Random Forest with a Convolutional Neural Network (CNN), finding that Random Forest performed better for short-term predictions, while CNN offered advantages at longer forecasting horizons. Lainjo [9] compared Random Forest and XGBoost, identifying gradient boosting as the better-performing approach in the study.

Rozanec et al. [11] emphasised the importance of considering both regression and classification when evaluating occupancy forecasts. Gast et al. [7] extended the forecasting problem by introducing probabilistic predictions and uncertainty intervals for individual stations.

## Implications for This Study

The literature motivates several methodological choices in this project:

- Evaluating both continuous occupancy predictions and categorical station availability.
- Investigating tree-based machine learning models, particularly Random Forest and gradient boosting.
- Incorporating temporal, meteorological and spatial information.
- Evaluating multiple short-term forecasting horizons.
- Identifying distinct station behavioural patterns through unsupervised learning.

Building on these approaches, this project additionally evaluates machine learning against a persistence benchmark, investigates residual-based forecasting, and conducts ablation experiments to assess the incremental predictive contribution of historical occupancy, weather and neighbouring stations. Forecasting performance is also examined across behavioural station clusters.
