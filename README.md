# Bakery Sales Analysis

## Project Overview
This project analyzes bakery sales transaction data to understand product performance, sales trends, and customer purchasing patterns. The goal is to transform raw, messy transactional data into clean, reliable insights that can support operational and inventory decisions.

Although the dataset is from a retail context, the analysis closely mirrors real-world claims and billing data work, where data accuracy, validation, and exception handling are critical.

---

## Dataset
- Source: Kaggle – Bakery Sales Dataset
- Data type: Transaction-level sales records
- Key fields include date, time, product name, and quantity sold

The raw dataset required preprocessing due to inconsistent formatting, missing values, and unstructured product entries.

---

## Objectives
- Clean and validate raw sales data
- Identify top-selling and low-performing products
- Analyze sales trends by time and day
- Generate actionable insights for operational decision-making

---

## Tools & Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Jupyter Notebook
- Excel (for quick validation checks)

---

## Data Cleaning & Preparation
- Removed duplicate and invalid records
- Standardized product names and grouped similar items
- Converted date and time fields into datetime format
- Created derived features such as day of week and month
- Validated totals and checked for anomalies

---

## Analysis Performed
- Exploratory Data Analysis (EDA)
- Product-level sales and volume analysis
- Time-based analysis to identify peak sales hours
- Trend analysis across weekdays and months
- Exception identification and data consistency checks

---

## Key Insights
- A small subset of products contributed to the majority of sales volume
- Sales peaked during specific hours and weekdays
- Several products consistently underperformed and may require review
- Clear patterns emerged that could inform staffing and inventory planning

---

## Project Structure
