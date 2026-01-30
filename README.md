# Azure Data Engineering Project (ADF + SQL)

This repository contains the data files and SQL scripts used to build a data pipeline based on the Medallion (Bronze, Silver, Gold) architecture.

The project focuses on organizing raw data, structuring it for analytics, and creating business-ready views using dimension and fact tables.

---

## What this project covers

- Bronze → Silver → Gold data flow
- Dimension table handling using CSV and JSON files
- Fact table creation using SQL
- Business views built on top of Gold tables

---

## Data layers

### Bronze
Raw data stored in CSV and JSON format, kept as-is after ingestion.

### Silver
Cleaned and structured data prepared for modeling and joins.

### Gold
Final business views created for reporting and analysis.

---

## Tables

- Dimension tables sourced from CSV and JSON files
- `fact_bookings` created using SQL (DDL and INSERT statements)
- Gold layer includes business-level views built on fact and dimension tables

---

## Tools used

- Azure Data Factory for pipeline orchestration
- SQL for table creation and transformations
- CSV and JSON as data sources

---

## Notes

- This repository does not contain any credentials or secrets
- Infrastructure-specific configurations are managed outside the repository
- The focus here is on data modeling and layer design

