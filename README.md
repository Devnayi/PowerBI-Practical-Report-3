📊 Power BI Practical Report 3
📌 Project Overview

This project is based on the Brazilian E-Commerce Public Dataset by Olist.
It is used to build a complete Power BI dashboard using Star Schema modeling, relationships, DAX measures, and visual analytics.

The goal is to analyze e-commerce data and generate business insights using Power BI.

📁 Dataset Information
Field	Details
Dataset Name	Brazilian E-Commerce Public Dataset by Olist
Author	Olist (olistbr)
Source	Kaggle Dataset
Type	Real-world e-commerce dataset
Format	9 CSV files
📊 Dataset Structure

The dataset contains 9 CSV files:

Orders Dataset
Order Items Dataset
Customers Dataset
Products Dataset
Sellers Dataset
Payments Dataset
Reviews Dataset
Geolocation Dataset
Product Category Translation
Key Details
Total Orders: ~99,441
Total Order Items: ~112,650
Total Products: ~32,951
Total Sellers: ~3,095
Total Payments: ~103,886
Total Reviews: ~99,224
Geolocation Records: ~1,000,000+
🏗️ Data Model (Star Schema)
Fact Tables
FactOrderItems (main fact table)
FactPayments
FactReviews
Dimension Tables
DimOrders
DimCustomers
DimProducts
DimSellers
DimDate
DimGeolocation
Schema Type
Star Schema with slight Snowflake extension (Customers linked via Orders)
🔗 Relationships
Orders → Order Items (1:* relationship)
Products → Order Items
Sellers → Order Items
Customers → Orders
Date → Orders
Orders → Payments
Orders → Reviews
📊 Power BI Features Used
✔ Data Modeling
Star schema design
Relationship mapping
Active & inactive relationships
✔ Data Preparation
Merging product category translation
Data type formatting
Sorting month correctly
Marking Date table
✔ Visualizations
KPI Cards (Revenue, Orders, Rating)
Bar Charts (Category analysis)
Line Charts (Monthly trends)
Maps (State-wise distribution)
Matrix visuals (Payment analysis)
✔ Advanced Features
Hierarchies (Date, Product, Location)
Drill-down analysis
Slicers and filters
DAX measures (Avg Order Value)
📌 KPIs
Total Orders
Total Revenue
Average Order Value
Average Review Score
📈 Insights Generated
Top product categories by revenue
Monthly order trends
State-wise order distribution
Payment type behavior
Customer satisfaction analysis
🚀 How to Use
Download repository
Open .pbix file in Power BI Desktop Microsoft Power BI
Load dataset (if required)
Explore dashboards and filters
👨‍💻 Author

Dev Nayi