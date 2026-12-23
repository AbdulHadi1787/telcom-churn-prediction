# Telco Customer Churn Prediction

Predicts which telecom customers are likely to leave.

## Data
Kaggle "Telco Customer Churn": 7,043 customers, about 27% churners.
Download the CSV and place it next to the notebook.

## Method
- Removed `customerID`, filled blank `TotalCharges` with 0, one-hot encoded
  the categorical features
- Stratified train, validation and test split
- Scaled features using training statistics only (logistic regression)
- Chose each model's threshold on validation: highest churn recall
  with precision above 0.5

## Model comparison (validation)
| Model | Threshold | Churn recall |
|---|---|---|
| Logistic regression | 0.25 | 0.79 |
| Random forest | 0.30 | 0.77 |

Kept logistic regression: similar performance and simpler.

## Test results (logistic regression, threshold 0.25)
| Recall | Precision | F1 | Accuracy |
|---|---|---|---|
| 0.79 | 0.50 | 0.61 | 0.74 |

## Next steps
XGBoost, scikit-learn pipeline, deployment with FastAPI
