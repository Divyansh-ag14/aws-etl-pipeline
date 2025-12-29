# AWS ETL Pipeline Using Python – YouTube Trending Analytics

## Overview

YouTube is one of the world’s largest digital platforms, generating massive volumes of engagement data daily.  
This project implements an **end-to-end, serverless AWS ETL pipeline** to ingest, process, and analyze **YouTube trending video data** at scale.

The solution follows **modern data lake architecture principles**, leveraging **AWS-native services**, **columnar storage**, **distributed Spark processing**, and **SQL-based analytics**, culminating in **interactive BI dashboards**.

![Architecture Diagram](aws_etl_architecture.avif)

---

## Key Capabilities

- Scalable **S3-based data lake** (Raw → Clean → Analytics)
- Event-driven ETL using **AWS Lambda**
- Distributed transformations using **AWS Glue (Apache Spark)**
- Cost-efficient querying via **Amazon Athena**
- Business dashboards using **Amazon QuickSight**
- Schema discovery and governance via **AWS Glue Data Catalog**
- Optimized storage using **Parquet + Hive-style partitions**

---

## Dataset

- **Source:** Kaggle – YouTube Trending Video Dataset  
- **Formats:** CSV (video statistics), JSON (category metadata)
- **Scope:**
  - Daily trending videos
  - Multiple regions (US, CA, IN, GB, etc.)
  - Engagement metrics (views, likes, dislikes, comments)

---

## Architecture

### Data Lake Layout

```text
S3
├── raw/
│   ├── raw_statistics/region=us/*.csv
│   ├── raw_statistics/region=ca/*.csv
│   └── raw_statistics_reference_data/*.json
│
├── clean/
│   └── youtube_categories_parquet/
│
└── analytics/
    └── youtube_trending_materialized/

```

- **Raw:** Immutable source data
- **Clean:** Validated, normalized Parquet datasets
- **Analytics:** BI-ready, materialized datasets

---

## Tech Stack

### Languages
- Python 3
- SQL

### AWS Services
- Amazon S3 – Data lake storage
- AWS Glue – Spark ETL & Data Catalog
- AWS Lambda – Event-driven transformations
- Amazon Athena – Serverless SQL engine
- Amazon QuickSight – BI & dashboards
- AWS IAM – Security & access control

---

## End-to-End ETL Workflow

### 1. Data Ingestion (AWS CLI → S3)

Raw datasets are uploaded using the AWS CLI and organized using **Hive-style partitions** to optimize Athena performance.

```bash
aws s3 cp USvideos.csv s3://<bucket>/youtube/raw_statistics/region=us/
aws s3 cp CAvideos.csv s3://<bucket>/youtube/raw_statistics/region=ca/

JSON category metadata is stored separately for schema normalization and joins 
```
Why this matters:
- Enables partition pruning in Athena
- Reduces query scan costs
- Improves query latency

### 2. Schema Discovery (AWS Glue Crawlers)

Glue Crawlers:

- Automatically infer schema from CSV and JSON files
- Detect partitions dynamically
- Register tables in the Glue Data Catalog

**This removes manual schema management and enables SQL querying immediately.**

### 3. Event-Driven JSON ETL (AWS Lambda)

A Python-based AWS Lambda function is triggered on S3 PUT events for new JSON files.

#### Lambda Responsibilities

- Read JSON data from S3
- Load data into Pandas DataFrames
- Normalize nested structures
- Convert data to Parquet
- Write output to the Clean S3 layer
- Auto register tables in Glue Catalog

Libraries Used:
- **awswrangler**
- **pandas**
- **boto3**

This Lambda acts as a schema-aware ingestion service, not just a transformation script.

### 4. Distributed Processing (AWS Glue Spark Jobs)

AWS Glue Spark jobs handle large-scale transformations and joins.

#### Spark ETL Tasks

- Read partitioned CSV data from S3
- Clean and normalize fields
- Convert CSV → Parquet
- Join video statistics with category metadata
- Write optimized datasets to Analytics layer

#### Spark Optimizations
- Column pruning
- Predicate pushdown
- Parquet compression
- Partition-aware reads

The job runs on a fully managed Apache Spark environment, enabling horizontal scalability without infrastructure management.

### 5. Analytics Layer (Amazon Athena)

Amazon Athena is used to query data directly from S3 using SQL.

Example Queries
- Total likes by video category
- Engagement comparison across regions
- Views vs comments correlation
- Time-based trending analysis

Athena benefits from:

- Columnar Parquet format
- Partition pruning
- Materialized datasets

### 6. Data Materialization (AWS Glue Studio)

Glue Studio workflows:

- Perform Spark-based SQL joins
- Generate materialized analytics datasets
- Store BI-ready outputs in S3

This reduces repeated query costs and improves dashboard responsiveness.

### 7. Visualization (Amazon QuickSight)

QuickSight connects directly to Athena and the Analytics database.

Dashboards Include:

- Total likes by category
- Engagement distribution by region
- Top-performing content categories
- Record counts by channel and category

Dashboards are serverless, scalable, and cost-efficient, suitable for business stakeholders.

## Engineering Design Decisions

| Design Choice | Rationale |
|--------------|-----------|
| Hive-style partitions | Lower Athena scan cost through partition pruning |
| Parquet format | Faster query execution and reduced I/O |
| Lambda for JSON ETL | Event-driven, low-latency data processing |
| Glue Spark for joins | Distributed and fault-tolerant transformations |
| Materialized analytics layer | Improved BI dashboard performance and reduced query cost |
