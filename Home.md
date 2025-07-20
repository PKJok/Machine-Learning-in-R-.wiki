# Choosing the Right `metric` Used in `train()` Function

The `metric` parameter in R's `train()` function (from the **`caret`** package) determines how your model performance will be evaluated during training and tuning.  
The choice depends on your dataset type (e.g., classification, regression) and your goal.  

Here's a common guide:

---

## 1. For Classification Problems

### a) Binary Classification (2 classes) (e.g., *yes/no*)

- **"Accuracy"**  
  Used when classes are **balanced**. Measures the percentage of correct predictions.

- **"Kappa"**  
  Used for **imbalanced classes**. Adjusts accuracy by accounting for chance agreement. Reflects class distribution.

- **"ROC" (AUC)**  
  Used for **probabilistic outcomes**. Measures the area under the ROC curve.  
  Evaluates how well the model distinguishes between classes across all possible thresholds.  
  Effective with **imbalanced classes**.

- **"Sensitivity"**  
  Focuses on minimizing **false negatives** (e.g., disease detection).

- **"Specificity"**  
  Focuses on minimizing **false positives** (e.g., spam filtering).

- **"Precision"**  
  Useful when minimizing **false positives** is important (e.g., fraud detection).

- **"Recall"**  
  Equivalent to **Sensitivity**.

- **"F1" Score**  
  Balances **Precision** and **Recall**. Ideal for **imbalanced data**.

---

### b) Multi-Class Classification (>2 classes)

- **"Accuracy"**  
  Default choice for **balanced** classes.

- **"Kappa"**  
  Useful for adjusting performance with **class imbalance**.

- **"logLoss"**  
  Used to evaluate **probabilistic classification models**.  
  Measures prediction uncertainty by penalizing incorrect predictions and rewarding confident, correct ones.  
  Effective for **imbalanced datasets** and helpful in **model calibration** (detecting overconfident/underconfident models).

---

## 2. For Regression Problems

Used for predicting **continuous values** (e.g., temperature, salary, weight)

- **"RMSE" (Root Mean Squared Error)**  
  Default metric. Penalizes large errors. **Sensitive to outliers**.

- **"MAE" (Mean Absolute Error)**  
  More **robust to outliers** compared to RMSE.

- **"Rsquared"**  
  Explains the proportion of variance in the dependent variable. Ranges from **0 (bad)** to **1 (perfect)**.

- **"MAPE" (Mean Absolute Percentage Error)**  
  Shows **relative error as a percentage** of actual values. Useful for **business and forecasting metrics**.

---
# Purpose of `summaryFunction` in `trainControl()` #










