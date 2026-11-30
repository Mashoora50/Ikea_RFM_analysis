# Ikea_RFM_analysis
# E-commerce Sales & Customer Segmentation Analysis | SQL, Python & Power BI

## Project Overview

This project focuses on analyzing e-commerce retail transactions to understand sales performance, customer purchasing behavior, and customer retention.

The project follows a complete data analytics workflow using **SQL for data extraction and cleaning, Python for data analysis and RFM-based customer segmentation, and Power BI for interactive dashboard development**.

The final Power BI report presents an overview of business performance and a dedicated RFM Analysis page to help identify valuable customers and customers who may be at risk of churn.

## Tools & Technologies

- **SQL Server** – Data integration, data type conversion, data quality checks, and duplicate removal.
- **Python** – Data cleaning, exploratory preparation, RFM analysis, customer segmentation, and dataset preparation.
- **Libraries** – Pandas, NumPy.
- **Power BI** – Data visualization, KPI reporting, and interactive dashboards,Bookmarks.
- **DAX** – Business measures and KPI calculations.

---

# Project Workflow

## 1. SQL – Data Extraction & Cleaning

The first stage involved preparing and cleaning the retail transaction data using Microsoft SQL Server.

### Key Activities

- Created the `EcommerceCustomeranalytics` database.
- Checked the row counts of the two source tables:
  - `Year 2009-2010`
  - `Year 2010-2011`
- Combined both datasets into a single table named `RetailCombined` using `UNION ALL`.
- Converted invoice dates into datetime format using `TRY_CONVERT`.
- Converted product prices into decimal format.
- Checked data quality issues, including:
  - Missing Customer IDs.
  - Invalid or zero quantities.
  - Missing product descriptions.
  - Failed date and price conversions.
  - Duplicate transaction records.
- Used `ROW_NUMBER()` to identify and remove duplicate records.
- Created the final cleaned table named `Retailcleaned`.

### SQL Output

The cleaned transaction table was prepared for further analysis in Python.

**SQL Script:** `SQLQuery1IKEA.sql`

---

## 2. Python – Data Preparation & RFM Analysis

The second stage involved analyzing the cleaned transaction dataset using Python.

### Data Preparation

- Imported the cleaned dataset using Pandas.
- Assigned appropriate column names.
- Converted `InvoiceDate` into datetime format.
- Inspected dataset dimensions, data types, and sample records.
- Filtered out records with missing Customer IDs and non-positive quantities.
- Converted invoice dates into monthly periods.
- Calculated revenue for each transaction:

`Revenue = Quantity × Price`

### RFM Analysis

RFM analysis was performed to understand customer purchasing behavior using three key metrics:

| Metric | Description |
|---|---|
| Recency | Number of days since the customer's most recent purchase |
| Frequency | Number of unique invoices or
