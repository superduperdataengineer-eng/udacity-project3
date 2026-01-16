# Data Lake with Apache Spark

## Project Overview
This project implements a data lake using Apache Spark and Amazon S3 to process large volumes of song and event log data.

The output is stored in an analytics-optimized format suitable for large-scale querying.

---

## Problem Statement
Raw JSON data must be transformed into structured datasets and stored in a data lake using partitioned parquet files.

---

## Data Architecture
- Source: JSON files in Amazon S3
- Processing engine: Apache Spark
- Storage: Amazon S3 (Parquet format)

---

## Data Model
### Fact Table
- songplays

### Dimension Tables
- users
- songs
- artists
- time

All tables are stored as partitioned parquet files.

---

## Technologies Used
- Apache Spark
- Amazon S3
- Python

---

## How to Run
1. Configure AWS credentials
2. Update S3 input and output paths
3. Run the Spark ETL job using spark-submit
4. Verify parquet files in the output S3 bucket

---

## Deliverables
- Spark-based ETL pipeline
- Partitioned parquet datasets
- Scalable data lake architecture

---

## Key Concepts
- Data lakes versus data warehouses
- Distributed data processing
- Parquet optimization and partitioning
