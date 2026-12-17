**#FreshMart Retail – Product Demand Forecasting & Inventory Optimization**

An end-to-end Data Analytics and Machine Learning project that transforms retail sales data into demand forecasts and inventory planning insights.

**Project Overview**

Retail businesses need to balance product availability with inventory costs. This project focuses on analyzing historical sales, predicting future product demand, and identifying potential stock shortages to support better replenishment decisions.

Business Objective: Predict product demand for the next seven days across multiple stores and identify how much additional stock may be required.

**Dataset Information**

* Dataset Type: Synthetically generated retail data
* Total Records: 20,000
* Time Period: January 2024 – February 2025
* Stores: 5
* Products: 10
* Product Categories: 5

The dataset simulates realistic retail scenarios and includes sales, pricing, discounts, promotions, Indian holidays, temperature, stock availability, replenishment, and stockout indicators.

**Project Workflow**

**1. Data Cleaning & Exploratory Data Analysis**

* Checked missing values, duplicates, and data consistency.
* Analyzed product-wise, category-wise, and store-wise sales.
* Studied weekday, weekend, holiday, and promotional sales patterns.
* Examined inventory availability and stockout trends.

**2. Feature Engineering**

* Created historical sales lag features.
* Calculated a rolling seven-day average.
* Prepared features for demand prediction while avoiding future-data leakage.

**3. Machine Learning – Demand Forecasting**

* Developed a Random Forest Regression model.
* Compared its performance with Linear Regression and a seasonal naive baseline.
* Used a chronological train-test split to evaluate future forecasting performance.

**Model	MAE	RMSE	R²**
Seasonal Naive Baseline	12.91	19.34	—
Linear Regression	9.00	13.71	0.8550
Random Forest	8.51	13.21	0.8654

Random Forest improved MAE by approximately 34.1% compared with the seasonal naive baseline.

**4. Seven-Day Demand Forecast**

* Generated forecasts for 5 stores and 10 products.
* Used recursive forecasting to predict demand across seven consecutive days.
* Total forecast demand: 21,046 units.

**5. Inventory Planning**

* Compared predicted demand with available stock.
* Calculated stock gaps and estimated replenishment requirements.
* Identified store-product combinations that may need additional inventory.

**Power BI Dashboard**
### 1. Sales Performance Overview
![Sales Dashboard](Dashboard_Screenshots/Sales.png)

### 2. Demand Forecast
![Demand Forecast](Dashboard_Screenshots/Forecast.png)

### 3. Inventory Planning
![Inventory Dashboard](Dashboard_Screenshots/Inventory.png)
**Key Business Outcomes**

* Identified sales patterns across products, categories, and stores.
* Evaluated demand forecasting models using MAE, RMSE, and R².
* Forecasted 21,046 units of demand for the next seven days.
* Identified potential inventory shortages to support replenishment planning.
* Converted analytical results into an interactive Power BI dashboard.

**Tools & Technologies**

* Python: Pandas, NumPy, Matplotlib, Seaborn
* Machine Learning: Scikit-learn, Random Forest Regression
* Visualization: Power BI
* Environment: Google Colab
* Version Control: GitHub

**Project Files**

* Python analysis and machine learning notebook
* Power BI dashboard
* Original 20K retail dataset
* Seven-day demand forecast
* Inventory replenishment plan

**Conclusion**

FreshMart demonstrates an end-to-end analytics workflow, combining Python-based data analysis, machine learning demand forecasting, and Power BI visualization to support data-driven retail and inventory decisions.

Forecast and replenishment outputs are planning estimates based on the synthetic dataset and its assumptions, not guaranteed real-world outcomes.
