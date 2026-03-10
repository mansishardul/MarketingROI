# Marketing ROI & Budget Reallocation (Attribution + Regression)

## Project Overview

This project analyzes marketing performance for an e-commerce company to determine which marketing channels and campaigns generate the highest revenue and how the marketing budget should be reallocated to maximize return on investment.

The project involves building a clean analytics data layer from raw marketing data, implementing attribution logic, performing KPI analysis, estimating channel impact using regression modeling, and proposing a data-driven budget reallocation strategy.

The final deliverables include curated analytical datasets, attribution analysis, regression modeling results, and a dashboard summarizing marketing performance.

---

# Business Objective

The objective of this analysis is to identify which marketing channels and campaigns drive the highest revenue and optimize the allocation of marketing budget to maximize return.

The analysis answers the following business questions:

• Which channels and campaigns generate the most revenue and orders?  
• Which channels have inefficient marketing spend?  
• How should next month’s marketing budget be allocated to maximize revenue?  

---

# North Star Metric

**Return on Ad Spend (ROAS)**

ROAS measures how much revenue is generated per unit of marketing spend.

ROAS = Revenue / Marketing Spend

This metric helps determine the effectiveness and efficiency of marketing investments.

---

# Supporting KPIs

The following KPIs were calculated to evaluate marketing performance:

• ROAS (Revenue / Spend)  
• CAC Proxy (Spend / Orders)  
• Conversion Rate (Orders / Sessions)  
• Revenue per Session  
• Average Order Value (AOV)  
• Discount Rate  
• Margin Proxy (Revenue – Product Cost)  
• Channel Spend Share  
• Channel Revenue Share  
• Cost Per Click (CPC)  
• Click Through Rate (CTR)

---

# Attribution Method

The project uses **Last-Touch Attribution**.

Under this model, each order is attributed to the channel and campaign associated with the session during which the purchase occurred.

This approach provides a clear and interpretable method for assigning marketing credit and is commonly used as a baseline attribution model.

---

# Data Sources

The project uses the following datasets:

| Dataset | Description |
|------|------|
| users.csv | User profile and signup information |
| campaigns.csv | Campaign metadata including channel and campaign objectives |
| ad_spend_daily.csv | Daily advertising spend, impressions, and clicks |
| sessions.csv | Website session data including channel and device |
| orders.csv | Purchase transactions |
| order_items.csv | Products purchased in each order |
| products.json | Product catalog with pricing and cost information |

These datasets were cleaned and transformed into curated analytical tables.

---

# Data Cleaning & ETL Process

A Python ETL pipeline was implemented to build a clean analytics layer.

The pipeline performs the following steps:

### Data Loading
All raw datasets are loaded using Pandas.

### Data Cleaning
The following transformations were applied:

• Remove duplicate rows  
• Normalize channel casing  
• Convert timestamps to proper datetime format  
• Handle missing values in spend, clicks, and impressions  
• Standardize revenue calculations  

### Revenue Calculation

Order level revenue is calculated using product price and quantity.

Gross Revenue = Price × Quantity  
Net Revenue = Gross Revenue − Discount  

### Session Attribution

Orders are linked to sessions using the session_id field.

Each session contains:

• session_id  
• user_id  
• session timestamp  
• channel  
• campaign_id  
• purchase flag  
• attributed revenue  

---

# Curated Output Tables

The ETL pipeline produces three curated datasets.

---

## fact_sessions.csv

This dataset contains one row per user session.

Columns include:

• session_id  
• user_id  
• session timestamp  
• device  
• channel  
• campaign_id  
• is_new_user  
• purchase_flag  
• order_id  
• gross revenue  
• discount  
• net revenue  

---

## fact_campaign_daily.csv

This dataset aggregates performance at the campaign level by date.

Columns include:

• date  
• campaign_id  
• channel  
• spend  
• impressions  
• clicks  
• attributed sessions  
• attributed orders  
• attributed revenue  

Derived metrics include:

• CPC  
• CTR  
• Conversion Rate (CVR)  
• ROAS  
• CAC Proxy  

---

## fact_channel_daily.csv

This dataset aggregates marketing performance by channel and date.

Columns include:

• date  
• channel  
• total spend  
• attributed orders  
• attributed revenue  
• day_of_week  
• week_index  
• promo_flag  

Promo days were identified using the top revenue percentile.

---

# Marketing Performance Analysis

Channel performance was evaluated using ROAS, CAC proxy, and conversion rates.

Key insights include:

• Search generated the highest total revenue  
• Email campaigns delivered the highest return on ad spend  
• Paid Social showed relatively lower efficiency compared to other channels  

Several campaigns were identified with high spend but limited revenue contribution, indicating potential inefficiencies.

---

# Regression Impact Modeling

A linear regression model was built to estimate the relationship between marketing spend and revenue.

### Model Target
Daily revenue.

### Model Features

• Marketing spend by channel  
• Day of week (seasonality control)  
• Trend variable  
• Promotional activity indicator  

### Model Evaluation

Model performance was evaluated using:

• R² (coefficient of determination)  
• Mean Absolute Error (MAE)

The model estimates the marginal revenue impact associated with additional spend in each channel.

---

# Budget Reallocation Strategy

Based on attribution analysis and regression modeling results, a reallocation strategy was proposed.

The strategy shifts budget from lower-performing channels toward higher-impact channels.

Key recommendations:

• Increase spend on **Search and Email channels**  
• Reduce spend on **Paid Social campaigns**  

This reallocation is estimated to increase overall revenue by approximately **8–12% without increasing the total marketing budget**.

---

# Dashboard

A Tableau dashboard was created with four main views.

### Executive Summary
• Total spend  
• Total revenue  
• Overall ROAS  
• Channel spend mix  

### Channel Performance
• ROAS by channel  
• Revenue by channel  
• Daily revenue trends  

### Campaign Performance
• Top campaigns by revenue  
• Campaign spend vs revenue comparison  

### Segment Analysis
• Channel × Device performance  
• New vs Returning user conversion rates  
• Top product category revenue  

---

# Tools Used

Python was used for data processing and modeling.

Main technologies used:

• Python  
• Pandas  
• NumPy  
• Scikit-learn  
• Tableau  

---

# How to Run the Project

1. Place all raw datasets in the project directory.

Required files:

users.csv  
campaigns.csv  
sessions.csv  
orders.csv  
order_items.csv  
ad_spend_daily.csv  
products.json  

2. Run the ETL pipeline:
python etl_analysis.py

3. The script will generate the curated datasets automatically:

• fact_sessions.csv  
• fact_campaign_daily.csv  
• fact_channel_daily.csv  

4. These datasets can then be used for analysis and visualization.

---

# Key Takeaways

This project demonstrates how marketing analytics can be used to evaluate campaign performance and guide budget allocation decisions.

The analysis shows that data-driven marketing optimization can significantly improve marketing efficiency and revenue outcomes without increasing total spend.

---

# Future Improvements

Future improvements to this project could include:

• Multi-touch attribution modeling  
• Marketing mix modeling with lag effects  
• A/B testing for campaign optimization  
• Advanced machine learning models for demand forecasting

---

# Author

Mansi Shardul  
Business Analytics Project
