Week 1: Big Data Foundations + SQL Foundations

Buổi 1: Big Data Engineer Overview
Vai trò Data Engineer trong hệ Big Data
OLTP vs OLAP, ACID
Kiến trúc DW, Data Lake, Lakehouse
Lambda vs Kappa
Lab: Docker Compose cài PostgreSQL
Lab: Load sample dataset (retail / ecommerce)

Buổi 2: SQL từ Cơ Bản → Nâng Cao
SQL joins, subquery, CTE
Window functions
Index, partitioning
Lab: 25 bài SQL challenge
Lab: Optimization query
Week 2: Python, ETL, DW, UNIX

Buổi 3: Data Modeling
Star Schema, Snowflake
SCD (1,2,6)
Data Vault 2.0 overview
Lab: Model 1 data mart
Lab: Thiết kế bảng dimension + fact + SCD2 bằng SQL

Buổi 4: Ôn SQL + Mini case study Data Mart
Review SQL nâng cao (window, CTE, performance)
Best practices viết SQL trong ETL
Lab: Hoàn thiện Data Mart tuần 1 & Bài tập SQL business case thực tế
Week 3: Python for Data Engineering + Shell

Buổi 5: Python for Data Engineering
Pandas, typing, error handling
Lab: Build mini ETL pipeline: CSV → clean → load PostgreSQL
Lab: Unit test bằng pytest

Buổi 6: Unix/Linux & Shell Scripting
File system
Bash commands
Cron jobs
Lab: Viết shell script tự động ingest raw data
Lab: Cronjob schedule ETL
Week 4: ETL/ELT + Data Warehouse

Buổi 7: ETL/ELT & Data Warehouse
Kimball vs Inmon
ETL vs ELT
Slowly Changing Dimensions
Lab: Docker Compose: PostgreSQL + Metabase
Lab: Build dashboard đầu tiên

Buổi 8: Mini Project ETL + Dashboarding
Review ETL best practices
Data modeling for dashboard (materialized tables)
Lab: ETL pipeline CSV → PostgreSQL → Data mart
Lab: Dashboard Metabase nâng cao
Recap
Week 5: Data Lakehouse Architecture + Spark Batch

Buổi 9: Data Lakehouse Architecture
Object Storage
Delta Lake vs Iceberg vs Hudi
Trino vs Presto vs Hive
Lab: Deploy MinIO + Trino + Hive Metastore
Lab: Tạo 3 zones: bronze / silver / gold

Buổi 10: Spark Batch Processing
Spark RDD → DataFrame API
Catalyst optimizer
Tung độ reading/writing Lakehouse tables
Lab: Spark batch job: raw → clean → silver
Lab: Benchmark Parquet vs CSV
Week 6: Table Formats + Kafka Fundamentals

Buổi 11: Table Format & Optimization
Partitioning
Compaction, Z-order
ACID transaction
Lab: Delta/Iceberg table: partition + vacuum
Lab: Optimize large dataset

Buổi 12: Kafka Fundamentals
Broker, Topic, Consumer Group
Offset, partitions
Lab: Deploy Kafka + Zookeeper với Docker
Lab: Producer & Consumer CLI + Python
Week 7: Table Formats + Kafka Fundamentals

Buổi 13: CDC with Debezium
Change Data Capture
Debezium: binlog, WAL
Lab: CDC PostgreSQL → Kafka
Lab: Stream change events to bronze layer

Buổi 14: Streaming (Flink/Spark Structured Streaming)
Stateless vs Stateful
Time semantics, watermark
Lab: Build real-time streaming pipeline Kafka → Flink → MinIO
Lab: Realtime dashboard bằng Superset
Week 8: Airflow + Data Quality + Governance

Buổi 15: Airflow Orchestration
DAG, Operators, Sensors
Airflow vs Cron
Lab: Deploy Airflow with Docker
Lab: Build DAG: ingest → clean → load → validate

Buổi 16: Data Quality (Great Expectations + Deequ)
Data Quality (GE, Deequ) & Demo GE
Metadata & Data Governance (DataHub) & Demo DataHub
Week 9: Feature Store + Cloud + Capstone

Buổi 17: Feature Store Fundamentals + Cloud Integration
Feature Store lý thuyết & Feast demo
S3, Glue, Athena, EMR mapping
Lab: Deploy Feast + Redis
Lab: Move Bronze/Silver/Gold → S3 / Query Athena

Buổi 18:
Databricks
Pyspark

Buổi 19: Capstone Project
End-to-end architecture review
Build final pipeline
Presentation & Feedback