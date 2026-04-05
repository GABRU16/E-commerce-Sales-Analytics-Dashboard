# E-commerce Sales Analytics Dashboard

## Overview
This project focuses on building an interactive **E-commerce Sales Analytics Dashboard** to solve the problem of data fragmentation and enable real-time business insights.

It transforms raw transactional data into meaningful visualizations to help stakeholders make **data-driven decisions**.

---

## Objective
- Analyze sales data across regions, categories, and time  
- Track key business KPIs (Revenue, Profit, Orders)  
- Identify trends, losses, and growth opportunities  
- Build an interactive dashboard for decision-making  

---

## Problem Statement
E-commerce businesses face:
- Lack of visibility into sales trends  
- Delayed decision-making due to manual reporting  
- Poor customer and product insights  

This project solves these issues using a centralized analytics dashboard.

---

## Dataset
- Size: 9994 × 21  
- Type: Transactional sales data  
- Includes:
  - Orders (Date, Sales, Profit, Quantity)  
  - Customers (Segment, Location)  
  - Products (Category, Sub-category)  

---

## Tech Stack
- Python  
- Pandas, NumPy  
- Matplotlib, Seaborn  
- SQL  
- Power BI / Dashboarding Tools  

---

## Workflow
Data Collection → Data Cleaning (ETL) → EDA → Feature Engineering →  
Dashboard Design → Insight Generation → Deployment  

---

## Key Steps

### 1. Data Cleaning & Preprocessing
- Handled missing values  
- Converted date columns to datetime format  
- Detected and treated outliers  
- Created new features:
  - Profit Margin %  
  - Shipping Duration  

---

### 2. Exploratory Data Analysis (EDA)
- Sales and Profit are **right-skewed**  
- Some transactions result in **negative profit**  
- Sales concentrated in specific regions and cities  
- Majority customers belong to **Consumer segment**  

---

### 3. Feature Engineering
- Extracted time-based features:
  - Year, Month, Day, Quarter  
- Created derived metrics:
  - Profit Ratio  
  - Sales per Quantity  
- Encoded categorical variables  

---

### 4. Dashboard Design
Key components:
- KPI Cards:
  - Total Revenue  
  - Total Orders  
  - Average Order Value  
- Visualizations:
  - Sales trends over time  
  - Sales by category and region  
  - Profit vs Discount analysis  
- Interactive Filters:
  - Date range  
  - Region  
  - Category  

---

## Key Insights
- Majority revenue comes from a few high-performing regions  
- Discounts negatively impact profit  
- Some product categories generate losses  
- Sales show seasonal trends  

---

## Analysis Highlights
- Strong correlation between Sales and Profit  
- Negative correlation between Discount and Profit  
- High dependency between Order Date and Ship Date  

---

## Deployment
- Dashboard built using Power BI / visualization tools  
- Data pipeline prepared for real-time integration  
- Can be deployed on cloud platforms  

---
