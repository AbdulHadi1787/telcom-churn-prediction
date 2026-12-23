
# Telco Customer Churn Prediction

Predicts which telecom customers are likely to leave.

**Data:** Kaggle Telco Customer Churn (7,043 customers, about 27% churners)

**Method:** Logistic regression with scaled features. Threshold (0.25) chosen
on a validation set: highest recall with precision of at least 0.5.

**Test results (churn class):** recall 0.79, precision 0.50, F1 0.61

**Next steps:** random forest and XGBoost comparison, pipeline, deployment
