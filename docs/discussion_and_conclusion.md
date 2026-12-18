# Discussion and Conclusion

## Model Performance

The results demonstrate the importance of evaluating machine learning models against a meaningful forecasting benchmark. Persistence achieved strong predictive performance, particularly at short forecasting horizons, indicating that current station occupancy already contains substantial information about near-term bicycle availability.

The conventional Random Forest and LightGBM models achieved comparable regression performance. However, neither consistently outperformed persistence across all evaluation metrics. This suggests that directly predicting future occupancy does not necessarily provide sufficient additional predictive value over the current station condition.

Residual learning, which predicts the expected change in occupancy rather than its absolute future level, produced modest but consistent improvements at longer forecasting horizons. At the 60-minute horizon, the MAE-optimised residual model reduced mean absolute error by approximately 4.0% compared with persistence. An alternative residual model excluding weather features achieved an 8.0% reduction in RMSE.

These results indicate that model complexity should be justified through incremental forecasting improvements rather than high absolute performance metrics alone.

## Contribution of Feature Groups

The ablation experiments provided additional insights into the predictive relevance of different feature groups. Historical occupancy lags improved forecasting performance, suggesting that recent station dynamics contain information about subsequent changes in bicycle availability.

Neighbouring station occupancy provided relatively small additional improvements. This is broadly consistent with previous findings that geographical proximity alone may not fully capture the spatial relationships affecting bicycle-sharing activity.

Removing weather variables slightly improved the RMSE of the residual model during cross-validation. However, this finding should not be interpreted as evidence that weather conditions are generally irrelevant to bicycle-sharing demand. Instead, their incremental predictive value may be limited for short-term occupancy forecasting when current and historical occupancy information is already available.

## Classification Performance

The classification analysis revealed a trade-off between overall accuracy and the identification of extreme occupancy conditions.

At the 60-minute forecasting horizon, the MAE-optimised residual model improved overall classification accuracy from 68.81% to 70.01% compared with persistence. However, its macro F1 score decreased from 0.6569 to 0.6468.

The confusion matrices showed that the residual model improved the classification of low, neutral and high occupancy conditions but performed less effectively in identifying empty and full stations.

This limitation is particularly relevant from an operational and user perspective, as extreme occupancy conditions are associated with difficulties in renting or returning bicycles.

A possible extension would be to restructure the classification categories or investigate alternative classification objectives. Combining empty and low occupancy, or high and full occupancy, may improve aggregate classification performance. However, this would reduce the granularity and operational relevance of the predictions. Future work could instead focus on classification methods specifically designed to identify critical availability conditions.

## Station Behavioural Analysis

The integration of behavioural clustering and forecasting evaluation provides additional insights into the heterogeneity of the Vélib network.

At the 60-minute forecasting horizon, the MAE-optimised residual model outperformed persistence across all six station clusters. The largest improvements were observed at consistently low-availability stations (5.6%) and moderate-to-low availability stations (5.3%). In comparison, consistently high-availability stations experienced an improvement of only 0.8%.

These findings suggest that the additional predictive value of machine learning depends on station behaviour. Stations with consistently high availability may already be adequately represented by persistence, while other station types may benefit more from incorporating historical occupancy dynamics.

However, improved continuous occupancy forecasts for low-availability stations do not necessarily imply better identification of empty stations.

Behavioural clustering therefore provides a useful foundation for investigating whether station-specific or cluster-specific forecasting models could improve future predictions.

## Limitations

Several limitations should be considered when interpreting the results.

First, the dataset covers selected periods in July, August and October 2024 rather than a complete annual cycle. Consequently, the analysis does not fully capture seasonal variations, long-term changes in mobility behaviour or all operating conditions.

Second, station occupancy ratios rely on estimated rather than independently verified historical station capacities. Although capacity estimation is restricted to training-period observations, discrepancies between estimated and actual capacities may affect forecasting results. Occupancy ratios above 100% were retained to accommodate possible overflow parking and capacity estimation uncertainty.

Third, the interpretation of the original timestamps relies on an unverified timezone assumption. This may affect the alignment of temporal features and historical weather observations.

Fourth, the classification of extreme occupancy conditions remains challenging, partly due to differences in class representation and the tendency of regression-based forecasts to predict less extreme values.

Finally, the reported improvements relate to the observed historical test period. Further evaluation across independent periods would be necessary to establish the statistical robustness and operational generalisability of these findings.

## Future Research

The findings are consistent with previous research highlighting the importance of temporal granularity. Predictions at the 15-minute horizon were more accurate than predictions further into the future.

Future research could extend the observation period to capture seasonal variations and changing mobility patterns. Incorporating points of interest, public transport accessibility, transport disruptions, traffic conditions and major events could further improve the representation of urban mobility dynamics.

Additional work could investigate cluster-specific forecasting models, alternative classification objectives and probabilistic forecasts that communicate uncertainty to users and operators.

## Conclusion

Overall, this project provides a structured pipeline for station-level bicycle availability forecasting, combining exploratory data analysis, behavioural clustering, geospatial feature engineering and machine learning.

The results demonstrate that residual-based forecasting can provide measurable improvements over persistence, particularly at longer forecasting horizons and for selected station types. Nevertheless, persistence remains a competitive benchmark, especially for short-term forecasting and the identification of extreme availability conditions.

With additional data and further validation, these approaches could contribute to more informed bicycle-sharing operations and improved availability information for users across the Paris metropolitan area.