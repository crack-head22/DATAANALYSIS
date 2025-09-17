

# Athlete Events Data Analysis

## Overview

This project analyzes the **`athlete_events.csv`** dataset using **Apache Spark** and **Google BigQuery** on **Google Cloud Platform (GCP)**, with interactive analysis performed in **Jupyter Notebook**.

---

## Dataset

Contains detailed records of **Olympic athletes**, including demographics, events, results, and medals.

---

## Apache Spark Analysis in Jupyter Notebook

* **RDDs and DataFrames** are used within Jupyter Notebook for interactive data exploration and processing.
* **RDDs:** Low-level distributed data transformations.
* **DataFrames:** High-level structured API for efficient querying.
* **Spark SQL:** SQL queries on DataFrames for complex analytics.

---

## BigQuery Table Creation on GCP

* **Internal Tables:** Data imported and stored **natively in BigQuery** for optimized querying.
* **External Tables:** Data queried **directly from external storage** (e.g., Google Cloud Storage) without loading.

---

## Analysis Workflow

1. **Load Data** via Spark in Jupyter Notebook or upload to BigQuery on GCP.
2. **Transform & Aggregate** using Spark APIs or BigQuery SQL.
3. **Create Internal and External Tables** in BigQuery on GCP.
4. **Run SQL Queries** for analysis.
5. **Extract Insights** on athlete participation, medals, and trends.

---

## Tools and Platforms Used

* **Jupyter Notebook** for interactive Spark analysis
* **Apache Spark** (RDD, DataFrame, Spark SQL)
* **Google Cloud Platform (GCP):** BigQuery and Cloud Storage
* **Google BigQuery** (Internal and External Tables)

* **Conclusion**

Using Google BigQuery on GCP enables efficient, scalable, and flexible analysis of large datasets like athlete_events.csv. By leveraging both internal and external tables, this approach offers optimized storage options and powerful SQL querying capabilities. This facilitates deep insights into Olympic athlete data, participation trends, and medal distributions without the overhead of managing complex infrastructure.

Additionally, performing analysis in Jupyter Notebook provides an interactive environment to explore data, run queries, visualize results, and iterate quickly. This combination of BigQuery’s scalable backend with Jupyter’s user-friendly interface enables both robust data processing and seamless exploratory analysis


