# Apache Iceberg Data Lakehouse Project

## Overview
This project demonstrates a Lakehouse architecture using Apache Iceberg, Spark, and MinIO.

## Architecture
- Spark → Data Processing Engine
- Iceberg → Table Format + Metadata Layer
- MinIO → Object Storage (S3 compatible)

## Dataset
- taxis.csv (NYC taxi dataset)

## Workflow
1. Load raw CSV into Spark
2. Clean and cast schema
3. Create Iceberg table (demo.nyc.taxis)
4. Write data using Iceberg writeTo()
5. Store data in MinIO as Parquet
6. Query using Spark SQL

## Commands
```python
df = spark.read.option("header","true").csv("data/raw/taxis.csv")
df.writeTo("demo.nyc.taxis").append()
