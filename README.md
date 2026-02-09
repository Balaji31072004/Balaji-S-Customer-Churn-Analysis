# Balaji-S-Customer-Churn-Analysis

# 📊 Retail Sales Performance Analysis | Power BI

### 📖 Project Overview
**Role:** Data Analyst  
**Tool:** Microsoft Power BI  
**Dataset:** [Superstore Sales Dataset (Kaggle)](https://www.kaggle.com/datasets/aditisaxena20/superstore-sales-dataset)

### ❓ Problem Statement
A nationwide retail company operating across four regions (North, South, East, West) is experiencing growing revenue but inconsistent profit margins. Senior management requires a data-driven dashboard to:
1. Identify profitable vs. non-profitable products.
2. Highlight regional performance gaps.
3. specific actionable recommendations for inventory and promotion strategies.

---

## 🛠️ Data Processing & Modeling

### 1. Data Cleaning (Power Query)
Before analysis, the raw data was transformed to ensure accuracy:
* **Handling Missing Values:** `Postal Code` null values were identified and filled based on `City` and `State` context.
* **Duplicate Removal:** Checked for and removed duplicate rows based on unique `Order ID` and `Product ID` combinations to prevent double-counting revenue.
* **Data Typing:** Validated column types (e.g., ensuring `Order Date` is Date format and `Profit` is Fixed Decimal).

### 2. Data Modeling (Star Schema)
To optimize performance and simplify DAX calculations, a **Star Schema** was designed:
* **Fact Table:** `Sales` (Contains transactional data: Sales, Quantity, Profit, Discount).
* **Dimension Tables:** * `Dim_Customer` (Name, Segment)
    * `Dim_Product` (Category, Sub-Category, Product Name)
    * `Dim_Location` (Region, State, City)
    * `Dim_Date` (Order Date, Month, Year, Quarter)
* **Benefits:** This model reduces data redundancy and improves report rendering speed compared to a flat file.

---

## 📈 Key Analysis & Insights

### 1. Univariate Analysis
* **Sales Distribution:** The data is **Right-Skewed**, indicating a high volume of low-value transactions and a few high-value outliers.
* **Profit Distribution:** The data is **Leptokurtic**, centered tightly around zero, with long tails indicating significant outliers in both high profit and high loss.

### 2. Category Performance
* **Top Performer:** The **Technology** category contributes the highest Revenue and Profit margins.
* **Area of Concern:** The **Furniture** category generates high Revenue but suffers from extremely low (and sometimes negative) Profit Margins due to high shipping costs and discounts.

### 3. Regional Gaps
* **West Region:** Consistently performs best in terms of both Sales volume and Profit.
* **Central Region:** Shows the lowest Profit Margin, largely driven by aggressive discounting strategies that are not yielding proportional sales uplifts.

---

## 🧮 DAX Measures Used

Key calculations used in the dashboard:

```dax
Total Sales = SUM('Sales'[Sales])
