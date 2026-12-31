# Retail Sales Executive Dashboard (Power BI)

![alt text](Dashboard_preview-1.png)

An end-to-end Business Intelligence dashboard analyzing 2025 retail sales performance across products, customers, and regions. Built using **Power Query (M)**, **Star Schema Data Modeling**, and **DAX**.

## 📊 Project Overview
This project transforms raw, multi-sheet transactional data into an interactive 1-page executive summary covering:
* **Headline KPIs:** Total Net Revenue (`4.95M` / exact `49,48,885.40`), Total Net Profit (`1.47M`), Total Orders (`250`), and Profit Margin (`0.30` / `29.62%`).
* **Monthly Revenue Trend:** Month-over-month sales trajectory across 2025 (`January`–`December`), peaking in June (`0.81M`) and August (`0.67M`), chronologically sorted.
* **Category Performance:** Side-by-side comparison of Net Revenue vs. Net Profit across **Displays** (`3.3M` vs. `0.9M`), **Office Gear** (`1.0M` vs. `0.3M`), and **Accessories** (`0.7M` vs. `0.3M`).
* **Regional Split:** Revenue contribution across **South** (`2.89M` / `58.4%`), **West** (`0.98M` / `19.72%`), **North** (`0.63M` / `12.67%`), and **East** (`0.46M` / `9.22%`).
* **Customer Breakdown Table:** Displays customers by `Customer_Name`, `City`, `Total Orders`, and `Net Revenue`, led by Siddharth Rao in Bengaluru (`7,12,487.00`), Karthik Iyer in Chennai (`6,72,015.85`), and Sneha Reddy in Hyderabad (`5,98,529.30`).
* **Dynamic Slicers:** Interactive tile filtering by `Order_Status` (`Cancelled`, `Returned`, `Delivered`) and `Segment` (`Consumer`, `Home Office`, `Corporate`).

## 🧹 Data Cleaning & Transformation (Power Query / M)
* Removed duplicate records based on `Order_ID` (253 rows cleaned to 250 unique orders).
* Replaced `null` values in `Discount_Pct` with `0`.
* Standardized text formatting in `Payment_Mode` and `Order_Status` using **Trim** and **Capitalize Each Word**.
* Extracted `Month Name` and `Month Number` columns from `Order_Date` for chronological chart sorting.

## 🗂 Data Modeling & Key DAX Measures
Structured as a **Star Schema** linking the `Sales_Orders` fact table to `Products` and `Customers` dimension tables via 1-to-many relationships.

```dax
Net Revenue = 
SUMX(
    Sales_Orders,
    Sales_Orders[Quantity] * RELATED(Products[Unit_Price]) * (1 - Sales_Orders[Discount_Pct] / 100)
)

Profit Margin % = DIVIDE([Net Profit], [Net Revenue], 0)

Completed Revenue = 
CALCULATE(
    [Net Revenue],
    Sales_Orders[Order_Status] = "Delivered"
)
