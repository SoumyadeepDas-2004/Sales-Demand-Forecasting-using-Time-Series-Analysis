# 📊 Sales Demand Forecasting using Time-Series Analysis

## 📌 Project Overview
This project focuses on forecasting future retail sales using historical sales data.
Time-series analysis techniques are applied to identify **trend and seasonality**, followed by building forecasting models to support **business demand planning and decision-making**.

---

## 🎯 Problem Statement
Retail businesses need accurate demand forecasts to manage inventory, production, and supply chain operations.
The objective of this project is to **predict future sales** using past time-ordered sales data.

---

## 📂 Dataset
- **Name:** Superstore Sales Dataset
- **Source:** Kaggle
- **Type:** Retail transaction data

### Relevant Columns Used
- `Order Date` – Date of the order (time variable)
- `Sales` – Sales amount (target variable)

Daily sales data was aggregated into **monthly sales** to better capture long-term trends and seasonal patterns.

---

## 🛠️ Tools and Technologies
- Python
- Pandas, NumPy
- Matplotlib, Seaborn
- Statsmodels (ARIMA)
- Prophet
- Scikit-learn (MAE, RMSE)

---

## 🔄 Steps Performed (Project Workflow)

### Step 1: Data Loading
- Loaded the Superstore sales dataset using Pandas
- Inspected data structure and data types

---

### Step 2: Data Preprocessing
- Converted `Order Date` column to datetime format
- Sorted data chronologically
- Selected only relevant columns (`Order Date`, `Sales`)
- Set date column as index

---

### Step 3: Time-Series Aggregation
- Aggregated daily sales into **monthly total sales**
- Created a clean time-series suitable for forecasting models

---

### Step 4: Exploratory Time-Series Analysis
- Visualized monthly sales using line plots
- Applied rolling average to smooth the trend
- Identified overall growth and seasonal patterns

---

### Step 5: Trend and Seasonality Decomposition
- Decomposed the time series into:
  - Trend
  - Seasonality
  - Residual (noise)
- Gained insight into underlying sales behavior

---

### Step 6: Train–Test Split
- Split the time series into training (80%) and testing (20%) sets
- Used **time-based split** to avoid data leakage

---

### Step 7: ARIMA Model (Baseline)
- Built ARIMA model as a baseline statistical forecasting approach
- Generated forecasts on test data
- Evaluated performance using MAE and RMSE

---

### Step 8: Prophet Model
- Prepared data in Prophet-required format (`ds`, `y`)
- Trained Prophet model to automatically capture trend and seasonality
- Generated future sales forecasts

---

### Step 9: Model Evaluation
- Evaluated ARIMA and Prophet forecasts using:
  - Mean Absolute Error (MAE)
  - Root Mean Squared Error (RMSE)
- Compared baseline and advanced model performance

---

### Step 10: Visualization of Forecasts
- Plotted actual vs predicted sales
- Visualized future sales forecasts
- Interpreted results from a business perspective

---

## 📈 Results and Insights
- Monthly sales show a clear upward trend over time
- Strong seasonal patterns are present in retail sales
- ARIMA provided a baseline forecast
- Prophet handled seasonality more effectively
- Forecasts can help businesses plan inventory and demand

