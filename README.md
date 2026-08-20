# E-commerce Sales Analytics using PySpark

## Project Overview

This project demonstrates an end-to-end data engineering workflow using Apache Spark (PySpark) to analyze an e-commerce sales dataset.

The project covers data ingestion, cleaning, transformation, business analysis, Spark SQL, advanced PySpark window functions, visualization, and exporting processed data.

---

## Technologies Used

- Python 3
- Apache Spark
- PySpark
- Pandas
- Matplotlib
- Jupyter Notebook
- VS Code

---

## Dataset

The project uses the Online Retail / E-commerce Sales dataset.

Columns include:

- InvoiceNo
- StockCode
- Description
- Quantity
- InvoiceDate
- UnitPrice
- CustomerID
- Country

---

## Project Workflow

Phase 1 – Project Setup

Phase 2 – Data Ingestion

Phase 3 – Data Cleaning

Phase 4 – Data Transformation

Phase 5 – Business Analysis

Phase 6 – Spark SQL

Phase 7 – Advanced PySpark

Phase 8 – Data Export

Phase 9 – Documentation

Phase 10 – Streamlit Dashboard

---

## Features

- Data Cleaning
- Missing Value Handling
- Duplicate Removal
- Date Conversion
- Revenue Calculation
- Window Functions
- Spark SQL
- Business KPIs
- Monthly Sales Analysis
- Country-wise Revenue
- Parquet Export
- CSV Reports

---

## Key Business Metrics

- Total Revenue
- Total Orders
- Products Sold
- Top Selling Products
- Top Customers
- Country-wise Revenue
- Monthly Sales Trend
- Highest Value Orders
- Average Order Value

---

## Output Files

Processed data is stored as:

- Parquet
- CSV Reports
- Partitioned Data

---

## Visualizations

- Monthly Sales Trend
- Top Products
- Top Customers
- Country Revenue
- Highest Value Orders
- Revenue Distribution

---


                +-------------------+
                |   CSV Dataset     |
                +---------+---------+
                          |
                          |
                Data Ingestion
                          |
                          |
                +---------v---------+
                |   PySpark DF      |
                +---------+---------+
                          |
                 Data Cleaning
                          |
                 Data Transformation
                          |
               Business Analysis
                          |
                Spark SQL Queries
                          |
             Advanced Window Functions
                          |
              +-----------+------------+
              |                        |
         Visualizations           Output Files
              |                        |
              +-----------+------------+
                          |
                    Final Reports