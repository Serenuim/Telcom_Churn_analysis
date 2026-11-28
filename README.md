
<div align="center">

# 📊 Telco Customer Churn Analysis

**Exploratory Data Analysis | Python | Customer Retention**

![Python](https://img.shields.io/badge/Python-Analysis-blue?logo=python)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas)
![Status](https://img.shields.io/badge/Project-Completed-success)

</div>

---

## 📌 Project Overview

This project explores IBM's Telco Customer Churn dataset to identify customer characteristics associated with churn and understand which customer segments have higher churn rates.

The objective is to uncover useful retention insights through data cleaning, statistical analysis, visualisation, and business interpretation.

## 📂 Dataset

- **Source:** [IBM Telco Customer Churn Dataset – Kaggle](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)
- **Records:** 7,043 customers
- **Features:** 21 columns
- **Target Variable:** `Churn`

## 🛠️ Tools & Technologies

- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- SciPy

## 🔍 Analysis Performed

1. Customer retention and churn distribution.
2. Association analysis across 19 customer features using Point-Biserial Correlation and Cramér's V.
3. Identification of the six features with the strongest associations.
4. Category-level churn rate comparisons across the six features.
5. Business interpretation and retention insights.

---

## 📈 Visual Analysis

### 1. Feature Association With Customer Churn

Identifying which customer characteristics have the strongest associations with churn.

![Feature Association With Customer Churn](images/feature-association.png)

### 2. Churn Rate Across the Six Strongest Associated Features

Comparing the percentage of customers who churned across individual categories.

![Customer Churn Rate Comparison](images/churn-rate-comparison.png)

---

## 💡 Key Findings

The six strongest associated features were:

- Contract
- Tenure
- OnlineSecurity
- TechSupport
- InternetService
- PaymentMethod

The highest category-level churn rates were:

| Customer Category | Churn Rate |
|:---|---:|
| Month-to-month contracts | **42.7%** |
| Tenure of 12 months or less | **47.4%** |
| No online security | **41.8%** |
| No technical support | **41.6%** |
| Fiber optic internet | **41.9%** |
| Electronic check payments | **45.3%** |

## 📌 Business Conclusion

The analysis indicates that newer customers, customers on month-to-month contracts, fiber optic subscribers, and electronic-check users represent important segments for retention attention.

These insights can help the business identify customers with higher observed churn rates and develop more targeted retention strategies.

**Limitation:** The dataset does not contain customers' actual reasons for leaving. The findings demonstrate statistical associations, not causation.

---

## 📁 Repository Structure

```text
Telco-Customer-Churn/
│
├── notebooks/
│   └── telco_churn_analysis.ipynb
│
├── images/
│   ├── feature-association.png
│   └── churn-rate-comparison.png
│
└── README.md
```

---

<div align="center">

**Telco Customer Churn Analysis | Python Data Analytics Portfolio**

</div>
