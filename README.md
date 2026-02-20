# Amazon Sales Data Analysis & Visualization

## Overview
This project explores the **Amazon Sales and Trading Insights Dataset 2024** from [Kaggle](https://www.kaggle.com/datasets/nalisha/amazon-sales-and-trading-insights-dataset-2024).  
The goal is to analyze sales patterns, identify top-performing products, and visualize insights across different regions. No machine learning models are trained yet — this notebook focuses on **data exploration and visualization**.

## Features

- **Data Ingestion**: Load CSV data into Databricks, explore schema and data types.  
- **Exploratory Data Analysis (EDA)**:  
  - Overview of sales distribution  
  - Aggregations by product, category, and state  
  - Missing values and basic statistics
- **Visualization**:  
  - Time series plot of total sales over time  
  - Histogram of top 5 states by number of orders  
  - Top products per top-performing states (Grouped Bar Chart)  

## Technologies

- Databricks / PySpark  
- Python / Pandas  
- Matplotlib / Seaborn (optional for additional plots)  

## Visualizations

### Time Series of Sales
![Aggregates Sales per Day](Sales_per_day.png)

### Top States per Orders
![Top States per Orders](5_orders_per_state.png)

### Market Share in Top 5 States per Sales
![Top Products in Top States](top5_products_top5_states.png)
