# Electricity Load Forecasting Using Transformer and Traditional Models

Comparitive analysis of Transformers and Traditional forecasting models  for electricity load prediction

## Project Overview

This academic case study presents a comparative analysis of Transformer-based and traditional forecasting approaches for predicting electricity consumption.

The objective was to investigate whether attention-based deep learning models provide better forecasting performance than classical statistical and machine learning approaches.

## Problem Statement

Electricity consumption exhibits recurring temporal patterns and irregular fluctuations. Accurate forecasting can support electricity demand planning, energy management and operational decision-making.

This study investigates different approaches for one-step-ahead electricity load prediction.

## Dataset

- Dataset: Electricity Load Diagrams 2011–2014
- Source: UCI Machine Learning Repository
- Original dataset: 370 customers
- Sampling interval: 15 minutes
- Experimental scope: One selected customer series
- Prediction horizon: Next 15-minute reading
- Test observations: 21,039

## Models Implemented

1. Transformer Encoder
2. Long Short-Term Memory (LSTM)
3. Simple Recurrent Neural Network (RNN)
4. Ridge Regression with Seasonal Lag Features
5. SARIMA

A seasonal naive forecasting method was also used as a baseline.

## Methodology

- Data loading and preprocessing
- Missing-value treatment
- Chronological train-validation-test splitting
- Historical sequence generation
- Seasonal feature engineering
- Model training and prediction
- Comparative evaluation

## Key Findings

| Model | RMSE | MAE | R² |
|---|---:|---:|---:|
| Ridge Regression | 8.5548 | 5.9738 | 0.9369 |
| Transformer | 8.5996 | 6.0577 | 0.9362 |
| RNN | 9.0687 | 6.4484 | 0.9291 |
| LSTM | 9.3591 | 6.6317 | 0.9245 |
| SARIMA | 9.8308 | 7.2090 | 0.9167 |

## Important Observations

- Ridge Regression achieved the lowest RMSE and MAE.
- Transformer demonstrated closely comparable predictive performance.
- Ridge Regression required approximately 0.213 seconds of fitting time.
- Transformer required approximately 574.016 seconds in the reported run.
- All five trained models outperformed the seasonal naive baseline on RMSE.

## Key Takeaway

A more complex architecture does not necessarily guarantee better predictive performance.

Model selection should consider forecasting accuracy, computational cost and the characteristics of the dataset.

## Real-World Applications

The concepts explored in this study can support:

- Electricity demand forecasting
- Energy consumption monitoring
- Load management
- Demand planning
- Smart building energy management

These are potential applications; this academic experiment did not deploy a production energy-management system.

## Limitations

- Evaluation used one selected customer series.
- Only one-step-ahead forecasting was studied.
- Models used fixed experimental configurations.
- Results require broader validation across customers and forecast horizons.

## Future Enhancements

- Evaluate multiple customer consumption patterns.
- Extend to multi-step forecasting.
- Include weather and additional contextual features.
- Perform rolling-origin backtesting.
- Explore uncertainty-aware forecasting.

## Technologies Used

Python | TensorFlow/Keras | Scikit-learn | Statsmodels | NumPy | Pandas

## Academic Project

M.Sc. Data Science  
SASTRA Deemed University
