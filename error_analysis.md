# Error Analysis

## Overview

The final Logistic Regression model was evaluated using a decision threshold of 0.40.

Confusion Matrix Results:

| Outcome        | Count |
| -------------- | ----- |
| True Negative  | 126   |
| False Positive | 42    |
| False Negative | 21    |
| True Positive  | 147   |

The selected threshold prioritizes recall to minimize missed churners.

---

## False Positive Analysis

### Definition

Customers predicted to churn who ultimately did not churn.

### Count

42 customers

### Business Impact

False positives may receive unnecessary retention offers or outreach.

Potential consequences:

* Increased marketing costs
* Discount expenses
* Additional customer contact

However, the business impact is generally lower than losing a customer.

### Possible Causes

* Temporary inactivity
* Reduced short-term engagement
* High historical return rates
* Previous support interactions resembling churn behavior

---

## False Negative Analysis

### Definition

Customers predicted to stay who ultimately churned.

### Count

21 customers

### Business Impact

False negatives are more costly because the business loses an opportunity to intervene before customer loss.

Potential consequences:

* Lost revenue
* Reduced customer lifetime value
* Missed retention opportunities

### Possible Causes

* Sudden customer behavior changes
* External factors not captured in available features
* Churn drivers not represented in the dataset

---

## Error Examples

The file:

```text
outputs/error_examples.csv
```

contains ten specific customer examples:

* Five False Positive cases
* Five False Negative cases

Each example includes:

* Customer ID
* Actual Outcome
* Predicted Outcome
* Churn Probability
* Recency
* Frequency
* Monetary Value
* Return Rate
* Session Activity

---

## Business Interpretation

The selected threshold of 0.40 intentionally prioritizes recall.

The model correctly identifies:

147 churning customers

while missing only:

21 churning customers

The business accepts a moderate number of false positives in exchange for improved churn detection.

This tradeoff is appropriate because losing a customer is typically more expensive than offering a retention incentive.

---

## Recommended Retention Actions

For customers identified as high-risk:

* Personalized retention campaigns
* Loyalty rewards
* Targeted discount offers
* Customer success outreach
* Re-engagement email campaigns

These interventions should be monitored and evaluated to determine retention effectiveness.

---

## Specific Customer Error Examples

### False Positive Examples

#### Customer CUST00043

* Actual Outcome: Stayed
* Predicted Outcome: Churn
* Probability: 0.400

Interpretation:

The customer had only one purchase in the last 180 days and very limited engagement activity (3 sessions and no campaign interactions). These characteristics closely resemble churn behavior, which explains why the model classified the customer as high risk. However, the customer remained active, suggesting a naturally low-frequency purchasing pattern.

---

#### Customer CUST00044

* Actual Outcome: Stayed
* Predicted Outcome: Churn
* Probability: 0.446

Interpretation:

This customer had only one historical purchase and a recency value of 72 days. Although website activity was moderate, the limited transaction history likely increased churn probability. The customer ultimately remained active, indicating that infrequent buyers are not always churn risks.

---

#### Customer CUST00109

* Actual Outcome: Stayed
* Predicted Outcome: Churn
* Probability: 0.550

Interpretation:

The customer had strong historical spending (₹1622.28) but extremely low recent engagement, including only one session and four product views in the previous 30 days. The model interpreted the sudden drop in activity as churn risk, but the customer did not churn.

---

#### Customer CUST00248

* Actual Outcome: Stayed
* Predicted Outcome: Churn
* Probability: 0.492

Interpretation:

The customer had three purchases historically but only two recent sessions and seven product views. The model likely reacted to declining engagement despite acceptable purchase history. This customer may represent a shopper with a naturally longer purchase cycle.

---

#### Customer CUST00335

* Actual Outcome: Stayed
* Predicted Outcome: Churn
* Probability: 0.748

Interpretation:

This was the strongest false positive. The customer had very high recency (148 days) and only two purchases in the previous 180 days. These are classic churn indicators, yet the customer remained active. This suggests some customers can re-engage even after extended inactivity.

---

### False Negative Examples

#### Customer CUST00088

* Actual Outcome: Churned
* Predicted Outcome: Stayed
* Probability: 0.278

Interpretation:

The customer showed relatively healthy engagement, including nine sessions, twenty-nine product views, and recent activity. Because the observed behavior appeared normal, the model underestimated churn risk. The eventual churn may have been influenced by factors not present in the dataset.

---

#### Customer CUST00184

* Actual Outcome: Churned
* Predicted Outcome: Stayed
* Probability: 0.087

Interpretation:

This customer appeared highly valuable, with three purchases and ₹2456.91 in spending. Recency was only 14 days, indicating recent activity. Based on historical behavior, the customer looked very loyal, making this a difficult churn case for the model to identify.

---

#### Customer CUST00247

* Actual Outcome: Churned
* Predicted Outcome: Stayed
* Probability: 0.262

Interpretation:

The customer displayed moderate engagement and active campaign interaction. The model interpreted these signals as positive retention indicators. However, the customer churned despite ongoing engagement, highlighting the challenge of predicting sudden behavioral changes.

---

#### Customer CUST00568

* Actual Outcome: Churned
* Predicted Outcome: Stayed
* Probability: 0.368

Interpretation:

This customer was very close to the selected threshold of 0.40. With one purchase, moderate engagement, and recent activity, the model classified the customer as retained. A slightly lower threshold would have correctly identified this customer as churn risk.

---

#### Customer CUST00592

* Actual Outcome: Churned
* Predicted Outcome: Stayed
* Probability: 0.221

Interpretation:

The customer showed extremely recent activity (recency of only 20 days and last visit one day ago). These signals strongly suggested retention. Despite this, the customer churned, indicating that some churn events are driven by factors not captured in transactional and engagement data.

---

## Key Findings

Analysis of the error cases suggests two major patterns:

1. False positives are commonly associated with customers who exhibit temporary inactivity or naturally infrequent purchasing behavior.

2. False negatives are often associated with customers who appear engaged and valuable but subsequently churn due to factors not represented in the available dataset.

The selected threshold of 0.40 intentionally prioritizes recall and reduces missed churners. This business tradeoff is appropriate because the cost of losing a customer is generally greater than the cost of providing a retention offer to a customer who would have remained active.




## Conclusion

The model demonstrates strong churn detection capability while maintaining a reasonable balance between precision and recall.

The chosen threshold aligns with the business objective of maximizing customer retention while controlling outreach costs.
