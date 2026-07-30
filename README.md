# Customer Churn Model Optimization

## Participant Details

**Name:** Gifton Shibu  
**MUID:** giftonshibu@mulearn

---

# Business Objective

Customer churn is one of the major challenges faced by subscription-based businesses. The objective of this project is to develop a machine learning model that accurately predicts whether a customer is likely to churn. The project also focuses on optimizing the baseline model using hyperparameter tuning and comparing the performance of the optimized model with the baseline model.

---

# Dataset Overview

The dataset contains customer demographic information, subscription details, service usage, and customer interaction history.

**Dataset Features**

- CustomerID
- Age
- Gender
- Tenure
- Usage Frequency
- Support Calls
- Payment Delay
- Subscription Type
- Contract Length
- Total Spend
- Last Interaction
- Churn (Target Variable)

**Target Variable**

- **Churn**
  - 0 → Customer Retained
  - 1 → Customer Churned

---

# Data Preprocessing

The following preprocessing steps were performed before model training:

- Loaded the dataset using Pandas
- Checked dataset dimensions and feature information
- Removed the **CustomerID** column as it is not useful for prediction
- Checked and handled missing values
- Removed duplicate records
- Encoded categorical variables using **LabelEncoder**
- Split the dataset into training and testing sets using an 80:20 ratio

---

# Baseline Model

The baseline model was developed using the **Random Forest Classifier** with default parameters.

### Baseline Performance

| Metric | Score |
|---------|-------:|
| Accuracy | **0.9995** |
| Precision | **0.9998** |
| Recall | **0.9990** |
| F1 Score | **0.9994** |

---

# Model Optimization

To improve the model, **GridSearchCV** was used for hyperparameter tuning.

### Hyperparameters Tuned

- Number of Trees (`n_estimators`)
- Maximum Tree Depth (`max_depth`)
- Minimum Samples Split (`min_samples_split`)
- Minimum Samples Leaf (`min_samples_leaf`)

### Best Parameters

```python
{
    'max_depth': None,
    'min_samples_leaf': 1,
    'min_samples_split': 5,
    'n_estimators': 200
}
```

---

# Optimized Model Performance

| Metric | Score |
|---------|-------:|
| Accuracy | **0.9995** |
| Precision | **0.9995** |
| Recall | **0.9993** |
| F1 Score | **0.9994** |

---

# Baseline vs Optimized Model

| Metric | Baseline | Optimized |
|---------|----------:|----------:|
| Accuracy | 0.999456 | 0.999456 |
| Precision | 0.999835 | 0.999507 |
| Recall | 0.999013 | 0.999342 |
| F1 Score | 0.999424 | 0.999424 |

### Comparison Summary

- Accuracy remained unchanged after optimization.
- Recall improved slightly.
- Precision decreased slightly.
- F1 Score remained the same.
- The baseline Random Forest model was already highly effective, resulting in only marginal improvements after hyperparameter tuning.

---

# Feature Importance

The optimized Random Forest model identified the following important features contributing to customer churn prediction:

1. Payment Delay
2. Support Calls
3. Tenure
4. Usage Frequency
5. Gender
6. Contract Length
7. Total Spend
8. Age
9. Last Interaction
10. Subscription Type

---

# Key Observations

- **Payment Delay** is the strongest indicator of customer churn.
- Customers making frequent **Support Calls** are more likely to churn.
- Longer **Tenure** generally indicates better customer retention.
- Lower **Usage Frequency** is associated with higher churn risk.
- Customer demographics have less influence than customer behavior and service-related features.

---

# Business Recommendations

- Monitor customers with frequent payment delays and provide timely payment reminders.
- Improve customer support quality to reduce repeated support requests.
- Increase customer engagement through personalized offers and loyalty programs.
- Identify low-usage customers and encourage platform usage with targeted campaigns.
- Develop early-warning systems to proactively retain customers at risk of churning.

---

# Conclusion

A Random Forest Classifier was successfully developed for customer churn prediction. The baseline model achieved excellent performance, with an accuracy of **99.95%**. Hyperparameter tuning using **GridSearchCV** identified the optimal model configuration. Although optimization resulted in only minor improvements, it validated that the baseline model was already highly effective for this dataset. Feature importance analysis revealed that payment behavior, customer support interactions, and customer tenure are the primary factors influencing churn.

---


