# Multi-DBMS Data Engineering Roadmap
## SQL Zero to Hero → Multi-Database Integration → Data Engineering

**Version:** 1.0  
**Status:** Learning Roadmap  
**Track:** Data Engineering / Data Integration / Pipeline Engineering  
**Approach:** Beginner to Industry-Inspired  
**Primary Environment:** Fedora Linux + PostgreSQL + DBeaver + pgAdmin

---

# 1. Project Vision

Membangun kemampuan Data Engineering untuk menangani berbagai Database Management Systems (DBMS), mengintegrasikan data dari berbagai sumber, melakukan transformasi, validasi, dan menyediakan data terstandarisasi untuk kebutuhan Analytics, BI, dan AI/ML.

Pembelajaran tidak hanya berfokus pada SQL syntax, tetapi juga memahami bagaimana data berpindah dari satu sistem ke sistem lainnya.

## Learning Objectives

- Memahami arsitektur dan karakteristik berbagai DBMS.
- Menguasai SQL pada relational database.
- Memahami perbedaan SQL dialect.
- Menghubungkan berbagai database.
- Melakukan data extraction dan ingestion.
- Melakukan schema mapping dan data type conversion.
- Memahami ETL dan ELT.
- Membangun data pipeline.
- Memahami Batch Processing dan CDC.
- Menerapkan Data Quality dan Data Validation.
- Membangun Central Data Platform.
- Memahami Bronze, Silver, dan Gold Architecture.

---

# 2. Learning Architecture

```text
                 DATA SOURCES
                      |
       +--------------+--------------+
       |              |              |
   PostgreSQL       SQLite        MySQL
       |              |              |
       +--------------+--------------+
                      |
                      v
              DATA INGESTION
                      |
             Extract / Batch / CDC
                      |
                      v
              RAW DATA STORAGE
                   BRONZE
                      |
                      v
                TRANSFORMATION
                SQL / Python / dbt
                      |
                      v
                CLEANED DATA
                   SILVER
                      |
                      v
                DATA MODELING
                      |
                      v
                BUSINESS DATA
                    GOLD
                      |
             +--------+--------+
             |                 |
             v                 v
          Analytics          AI / ML
             |
             v
          BI / Dashboard
```

---

# 3. Technology Stack

| Category | Technology | Purpose |
|---|---|---|
| Primary DBMS | PostgreSQL | Relational database |
| Embedded DBMS | SQLite | Local database |
| Additional DBMS | MySQL | Multi-DBMS practice |
| SQL Client | DBeaver | SQL development |
| Administration | pgAdmin | PostgreSQL administration |
| Programming | Python | Data processing |
| Database Driver | SQLAlchemy | Database connectivity |
| Data Integration | Airbyte | Data ingestion |
| Transformation | dbt | SQL transformation |
| CDC | Debezium | Change Data Capture |
| Streaming | Apache Kafka | Event streaming |
| Orchestration | Apache Airflow | Workflow orchestration |
| Containerization | Docker | Environment isolation |
| Version Control | Git / GitHub | Source control |
| Data Quality | dbt tests / Great Expectations | Data validation |

**Catatan:** Tidak semua tools harus dipelajari sekaligus. Teknologi akan diperkenalkan sesuai kebutuhan setiap fase.

---

# 4. Learning Phases

## PHASE 0 — Database Foundation

**Status:** Current Learning Foundation

### Objectives
Memahami bagaimana database bekerja sebelum mempelajari integrasi antar-DBMS.

### Topics
- Database vs DBMS.
- RDBMS.
- Database Engine.
- Table, Row, Column.
- Data Types.
- Primary Key (PK).
- Foreign Key (FK).
- Database Relationships.
- Cardinality.
- Data Grain.
- NULL.
- Schema.
- ERD.

### Practical
- Instalasi PostgreSQL.
- Konfigurasi DBeaver.
- Konfigurasi pgAdmin.
- Membuat database Olist.
- Membuat database Synthetic.
- Eksplorasi struktur database.

### Knowledge Check
Mampu menjelaskan hubungan Database, DBMS, Schema, Table, PK, FK, dan Data Grain.

---

## PHASE 1 — SQL Zero to Hero

### Objectives
Menguasai SQL untuk kebutuhan data retrieval, transformation, dan analysis.

### Lesson 01 — SQL Fundamentals
- SELECT
- FROM
- WHERE
- ORDER BY
- LIMIT
- DISTINCT
- Comparison Operators
- Logical Operators

### Lesson 02 — Filtering & NULL
- IS NULL
- IS NOT NULL
- IN
- BETWEEN
- LIKE
- ILIKE
- COALESCE
- NULLIF

### Lesson 03 — Relational SQL
- INNER JOIN
- LEFT JOIN
- RIGHT JOIN
- FULL OUTER JOIN
- CROSS JOIN
- Anti JOIN
- UNION
- UNION ALL

### Lesson 04 — Aggregation
- COUNT
- SUM
- AVG
- MIN
- MAX
- GROUP BY
- HAVING
- COUNT DISTINCT

### Lesson 05 — Business SQL
- CASE WHEN
- Date Functions
- String Functions
- CAST
- Type Conversion

### Lesson 06 — Advanced SQL
- Subqueries
- CTE
- Recursive CTE
- ROW_NUMBER
- RANK
- DENSE_RANK
- SUM OVER
- COUNT OVER
- LAG
- LEAD

### Practical Projects
- Olist Sales Analysis.
- Customer Segmentation.
- Product Performance.
- Payment Analysis.
- Order Delivery Analysis.

### Completion Criteria
Mampu menulis SQL untuk menjawab pertanyaan bisnis tanpa bergantung sepenuhnya pada GUI.

---

## PHASE 2 — Database Engineering Fundamentals

### Objectives
Memahami pengelolaan database dan bagaimana database bekerja secara internal.

### Topics
- Database Design.
- Normalization.
- Denormalization.
- Constraints.
- Indexing.
- Transactions.
- ACID.
- Query Execution.
- EXPLAIN.
- EXPLAIN ANALYZE.
- Query Optimization.
- Database Security.
- User & Role Management.
- Backup & Restore.

### Practical
- Membuat PK dan FK.
- Mendesain relasi antar tabel.
- Membuat index.
- Menguji query execution plan.
- Membuat database roles.
- Melakukan backup dan restore.

### Completion Criteria
Mampu mendesain database relational dan memahami performa query.

---

## PHASE 3 — Multi-DBMS Fundamentals

### Objectives
Memahami berbagai DBMS dan perbedaan implementasi SQL.

### Database Systems

#### 3.1 PostgreSQL
- Client-server architecture.
- PostgreSQL data types.
- Schemas.
- Roles and privileges.
- JSONB.
- Indexing.
- Transactions.

#### 3.2 SQLite
- Embedded database.
- Database file.
- SQLite data types.
- SQLite constraints.
- SQLite SQL dialect.
- SQLite concurrency.

#### 3.3 MySQL
- Client-server architecture.
- MySQL data types.
- InnoDB.
- MySQL indexing.
- MySQL transactions.
- MySQL SQL dialect.

#### 3.4 Microsoft SQL Server (Introduction)
- SQL Server architecture.
- T-SQL.
- SQL Server data types.
- Database and schemas.
- SQL Server transactions.

### Cross-DBMS Comparison

| Topic | PostgreSQL | SQLite | MySQL | SQL Server |
|---|---|---|---|---|
| Architecture | Client-server | Embedded | Client-server | Client-server |
| SQL dialect | PostgreSQL SQL | SQLite SQL | MySQL SQL | T-SQL |
| Data types | Strongly typed | Dynamic typing | Data types | Data types |
| Stored procedures | Procedures / Functions | No server-side equivalent | Yes | Yes |
| Transactions | Yes | Yes | Yes | Yes |

### Practical
- Membuat database pada setiap DBMS.
- Menghubungkan semua DBMS menggunakan DBeaver.
- Membuat tabel dengan struktur serupa.
- Menjalankan query yang sama.
- Membandingkan perbedaan SQL syntax.
- Menguji data type conversion.

### Completion Criteria
Mampu memahami perbedaan antar-DBMS dan menyesuaikan query berdasarkan SQL dialect.

---

## PHASE 4 — Database Connectivity & Data Extraction

### Objectives
Membangun kemampuan mengakses database melalui program.

### Topics
- Database Drivers.
- JDBC.
- ODBC.
- Python Database Connectivity.
- SQLAlchemy.
- Connection String.
- Connection Pooling.
- Authentication.
- Query Execution from Python.
- Reading SQL Tables into Pandas.
- Database Metadata.

### Practical
Menggunakan Python untuk:
- Connect ke PostgreSQL.
- Connect ke SQLite.
- Connect ke MySQL.
- Extract data dari masing-masing database.
- Membaca data menggunakan Pandas.
- Membandingkan hasil extraction.

### Mini Project
**Multi-Database Data Extractor**

```text
PostgreSQL ----+
SQLite --------+---- Python Extractor
MySQL ---------+          |
                           v
                     CSV / Parquet
```

### Completion Criteria
Mampu mengambil data dari berbagai DBMS menggunakan Python.

---

## PHASE 5 — Data Integration & ETL/ELT

### Objectives
Mengintegrasikan data dari berbagai sumber ke dalam satu sistem analitik.

### Topics
- Data Ingestion.
- ETL vs ELT.
- Batch Processing.
- Full Load.
- Incremental Load.
- Schema Mapping.
- Data Type Conversion.
- Data Standardization.
- Data Deduplication.
- Data Validation.
- Data Integration Patterns.

### Practical
Mengintegrasikan:
- PostgreSQL Olist.
- SQLite Synthetic Source.
- MySQL Marketing Source.

Target:

```text
Multiple DBMS
     |
     v
Data Extraction
     |
     v
Raw Data
     |
     v
Data Transformation
     |
     v
PostgreSQL Central Database
```

### Tools
- Python.
- SQLAlchemy.
- Pandas.
- PostgreSQL.
- Airbyte (introduksi).

### Mini Project
**Multi-DBMS Integration Pipeline**

### Completion Criteria
Mampu membangun pipeline yang mengambil data dari beberapa DBMS dan memasukkannya ke database tujuan.

---

## PHASE 6 — Data Warehouse & Data Modeling

### Objectives
Mengubah data operasional menjadi struktur yang siap untuk analitik.

### Topics
- OLTP vs OLAP.
- Data Warehouse.
- Data Lake.
- Lakehouse.
- Star Schema.
- Snowflake Schema.
- Fact Tables.
- Dimension Tables.
- Surrogate Keys.
- Slowly Changing Dimensions (SCD).
- Data Mart.

### Practical
Membangun:
- Fact Sales.
- Dim Customer.
- Dim Product.
- Dim Seller.
- Dim Date.
- Sales Data Mart.

### Completion Criteria
Mampu merancang model data analitik dari data operasional.

---

## PHASE 7 — Data Quality & Data Governance

### Objectives
Menjamin data yang dihasilkan pipeline dapat dipercaya.

### Topics
- Data Profiling.
- Data Quality Dimensions.
- Completeness.
- Accuracy.
- Consistency.
- Uniqueness.
- Validity.
- Referential Integrity.
- Data Lineage.
- Data Catalog.
- Data Documentation.
- Access Control.
- Data Privacy.

### Practical
- Memeriksa NULL.
- Memeriksa duplicate records.
- Memeriksa orphan records.
- Memvalidasi PK dan FK.
- Membuat automated validation.
- Mencatat hasil data quality.

### Tools
- SQL.
- Python.
- dbt tests.
- Great Expectations (introduksi).

### Completion Criteria
Mampu menguji dan mendokumentasikan kualitas data secara otomatis.

---

## PHASE 8 — Incremental Pipeline & CDC

### Objectives
Memahami cara mengelola perubahan data secara efisien.

### Topics
- Full Refresh.
- Incremental Processing.
- Watermark.
- Timestamp-based Extraction.
- Change Data Capture.
- Log-based CDC.
- Event Streaming.
- Idempotency.
- Upsert.
- Exactly-once vs At-least-once concepts.

### Tools
- PostgreSQL.
- Debezium.
- Apache Kafka.
- Python.

### Practical
- Membuat perubahan data pada sumber.
- Menangkap perubahan.
- Mengirim perubahan ke database tujuan.
- Menangani duplicate events.
- Menguji incremental load.

### Completion Criteria
Memahami dan mampu membangun incremental pipeline sederhana.

---

## PHASE 9 — Workflow Orchestration & Automation

### Objectives
Mengotomatisasi proses data engineering.

### Topics
- Workflow.
- DAG.
- Task Dependencies.
- Scheduling.
- Retries.
- Failure Handling.
- Logging.
- Monitoring.
- Pipeline Observability.
- Notifications.

### Tools
- Apache Airflow.
- Python.
- Docker.
- Git.

### Practical
Membangun workflow:

```text
Extract
   |
   v
Validate
   |
   v
Load Bronze
   |
   v
Transform Silver
   |
   v
Build Gold
   |
   v
Data Quality Tests
```

### Completion Criteria
Mampu menjalankan pipeline terjadwal dan menangani kegagalan proses.

---

## PHASE 10 — Enterprise-Inspired Data Platform

### Objectives
Membangun platform Data Engineering end-to-end.

### Architecture

```text
                  DATA SOURCES
                       |
          +------------+------------+
          |            |            |
      PostgreSQL    SQLite        MySQL
          |            |            |
          +------------+------------+
                       |
                 INGESTION LAYER
                       |
                  RAW / BRONZE
                       |
                TRANSFORMATION
                       |
                 CLEANED / SILVER
                       |
                   DATA MODEL
                       |
                 BUSINESS / GOLD
                       |
               +-------+-------+
               |               |
              BI             AI / ML
```

### Enterprise Components
- Database Management.
- Data Ingestion.
- Data Transformation.
- Data Modeling.
- Data Quality.
- Data Governance.
- Data Security.
- Orchestration.
- Monitoring.
- Observability.
- CI/CD.
- Documentation.

### Final Project
**Multi-DBMS Enterprise Data Integration Platform**

Membangun platform yang:
1. Mengambil data dari berbagai DBMS.
2. Menyimpan raw data.
3. Melakukan standardisasi.
4. Mengelola kualitas data.
5. Melakukan transformation.
6. Menghasilkan analytical data mart.
7. Menjalankan pipeline otomatis.
8. Menyediakan dokumentasi dan monitoring.

---

# 5. Project Progression

| Project | Fokus | Phase |
|---|---|---|
| SQL Exploration | SQL fundamentals | 0–1 |
| Olist SQL Analytics | Business SQL | 1 |
| Database Design Lab | Database engineering | 2 |
| Multi-DBMS Comparison | DBMS differences | 3 |
| Python DB Extractor | Connectivity | 4 |
| Multi-DBMS Pipeline | Data integration | 5 |
| E-Commerce Data Warehouse | Data modeling | 6 |
| Data Quality Framework | Data quality | 7 |
| CDC Pipeline | Incremental processing | 8 |
| Automated Data Pipeline | Orchestration | 9 |
| Enterprise Data Platform | End-to-end engineering | 10 |

---

# 6. Recommended Learning Strategy

## Prinsip pembelajaran

1. Understand before implementing.
2. SQL before automation.
3. Database fundamentals before multi-DBMS.
4. Manual pipeline before orchestration.
5. Batch before CDC.
6. Data Quality from the beginning.
7. Build incrementally.
8. Test every stage.
9. Document every project.
10. Use Git for version control.

## Prioritas Teknologi

**Must Learn**
- PostgreSQL.
- SQL.
- Python.
- Git.
- Docker.
- Database connectivity.
- ETL/ELT fundamentals.

**Learn Next**
- SQLite.
- MySQL.
- SQLAlchemy.
- dbt.
- Airflow.

**Advanced**
- Debezium.
- Kafka.
- Cloud Data Warehouse.
- Lakehouse Architecture.
- CI/CD for Data Engineering.

---

# 7. Progress Tracker

- [ ] Phase 0 — Database Foundation
- [ ] Phase 1 — SQL Zero to Hero
- [ ] Phase 2 — Database Engineering
- [ ] Phase 3 — Multi-DBMS Fundamentals
- [ ] Phase 4 — Database Connectivity & Extraction
- [ ] Phase 5 — Data Integration & ETL/ELT
- [ ] Phase 6 — Data Warehouse & Modeling
- [ ] Phase 7 — Data Quality & Governance
- [ ] Phase 8 — Incremental Pipeline & CDC
- [ ] Phase 9 — Orchestration & Automation
- [ ] Phase 10 — Enterprise-Inspired Data Platform

---

# 8. Final Learning Outcome

Setelah menyelesaikan roadmap ini, target kompetensinya adalah:

- Memahami berbagai relational DBMS.
- Menulis SQL untuk kebutuhan operasional dan analitik.
- Mengakses database melalui Python.
- Mengintegrasikan berbagai sumber data.
- Membangun ETL/ELT pipeline.
- Mengelola data quality.
- Mendesain analytical data warehouse.
- Memahami CDC dan incremental processing.
- Mengotomatisasi workflow.
- Membangun Data Platform end-to-end.

**Final Positioning:**

Junior Data Engineer — Database & Pipeline Engineering

**Core Identity:**

Build systems. Move data. Automate intelligence.
