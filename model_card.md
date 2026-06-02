# Model Card

## Model Name

Customer Churn Prediction Model

---

## Intended Use

This model predicts whether a customer is likely to churn within the next 60 days.

The model is intended to support:

* Customer retention campaigns
* Marketing prioritization
* Loyalty program targeting
* Customer success interventions

The model should support decision-making and not replace human judgment.

---

## Data Used

Dataset:

* rfm_modeling_snapshot.csv

Target Variable:

* churn_next_60d

Feature Categories:

* Demographic attributes
* Purchase behavior
* Product return behavior
* Customer support activity
* Website engagement
* Marketing engagement

---

## Leakage Prevention

Only information available at or before the customer snapshot date was used.

The following fields were excluded from model training:

* customer_id
* snapshot_date
* split
* churn_next_60d

No future information from the prediction window was used as model input.

---

## Models Evaluated

1. Logistic Regression
2. Random Forest
3. XGBoost

Logistic Regression was selected because it achieved the strongest validation performance.

---
## Model Selection and Threshold

Three models were evaluated during development:

| Model               | Accuracy | Precision | Recall | F1     | ROC-AUC |
| ------------------- | -------- | --------- | ------ | ------ | ------- |
| Logistic Regression | 0.8214   | 0.8085    | 0.7755 | 0.7917 | 0.8820  |
| Random Forest       | 0.7976   | 0.7970    | 0.7211 | 0.7571 | 0.8788  |
| XGBoost             | 0.7946   | 0.7671    | 0.7619 | 0.7645 | 0.8777  |

Although Random Forest and XGBoost are more complex ensemble models, Logistic Regression achieved the strongest validation performance across all evaluation metrics and was therefore selected as the final production model.

The final operating threshold was set to **0.40**.

This threshold was chosen because it achieved the best balance between precision and recall while maximizing F1-score. From a business perspective, missing a customer who will churn is generally more costly than contacting a customer who would have remained active.


## Validation Performance

| Metric    | Value  |
| --------- | ------ |
| Accuracy  | 0.8214 |
| Precision | 0.8085 |
| Recall    | 0.7755 |
| F1 Score  | 0.7917 |
| ROC-AUC   | 0.8820 |

---

## Final Test Performance

| Metric    | Value  |
| --------- | ------ |
| Accuracy  | 0.8125 |
| Precision | 0.7778 |
| Recall    | 0.8750 |
| F1 Score  | 0.8235 |
| ROC-AUC   | 0.8857 |

---

## Key Drivers of Churn

The most influential predictors identified by the model were:

### Return Rate

Customers who frequently return products are significantly more likely to churn. This may indicate dissatisfaction with product quality, product fit, or customer expectations.

**Business Action:** Review product quality issues and proactively engage customers with high return activity.

### Negative Support Ticket Rate

Customers with negative support experiences exhibit higher churn risk.

**Business Action:** Escalate unresolved issues and improve customer support response quality.

### Average Discount Percentage

Customers heavily dependent on promotions may be less loyal and more price-sensitive.

**Business Action:** Develop loyalty programs that increase retention beyond discount incentives.

### Campaign Engagement

Marketing interaction provides insight into customer interest and purchase intent.

**Business Action:** Use targeted campaigns to re-engage customers showing declining engagement.

### Cart Abandonment Activity

Repeated cart abandonment may indicate hesitation or declining purchase intent.

**Business Action:** Deploy cart recovery campaigns and personalized reminders.

### Purchase Frequency

Customers with fewer historical or recent purchases exhibit a significantly higher baseline risk of churn.

**Business Action:** Introduce automated re-engagement milestones, predictive restock reminders, or tiered loyalty incentives to increase transaction frequency.


## Limitations

* Customer behavior may change over time.
* Model performance may decline due to data drift.
* Correlation does not imply causation.
* Predictions are probabilistic rather than deterministic.

---

## Ethical Risks

Potential risks include:

* Unequal treatment of customer segments.
* Over-targeting specific groups.
* Reinforcing historical patterns present in training data.

Human oversight should remain part of customer retention decisions.

---

## Monitoring Requirements

The following metrics should be monitored regularly:

* Precision
* Recall
* F1 Score
* ROC-AUC
* Churn Rate
* Prediction Distribution

Retraining should be considered if performance degradation is observed.

---

## When the Model Should Not Be Used

The model should not be used:

* As the sole basis for customer treatment decisions.
* For legal, employment, or credit decisions.
* On populations significantly different from the training dataset.
* Without periodic monitoring and validation.
