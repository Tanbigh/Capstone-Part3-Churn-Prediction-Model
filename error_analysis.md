# Error Analysis

## Overview

The final Random Forest model achieved:

* Accuracy: 82.14%
* Precision: 79.03%
* Recall: 87.50%
* F1 Score: 83.05%
* ROC-AUC: 88.23%

A threshold of 0.40 was selected to prioritize recall because missing a potential churner is more costly than contacting a customer who ultimately stays.

---

# False Positive Analysis

False positives are customers predicted as churn risks who actually did not churn.

## Customer Examples

| Customer ID |
| ----------- |
| CUST00044   |
| CUST00109   |
| CUST00335   |
| CUST00437   |
| CUST00491   |

### Interpretation

These customers likely exhibited behaviors commonly associated with churn, such as:

* High recency (long time since purchase)
* Low recent engagement
* Increased support activity
* Reduced campaign interaction

However, they eventually remained active customers.

### Business Risk

* Unnecessary retention incentives
* Additional marketing cost
* Potential reduction in campaign ROI

### Business Perspective

False positives are generally acceptable because the cost of offering a retention intervention is lower than losing a valuable customer.

---

# False Negative Analysis

False negatives are customers who churned but were predicted as non-churners.

## Customer Examples

| Customer ID |
| ----------- |
| CUST00184   |
| CUST00247   |
| CUST00414   |
| CUST00438   |
| CUST00592   |

### Interpretation

These customers appeared relatively healthy based on historical features but still churned.

Possible reasons include:

* Sudden behavior changes after snapshot date
* Competitive offers from other brands
* Personal preference changes
* External factors not captured in the dataset

### Business Risk

False negatives are more expensive than false positives because:

* No retention action is triggered
* Customer revenue is lost
* Future customer lifetime value is lost

---

# Key Findings

1. The model captures most churners successfully due to high recall (87.5%).
2. False positives create manageable marketing costs.
3. False negatives remain the primary business concern.
4. Combining model predictions with business rules and customer-support signals can further reduce missed churners.

---

# Recommendations

* Continue using a recall-focused threshold.
* Monitor false negatives closely.
* Periodically retrain the model using fresh customer behavior data.
* Use model predictions together with retention-team review for high-value customers.
* Track campaign outcomes to improve future threshold selection.
