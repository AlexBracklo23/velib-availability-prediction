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

 # References

[1] Ashqar, H. I., Elhenawy, M., & Rakha, H. A. (2019).
Modeling bike counts in a bike-sharing system considering the
effect of weather conditions.
*Case Studies on Transport Policy, 7*(2), 261–268.
[DOI](https://doi.org/10.1016/j.cstp.2019.02.011)

[2] Ashqar, H. I., et al. (2022).
Network and station-level bike-sharing system prediction:
A San Francisco bay area case study.
*Journal of Intelligent Transportation Systems, 26*(5), 602–612.
[DOI](https://doi.org/10.1080/15472450.2021.1948412)

[3] Cortez-Ordoñez, A., Vázquez, P.-P., & Sanchez-Espigares, J. A. (2024).
Features that influence bike sharing demand.
*Heliyon, 10*(18), e37608.
[DOI](https://doi.org/10.1016/j.heliyon.2024.e37608)

[4] Dias, G. M., Bellalta, B., & Oechsner, S. (2015).
Predicting occupancy trends in Barcelona’s bicycle service
stations using open data.
*2015 SAI Intelligent Systems Conference (IntelliSys)*, 439–445.
[DOI](https://doi.org/10.1109/IntelliSys.2015.7361177)

[5] Etienne, C., & Oukhellou, L. (2014).
Model-Based Count Series Clustering for Bike Sharing System
Usage Mining: A Case Study with the Vélib’ System of Paris.
*ACM Transactions on Intelligent Systems and Technology, 5*(3), 1–21.
[DOI](https://doi.org/10.1145/2560188)

[6] Faghih-Imani, A., et al. (2017).
An empirical analysis of bike sharing usage and rebalancing:
Evidence from Barcelona and Seville.
*Transportation Research Part A: Policy and Practice, 97*, 177–191.
[DOI](https://doi.org/10.1016/j.tra.2016.12.007)

[7] Gast, N., et al. (2015).
Probabilistic Forecasts of Bike-Sharing Systems for Journey Planning.
*Proceedings of the 24th ACM International Conference on
Information and Knowledge Management (CIKM ’15)*, 703–712.
[DOI](https://doi.org/10.1145/2806416.2806569)

[8] Jaber, A., & Csonka, B. (2023).
Investigating the temporal differences among bike-sharing users
through comparative analysis based on count, time series,
and data mining models.
*Alexandria Engineering Journal, 77*, 1–13.
[DOI](https://doi.org/10.1016/j.aej.2023.06.087)

[9] Lainjo, B. (2022).
Application of Machine Learning in Predicting the Number of
Bike Share Riders.
*International Journal of Business, Management and Economics,
3*(4), 339–370.
[DOI](https://doi.org/10.47747/ijbme.v3i4.865)

[10] Li, D., & Zhao, Y. (2019).
A Multi-Categorical Probabilistic Approach for Short-Term
Bike Sharing Usage Prediction.
*IEEE Access, 7*, 81364–81369.
[DOI](https://doi.org/10.1109/ACCESS.2019.2923766)

[11] Rožanec, J. M., Krivec, T., & Keršič, V. (2022).
Bicycle Sharing Systems meet AI: forecasting bicycles
availability and decision-making.

[12] Ruffieux, S., et al. (2017).
Real-time usage forecasting for bike-sharing systems:
A study on random forest and convolutional neural network
applicability.
*2017 Intelligent Systems Conference (IntelliSys)*, 622–631.
[DOI](https://doi.org/10.1109/IntelliSys.2017.8324359)