# Customer Behavior Analysis using RFM Segmentation

An end-to-end customer analytics project focused on understanding purchasing behavior, identifying customer segments, analyzing churn risk, and generating actionable business insights through Exploratory Data Analysis (EDA) and RFM (Recency, Frequency, Monetary) segmentation.

## Project Overview

This project analyzes customer transaction data to uncover purchasing patterns, customer engagement levels, and retention trends. Using RFM analysis, customers are segmented into meaningful groups such as Champion, Regular, and At-Risk customers, enabling businesses to design targeted marketing and retention strategies.

The analysis was performed on a dataset containing 250,000 customer transaction records and includes data cleaning, feature engineering, visualization, customer segmentation, and business recommendations.

## Tech Stack & Libraries

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Google Colab / Jupyter Notebook

---

## Workflow & Methodology

### 1. Data Cleaning

* Checked missing values using `isnull().sum()`
* Filled missing values in the `Returns` column using `fillna(0)`
* Verified duplicate records using `duplicated().sum()`
* Converted transaction dates into datetime format

### 2. Feature Engineering

Created additional time-based features:

* Month
* Year
* Day Name

These features were used to analyze seasonal and temporal purchasing trends.

### 3. Exploratory Data Analysis (EDA)

Performed comprehensive analysis using:

* Product Category Distribution
* Payment Method Analysis
* Purchase Amount Distribution
* Monthly Sales Trends
* Revenue by Product Category
* Churn Distribution
* Correlation Heatmaps

### 4. RFM Customer Segmentation

Customer behavior was analyzed using three key metrics:

* **Recency (R):** Days since the customer's last purchase
* **Frequency (F):** Number of purchases made
* **Monetary (M):** Total amount spent by the customer

Based on these metrics, customers were segmented into:

| Segment  | Description                                                                       |
| -------- | --------------------------------------------------------------------------------- |
| Champion | Highly engaged customers with recent purchases, high frequency, and high spending |
| Regular  | Moderately active customers with average purchasing behavior                      |
| At Risk  | Customers who have not purchased recently and show signs of churn                 |

---

## Key Insights

* Champion customers contribute the highest revenue.
* Regular customers form the largest customer segment.
* At-Risk customers require immediate retention efforts.
* Certain product categories generate significantly higher revenue than others.
* Customer churn can be reduced through targeted engagement strategies.

---

## Business Recommendations

1. Implement loyalty rewards for Champion customers.
2. Launch personalized campaigns for At-Risk customers.
3. Improve customer retention through engagement programs.
4. Promote top-performing product categories.
5. Use customer purchase behavior to provide personalized recommendations.

---

## Conclusion

This project demonstrates how customer transaction data can be transformed into actionable business insights through data cleaning, visualization, and RFM segmentation. The findings help identify valuable customers, understand purchasing behavior, and support data-driven decisions to improve customer engagement, retention, and overall business performance.
