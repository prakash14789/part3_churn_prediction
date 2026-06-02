# Customer Churn Prediction Model

## Project Overview

This project develops a machine learning model that predicts whether a customer will churn within the next 60 days.

The goal is to help the business proactively identify at-risk customers and take retention actions before customer loss occurs.

The project includes:

* Data preparation
* Leakage prevention
* Multiple model training
* Model comparison
* Threshold selection
* Feature importance analysis
* Error analysis
* Model card documentation

---

# Dataset

The dataset package provided for the assignment contains:

* customers.csv
* orders.csv
* support_tickets.csv
* web_events_snapshot.csv
* intervention_history.csv
* churn_labels.csv
* rfm_modeling_snapshot.csv

This project uses:

`rfm_modeling_snapshot.csv`

as the primary modeling dataset.

---

# Leakage Prevention

A key requirement of this assignment is preventing target leakage.

The provided modeling snapshot contains customer features calculated at the customer snapshot date.

The following columns were excluded from model training:

* customer_id
* snapshot_date
* split
* churn_next_60d

The target variable `churn_next_60d` was used only as the prediction target and was never used as a model feature.

No information from the future churn window was used during model training.

---

# Train / Validation / Test Split

The predefined split supplied in the dataset was used.

| Split      | Purpose                               |
| ---------- | ------------------------------------- |
| Train      | Model training                        |
| Validation | Model comparison and threshold tuning |
| Test       | Final evaluation                      |

This approach prevents data leakage between datasets.

---

# Models Evaluated

## Baseline Model

* Logistic Regression

## Stronger Models

* Random Forest
* XGBoost

---

# Model Comparison

| Model               | Accuracy | Precision | Recall | F1     | ROC-AUC |
| ------------------- | -------- | --------- | ------ | ------ | ------- |
| Logistic Regression | 0.8214   | 0.8085    | 0.7755 | 0.7917 | 0.8820  |
| Random Forest       | 0.7976   | 0.7970    | 0.7211 | 0.7571 | 0.8788  |
| XGBoost             | 0.7946   | 0.7671    | 0.7619 | 0.7645 | 0.8777  |

Logistic Regression achieved the strongest validation performance and was selected as the final model.

---

# Threshold Selection

Several decision thresholds were evaluated.

| Threshold | Precision | Recall | F1    |
| --------- | --------- | ------ | ----- |
| 0.30      | 0.681     | 0.884  | 0.769 |
| 0.40      | 0.769     | 0.837  | 0.801 |
| 0.50      | 0.809     | 0.776  | 0.792 |
| 0.60      | 0.831     | 0.667  | 0.740 |
| 0.70      | 0.900     | 0.612  | 0.729 |

Final Threshold:

**0.40**

Business rationale:

Missing a customer who will churn is generally more costly than contacting a customer who would not have churned. Therefore, recall was prioritized during threshold selection.

---

# Final Test Performance

| Metric    | Value  |
| --------- | ------ |
| Accuracy  | 0.8125 |
| Precision | 0.7778 |
| Recall    | 0.8750 |
| F1 Score  | 0.8235 |
| ROC-AUC   | 0.8857 |

Confusion Matrix:

* True Negative = 126
* False Positive = 42
* False Negative = 21
* True Positive = 147

---

## Feature Importance and Interpretability

One advantage of the selected Logistic Regression model is its interpretability.

The model coefficients were analyzed to identify the strongest predictors of customer churn.

Top churn drivers included:

| Feature                     | Business Interpretation                                             |
| --------------------------- | ------------------------------------------------------------------- |
| Return Rate                 | Customers frequently returning products are more likely to churn.   |
| Negative Ticket Rate        | Poor support experiences increase churn risk.                       |
| Average Discount Percentage | Customers who purchase mainly during promotions may be less loyal.  |
| Campaign Click Activity     | Marketing engagement provides a signal of customer intent.          |
| Cart Abandonment Activity   | Repeated cart abandonment may indicate reduced purchase commitment. |
| Purchase Frequency          | Customers with fewer purchases are generally at higher churn risk.  |

A visualization of the most important model features is available in:

```text
charts/top_features.png
```

These findings can be used to guide retention campaigns and customer engagement strategies.


# Key Churn Drivers

The most important predictors identified by the final model include:

* Return Rate
* Negative Support Ticket Rate
* Average Discount Percentage
* Campaign Engagement
* Cart Abandonment Activity
* Purchase Frequency

These factors can help the business design more targeted retention programs.

---

# Repository Structure

```text
part3_churn_prediction/
│
├── charts/
├── data/
├── models/
├── outputs/
│
├── churn_model.ipynb
├── model.pkl
├── metrics.json
├── README.md
├── model_card.md
├── error_analysis.md
└── requirements.txt
```

---

# Reproducing the Project

## Step 1: Clone Repository

```bash
git clone <repository-url>
cd part3_churn_prediction
```

---

## Step 2: Create Virtual Environment

### Windows

```bash
python -m venv venv
venv\Scripts\activate
```

### Linux / macOS

```bash
python -m venv venv
source venv/bin/activate
```

---

## Step 3: Install Dependencies

```bash
pip install -r requirements.txt
```

---

## Step 4: Launch Notebook

```bash
jupyter notebook
```

Open:

```text
churn_model.ipynb
```

Run all cells from top to bottom.

---

# Loading the Saved Model

The final trained model is stored as:

```text
model.pkl
```

Load the model:

```python
import joblib

model = joblib.load("model.pkl")
```

---
## metrics.json Structure

The repository includes a `metrics.json` file containing the final evaluation metrics and confusion matrix values.

Example structure:

```json
{
    "accuracy": 0.8125,
    "precision": 0.7778,
    "recall": 0.8750,
    "f1_score": 0.8235,
    "roc_auc": 0.8857,
    "threshold": 0.40,
    "true_negative": 126,
    "false_positive": 42,
    "false_negative": 21,
    "true_positive": 147
}
```

This file allows evaluators to quickly verify the final model performance without rerunning the notebook.


# Example Prediction

```python
import pandas as pd
import joblib

model = joblib.load("model.pkl")

data = pd.read_csv(
    "data/raw/rfm_modeling_snapshot.csv"
)

X = data.drop(
    columns=[
        "customer_id",
        "snapshot_date",
        "split",
        "churn_next_60d"
    ]
)

predictions = model.predict(X)

print(predictions[:5])
```

---

# Generated Outputs

## Charts

* churn_distribution.png
* roc_curve_comparison.png
* precision_recall_curve_comparison.png
* confusion_matrix.png
* top_features.png

## Output Files

* model_comparison.csv
* threshold_analysis.csv
* feature_importance.csv
* error_examples.csv

## Saved Model

* model.pkl

## Metrics

* metrics.json
