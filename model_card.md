# Model Card

## Model Name

D2C Customer Churn Prediction Model

## Objective

Predict whether a customer will churn within the next 60 days.

## Dataset

rfm_modeling_snapshot.csv

## Target

churn_next_60d

## Models Used

1. Logistic Regression
2. Random Forest (Final Model)

## Performance

* Accuracy: 82.14%
* Precision: 79.03%
* Recall: 87.50%
* F1 Score: 83.05%
* ROC-AUC: 88.23%

## Threshold Selection

Threshold = 0.40

A recall-focused threshold was chosen because missing a churner is more costly than contacting a customer who would not churn.

## Key Features

* recency_days
* frequency_180d
* monetary_180d
* sessions_30d
* product_views_30d
* ticket_count_90d
* campaign_clicks_30d

## Limitations

* Uses historical behavior only.
* External business factors are not included.
* Requires periodic retraining.

## Monitoring

* Track prediction distribution
* Monitor recall and precision
* Detect feature drift
* Retrain quarterly
