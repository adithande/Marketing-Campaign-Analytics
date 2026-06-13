# Marketing Campaign Analytics & Conversion Prediction

## Project Overview

Marketing campaigns are a critical tool for increasing customer engagement, conversions, and revenue. However, not every customer responds to marketing efforts.

This project analyzes customer behavior, campaign performance, and purchasing patterns to identify factors that influence campaign success and predict whether a customer will convert.

The project combines:

- Marketing Analytics
- Customer Segmentation
- Conversion Analysis
- Machine Learning
- Business Recommendations

---

## Business Problem

Companies spend millions on:

- Email Campaigns
- Loyalty Programs
- Personalized Offers
- Discounts & Coupons
- Digital Marketing

The challenge is:

> Which customers are most likely to respond to marketing campaigns?

By predicting customer conversion, businesses can:

- Improve marketing ROI
- Reduce campaign costs
- Increase customer engagement
- Personalize promotions
- Maximize revenue

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-Learn
- Logistic Regression
- Random Forest Classifier
- Jupyter Notebook

---

# Project Workflow

Customer Data

↓

Data Cleaning

↓

Feature Engineering

↓

Marketing KPI Analysis

↓

Customer Behavior Analysis

↓

Conversion Analysis

↓

Machine Learning

↓

Business Recommendations

---


## Conversion Rate

| Status | Customers |
|----------|----------:|
| Converted | 609 |
| Not Converted | 1631 |

### Conversion Rate

```text
27.2%
```

---

## Education Analysis

| Education | Conversion Rate |
|----------|----------:|
| Basic | 12.96% |
| 2n Cycle | 22.66% |
| Graduation | 26.44% |
| Master | 27.03% |
| PhD | 32.51% |

### Insight

Customers with higher education levels are more likely to respond to marketing campaigns.

---

## Marital Status Analysis

| Marital Status | Conversion Rate |
|----------|----------:|
| Married | 25.11% |
| Together | 25.00% |
| Single | 30.83% |
| Divorced | 29.74% |
| Widow | 35.06% |

### Insight

Single and widow customers showed higher conversion rates than married customers.

---

# Customer Behavior Analysis

## Average Customer Metrics

| Metric | Non-Converted | Converted |
|----------|----------:|----------:|
| Income | 48,677 | 61,755 |
| Age | 56.94 | 57.82 |
| Total Spend | 460 | 998 |
| Total Purchases | 11.34 | 15.81 |

### Insights

- Converted customers earn significantly more income.
- Converted customers spend over 2x more.
- Converted customers purchase more frequently.
- Age has minimal impact on conversion.

---

## Channel Analysis

| Channel | Non-Converted | Converted |
|----------|----------:|----------:|
| Web Purchases | 3.71 | 5.07 |
| Catalog Purchases | 2.12 | 4.13 |
| Store Purchases | 5.50 | 6.60 |

### Insights

Converted customers are more active across all purchasing channels.

The largest difference was observed in catalog purchases, indicating that highly engaged customers are more likely to respond to campaigns.

---

# Machine Learning Models

## Features Used

- Income
- Age
- Children
- TotalSpend
- TotalPurchases
- NumWebVisitsMonth
- Recency

### Target Variable

```text
Converted
```

---

# Logistic Regression Results

| Metric | Value |
|----------|----------:|
| Accuracy | 77.9% |
| ROC AUC | 80.3% |

### Observation

Logistic Regression provided a strong baseline model for campaign conversion prediction.

---

# Random Forest Classifier

A Random Forest model was trained to improve prediction performance.

---

## Random Forest Results

| Metric | Value |
|----------|----------:|
| Accuracy | 80.2% |
| ROC AUC | 81.7% |
| Precision | 70% |
| Recall | 48% |
| F1 Score | 57% |

### Confusion Matrix

```text
[[298 25]
 [63 58]]
```

---

# Feature Importance Analysis

| Rank | Feature | Importance |
|----------|----------|----------:|
| 1 | TotalSpend | 24.6% |
| 2 | Income | 21.2% |
| 3 | Recency | 15.6% |
| 4 | Age | 13.0% |
| 5 | TotalPurchases | 11.7% |
| 6 | NumWebVisitsMonth | 9.6% |
| 7 | Children | 4.4% |

---

# Key Business Insights

## High Spending Customers Convert More

Customers with higher spending levels are significantly more likely to respond to campaigns.

### Recommendation

Create:

- VIP Loyalty Programs
- Premium Rewards
- Personalized Promotions

---

## Income Drives Conversion

Higher-income customers show stronger campaign engagement.

### Recommendation

Segment customers by income and tailor campaigns accordingly.

---

## Recency is Important

Recently active customers are more likely to convert.

### Recommendation

Focus campaigns on customers active within the last 30–60 days.

---

## Website Engagement Matters

Customers who visit frequently are more likely to respond.

### Recommendation

Use retargeting campaigns for active website visitors.

---

# Business Applications

This solution can be applied to:

- Email Marketing Campaigns
- Loyalty Programs
- Customer Retention
- Personalized Offers
- Digital Marketing Optimization
- Campaign ROI Improvement

Industries:

- Retail
- E-Commerce
- Food Delivery
- Subscription Businesses
- Banking & Financial Services

---

# Visualizations

Add screenshots to the assets folder and reference them here:

```text
assets/
├── conversion_rate.png
├── education_conversion.png
├── marital_status_conversion.png
├── feature_importance.png
└── confusion_matrix.png
```

Example:

```markdown
![Feature Importance](assets/feature_importance.png)
```

---

# Future Improvements

Potential enhancements include:

- XGBoost Classifier
- LightGBM
- Hyperparameter Tuning
- SHAP Explainability
- Customer Lifetime Value Prediction
- Campaign ROI Prediction
- Uplift Modeling
- Marketing Mix Modeling

---

# Key Learnings

Through this project I learned:

- Marketing Analytics
- Customer Behavior Analysis
- Campaign Performance Measurement
- Conversion Prediction
- Feature Engineering
- Logistic Regression
- Random Forest Classification
- Business Recommendation Generation
- Marketing Data Science

---

## Author

**Aditya Hande**

Machine Learning & Data Science Portfolio Project