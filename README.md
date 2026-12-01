# Bank Marketing: Logistic Regression

### Predicting Customer Term Deposit Subscriptions

**Author:** Dilnaz Asangali  
**University:** SDU University  
**Course:** SDS 307 — Modern Regression Analysis  
**Year:** 2026

---

## 1. Project Overview

This project applies logistic regression to predict whether
a bank customer will subscribe to a term deposit using
demographic, financial, and marketing campaign information.

The main objective is to evaluate model performance and
explore the challenges of binary classification with
imbalanced data.

## 2. Research Question

Can logistic regression predict whether a bank customer
will subscribe to a term deposit using demographic,
financial, and campaign information?

## 3. Dataset

- Source: UCI Bank Marketing Dataset
- Observations: 45,211
- Original variables: 17
- Selected predictors: 15
- Target variable: Term deposit subscription
- Download date: November 22, 2026

### Target Distribution

| Target Class | Count | Percentage |
|---|---:|---:|
| No subscription (0) | 39,922 | 88.3% |
| Subscription (1) | 5,289 | 11.7% |

The dataset is strongly imbalanced, making accuracy alone
an insufficient measure of model performance.

The duration variable was excluded to prevent information
leakage because it is only available after customer contact.

## 4. Methodology

- Data cleaning and preprocessing
- Binary target encoding
- Categorical variable encoding
- Stratified 70/30 train-test split
- Logistic regression
- Regularization analysis
- Classification threshold optimization
- Model performance evaluation

## 5. Mathematical Background

The logistic regression model is defined as:

$$
\log\left(\frac{p}{1-p}\right)
=\beta_0+\beta_1x_1+\cdots+\beta_kx_k
$$

The logistic function is:

$$
p=\frac{1}{1+e^{-z}}
$$

The odds ratio is:

$$
OR=e^{\beta_j}
$$

## 6. Key Results

| Metric | Standard Model | Adjusted Threshold |
|---|---:|---:|
| Classification Threshold | 0.50 | 0.20 |
| Accuracy | 89.45% | 87.37% |
| Recall | 18.21% | 43.67% |

## 7. Key Findings

- High accuracy does not necessarily indicate effective
  minority-class prediction.
- Threshold adjustment increased recall by 25.46
  percentage points.
- The adjusted model identified 404 additional actual
  subscribers.
- However, it also generated 686 additional false positives.
- The preferred threshold depends on the relative costs
  of false positives and false negatives.

## 8. Limitations

- Strong class imbalance.
- Potential limitations in generalizing historical
  marketing data to future customers.
- Logistic regression assumes a linear relationship
  between predictors and log-odds.
- Threshold selection depends on business objectives
  and misclassification costs.

## 9. Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn

## 10. Project Files

- [Full Project Report](report.pdf)
- [Python Source Code](analysis.py)
- [Original Dataset](https://archive.ics.uci.edu/dataset/222/bank+marketing)

## 11. Conclusion

This project demonstrates the importance of selecting
appropriate evaluation metrics for imbalanced classification
problems.

Adjusting the classification threshold improved subscriber
detection but increased false positives. Therefore, model
selection should consider both statistical performance
and practical business objectives.

---

Academic Data Science Project | 2026
