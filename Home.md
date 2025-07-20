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

The `summaryFunction` argument in R's `trainControl()` (from the `caret` package) specifies how model performance is summarized during resampling (e.g., cross-validation) and hyperparameter tuning. It determines which metrics are calculated and optimized.

## Uses of `summaryFunction`
- Override default metrics (e.g., use `F1 score` instead of `Accuracy` for imbalanced data.

- It computes multiple metrics (e.g., `Precision` , `Recall`, `AUC`) simultaneously.

## Used functions of `summaryFunction`
- `defaultSummary`
   It is default for most models. It calculates metrics like Accuracy/Kappa for classification and RMSE/R2 for regresssion problems.

- `twoClassSummary`
   It is used for **binary classification** with probabilities. It calculates multiple metrice like ROC, Sensitivity, Specificity.

- `multiClassSummary`
   It is used for multiple-class classification. It calculates metrice like LogLoss, AUC, Accuracy, etc. 

- `prSummary`
   It is used during imbalanced classification. It calculates metrices like Precision, Recall and F1.  

---
## Example: Binary Classification of `iris dataset` in `trainControl()` with `summaryFunction` argument ##

library(tidyverse)
library(caret)
### load the dataset ###
data(iris)

str(iris)
unique(iris$Species)

### binarize the iris dataset ###
iris_binary<- iris%>%
  filter(!Species == "virginica")%>%
  droplevels()

### see the levels ###
unique(iris_binary$Species)

### standarize the predictions ###
preproc <- preProcess(iris_binary[,-5], method = c("center","scale"))
iris_binary_scaled<-iris_binary
iris_binary_scaled[, 1:4] <- predict(preproc, iris_binary[, -5])
head(iris_binary_scaled)

## Use summaryFunction argument for binaryclassification ##
ctrl<- trainControl(
  method = "cv",
  summaryFunction = twoClassSummary,  # Calculates ROC, Sens, Spec
  classProbs = TRUE, savePredictions = TRUE                  # Required for AUC
)

model <- train(
  Species ~ ., 
  data = iris_binary,
  method = "glm",
  metric = "ROC",                    # Optimize this metric
  trControl = ctrl
)

summary(model)








