# 📊 Customer Churn – Exploratory Data Analysis (EDA)

## 🧠 Project Overview

This project focuses on performing **exploratory data analysis (EDA)** on a customer churn dataset.
The goal was to understand the structure of the data, identify key patterns, and uncover relationships between features and customer churn.

Rather than generating excessive visualizations, the analysis was focused on **extracting meaningful insights relevant for modeling and business decisions**.

---

## ⚙️ Analysis Scope

The analysis included:

* Data structure inspection
* Data cleaning and type correction
* Distribution analysis of key variables
* Feature engineering (binning)
* Relationship analysis between features and churn

---

## 🔍 Data Quality & Preparation

* Verified missing values
* Converted `TotalCharges` from object to numeric
* Identified a small number of missing values after conversion
* Confirmed overall data consistency

📌 Insight:

> The dataset was relatively clean and required minimal preprocessing.

---

## 📈 Distribution Analysis

### Monthly Charges

* Wide distribution of values
* Mean ≈ 64, standard deviation ≈ 30

📌 Insight:

> Customers are spread across low to high pricing tiers, indicating diverse pricing segments.

---

### Total Charges

* Strongly right-skewed distribution
* High variance (std ≈ mean)

📌 Insight:

> Total charges vary significantly depending on customer tenure and service usage.

---

## 🧩 Feature Engineering for Analysis

To better understand patterns, continuous variables were grouped:

* `MonthlyCharges` → quantile-based bins
* `TotalCharges` → quantile-based bins

This allowed comparison of churn rates across segments.

---

## 🔗 Relationship with Churn

### Monthly Charges vs Churn

* Lowest price group → lowest churn
* Mid-high price groups → highest churn

📌 Insight:

> Customers paying more are more likely to churn, especially in mid-to-high price segments.

---

### Total Charges vs Churn

* Lowest total charges → highest churn
* Highest total charges → lowest churn

📌 Insight:

> Customers with longer relationships (higher total spend) are less likely to churn.

---

### Tenure vs Churn

* Short tenure → very high churn
* Long tenure → very low churn

📌 Insight:

> Customer retention strongly increases over time.

---

## 📦 Key Business Insights

* New customers are the most vulnerable to churn
* High monthly pricing increases churn risk
* Long-term contracts and customer tenure reduce churn significantly
* Customer lifecycle stage is a critical factor

---

## 📊 Visualization Techniques Used

* Histograms (distribution analysis)
* Box plots (outlier and spread analysis)
* Grouped churn comparisons (binning)

---

## 🧠 Key Takeaways

* EDA revealed strong relationships between tenure, pricing, and churn
* Feature binning helped uncover non-linear patterns
* The dataset is well-structured and suitable for predictive modeling

---

## 🚀 Next Step

The insights from this analysis were used to guide the development of a machine learning model for churn prediction.

---

## 🛠️ Tools & Libraries

* Python
* Pandas
* NumPy
* Matplotlib / Seaborn / Plotly

---

