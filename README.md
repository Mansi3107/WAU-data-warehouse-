# DATA 226 - Weekly Active User (WAU) Assignment

## Overview
This repository contains all deliverables for the Weekly Active User (WAU) assignment.
It implements an end-to-end data pipeline using:
- **Apache Airflow** for ETL and ELT orchestration  
- **Snowflake** for data storage and transformation  
- **Preset (Superset)** for visualization  

---

## Step 1 – ETL DAG
- **DAG ID:** `etl_weekly`
- Loads data from S3 into the Snowflake RAW schema.
- Creates and populates `user_session_channel` and `session_timestamp` tables.

---

## Step 2 – ELT DAG
- **DAG ID:** `elt_weekly`
- Joins raw tables into `analytics.session_summary`
- Performs duplicate record validation.

---

## Step 3 – Preset Dataset
- Configured a Snowflake connection in Preset.  
- Imported dataset: `analytics.session_summary`.

---

## Step 4 – WAU Chart
- Created visualization in Preset (Superset).  
- Metric: `COUNT_DISTINCT(USERID)` renamed to **WAU**.  
- Time Grain: **Week**  
- Chart Type: **Bar** or **Line**

---

## Report
📄 `data226_hw6.docx` — Detailed report containing all steps, code, and screenshots.

---

## Author
**Name:** Mansi Deshmukh  
**Course:** DATA 226  
**Instructor:** Prof. Keeyong Han  
**Semester:** Fall 2025
