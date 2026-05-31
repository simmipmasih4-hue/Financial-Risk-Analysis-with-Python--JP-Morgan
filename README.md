# 📊 Banking Transaction Analysis & Customer Segmentation

## 📌 Overview

This project focuses on analyzing banking transaction data to understand customer behavior, identify financial risks, and generate data-driven insights. The analysis is performed using Python, covering data cleaning, exploratory data analysis (EDA), customer segmentation, risk identification, and hypothesis testing.

---

## 🎯 Objectives

* Analyze transaction patterns (credit vs debit trends)
* Segment customers based on activity, balance, and transaction volume
* Identify financially risky accounts
* Detect anomalies in transaction data
* Perform statistical testing to validate insights

---

## 🛠️ Tools & Technologies

* Python (Pandas, NumPy)
* Matplotlib (Visualization)
* SciPy (Statistical Analysis)
* Jupyter Notebook

---

## 🔹 Task Breakdown

### ✅ Task 1: Data Cleaning & Formatting

* Removed special characters from financial fields
* Converted columns to numeric and datetime formats
* Handled missing values

---

### 📈 Task 2: Transactional Analysis

* Monthly and yearly summaries of credit and debit transactions
* Net transaction flow analysis
* Identified top and low-performing accounts

---

### 👥 Task 3: Customer Segmentation

* Segmented customers into High, Medium, and Low activity levels
* Classified customers based on:

  * Transaction frequency
  * Average balance
  * Transaction volume
* Created customer profiles:

  * High net inflow accounts
  * High-frequency low-balance accounts
  * Low / near-zero balance accounts

---

### ⚠️ Task 4: Financial Risk Identification

* Detected:

  * Large withdrawals
  * Overdraft accounts
  * Balance volatility using IQR
* Identified anomalies using:

  * IQR method
  * Z-score method
* Flagged suspicious accounts

---

### 📊 Task 5: Visualization

* Credit vs Debit trends
* Customer activity distribution
* Customer segmentation charts
* Transaction distribution & outlier detection
* Volatility analysis

---

### 🧠 Task 6: Hypothesis Testing

* Compared high vs low transaction volume accounts using Z-test
* Tested segmentation effectiveness
* Found:

  * No significant difference in balance based on transaction volume
  * Significant difference between high-value and low-value customers

---

## 🔍 Key Insights

* Majority of customers fall under the medium-value segment
* Debit transactions exceed credits, indicating higher spending behavior
* High-value customers are few but financially significant
* Some accounts exhibit high-risk behavior due to volatility and large withdrawals
* Customer segmentation effectively differentiates financial strength

---

## 💡 Recommendations

* Focus on retaining high-value customers
* Monitor high-risk accounts regularly
* Improve engagement strategies for low-activity customers
* Use anomaly detection for fraud prevention

---

## 🚀 Conclusion

This project demonstrates how data analytics can be applied in the financial domain to understand customer behavior, detect risks, and support strategic decision-making.

---

## 🙌 Acknowledgment

This project was completed as part of a data analytics assignment to apply real-world analytical techniques on financial data.

---
