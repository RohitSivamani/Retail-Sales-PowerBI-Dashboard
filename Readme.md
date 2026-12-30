# Retail Sales Executive Dashboard (Power BI)
<img width="1101" height="621" alt="Dashboard_Preview" src="https://github.com/user-attachments/assets/74abe1fd-e764-4cc5-b2f3-fca221748c79" />

An end-to-end Business Intelligence dashboard analyzing 2025 retail sales performance across products, customers, and regions. Built using **Power Query (M)**, **Star Schema Data Modeling**, and **DAX**.

## 📊 Project Overview
This project transforms raw, multi-sheet transactional data into an interactive 1-page executive summary covering:
* **Headline KPIs:** Total Net Revenue (`4.95M`), Total Net Profit (`1.47M`), Total Orders (`250`), and Profit Margin (`29.62%`).
* **Monthly Revenue Trend:** Month-over-month sales trajectory across 2025, chronologically sorted.
* **Category Performance:** Side-by-side comparison of Net Revenue vs. Net Profit across product categories.
* **Regional Split:** Revenue contribution across South, West, North, and East regions.
* **Top 5 Customers:** Ranked table displaying customer city, total orders, and net revenue using Top N filtering.
* **Dynamic Slicers:** Interactive filtering by `Order_Status` (Delivered, Returned, Cancelled) and `Segment` (Corporate, Consumer, Home Office).

## 🧹 Data Cleaning & Transformation (Power Query / M)
* Removed duplicate records based on `Order_ID` (253 rows cleaned to 250 unique orders).
* Replaced `null` values in `Discount_Pct` with `0`.
* Standardized text formatting in `Payment_Mode` and `Order_Status` using **Trim** and **Capitalize Each Word**.
* Extracted `Month Name` and `Month Number` columns from `Order_Date` for chronological chart sorting.

## 🗂 Data Modeling & Key DAX Measures
Structured as a **Star Schema** linking the `Sales_Orders` fact table to `Products` and `Customers` dimension tables via 1-to-many relationships.

```dax
Total Net Revenue = 
SUMX(
    Sales_Orders,
    Sales_Orders[Quantity] * RELATED(Products[Unit_Price]) * (1 - Sales_Orders[Discount_Pct] / 100)
)

Profit Margin % = DIVIDE(SUM(Sales_Orders[Net Profit]), [Total Net Revenue], 0)

Completed Revenue = 
CALCULATE(
    [Total Net Revenue],
    Sales_Orders[Order_Status] = "Delivered"
)
