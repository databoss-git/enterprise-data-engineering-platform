# Industry-Grade SQL & Multi-DBMS Data Engineering Case Studies

**Project:** Enterprise Data Engineering Training  
**Version:** 1.0  
**Level:** Beginner → Intermediate → Advanced  
**Approach:** Business-Driven, Production-Inspired  
**Primary Role:** Junior Data Engineer  
**Database:** PostgreSQL, MySQL, SQLite  
**Supporting Tools:** Python, DBeaver, pgAdmin, Airbyte, dbt, Docker

---

# 1. Project Overview

## 1.1 Business Scenario

Kamu bekerja sebagai Junior Data Engineer di sebuah perusahaan e-commerce bernama **Nusantara Commerce**.

Perusahaan memiliki beberapa departemen:

- Sales
- Marketing
- Customer Relationship Management (CRM)
- Finance
- Product Management
- Data Analytics & Business Intelligence

Masing-masing departemen menggunakan sistem database berbeda.

Masalah utama perusahaan adalah data tersebar di berbagai sistem sehingga manajemen kesulitan mendapatkan laporan bisnis yang konsisten.

### Existing Infrastructure

| System | Database | Business Domain |
|---|---|---|
| E-commerce Platform | PostgreSQL | Orders, Customers, Products |
| Marketing Platform | MySQL | Campaigns, Ads, Marketing Cost |
| Customer Application | SQLite | User Activity, App Events |
| Data Warehouse | PostgreSQL | Centralized Analytics |

### Business Problems

1. Sales dan Marketing mempunyai data pelanggan yang berbeda.
2. Finance kesulitan melakukan rekonsiliasi transaksi.
3. Marketing tidak mengetahui kontribusi campaign terhadap penjualan.
4. Data Analytics membutuhkan proses pengumpulan data manual.
5. Tidak tersedia mekanisme data quality validation.
6. Laporan bisnis tidak selalu konsisten.
7. Proses pengambilan data belum terotomatisasi.

### Engineering Objective

Membangun sistem integrasi data yang mampu:

- Mengumpulkan data dari berbagai DBMS.
- Membersihkan dan menstandarkan data.
- Mengintegrasikan data lintas departemen.
- Menyediakan data yang dapat dipercaya.
- Mengotomatisasi proses ETL/ELT.
- Mendukung kebutuhan analytics dan reporting.

---

# 2. PHASE 0 — Database Foundation

**Objective:** Memahami bagaimana database dirancang dan digunakan dalam sistem perusahaan.

## Case Study 0.1 — E-Commerce Database Architecture

### Business Context

Tim Engineering menerima tugas untuk memeriksa database e-commerce sebelum membangun data pipeline.

Database mempunyai beberapa tabel:

- customers
- orders
- order_items
- products
- payments
- reviews

### Business Problem

Tim Data Analytics menemukan bahwa laporan jumlah pelanggan berbeda antara sistem Sales dan Finance.

Engineering diminta memeriksa struktur database dan hubungan antartabel.

### Technical Tasks

**Task 1 — Database Exploration**

- Identifikasi database.
- Identifikasi schema.
- Identifikasi seluruh tabel.
- Periksa jumlah record.
- Periksa tipe data setiap kolom.

**Task 2 — Data Modeling**

Identifikasi:

- Primary Key (identitas unik setiap record).
- Foreign Key (hubungan antartabel).
- One-to-One Relationship.
- One-to-Many Relationship.
- Many-to-Many Relationship.
- NULL values.
- Duplicate records.

**Task 3 — Data Grain**

Tentukan tingkat detail setiap tabel.

Contoh:

| Table | Grain |
|---|---|
| customers | One row per customer |
| orders | One row per order |
| order_items | One row per product within an order |
| payments | One row per payment transaction |
| reviews | One row per customer review |

### Business Questions

1. Apakah satu pelanggan dapat mempunyai banyak order?
2. Apakah satu order dapat mempunyai banyak produk?
3. Apakah satu order dapat mempunyai beberapa transaksi pembayaran?
4. Apakah customer_id dapat bernilai NULL?
5. Bagaimana mendeteksi record yang tidak mempunyai relasi valid?

### Deliverables

- Database inventory.
- ERD (Entity Relationship Diagram).
- Data dictionary.
- Database relationship documentation.
- Data profiling report.

### Acceptance Criteria

- Seluruh tabel berhasil diidentifikasi.
- Primary Key dan Foreign Key terdokumentasi.
- Grain setiap tabel dapat dijelaskan.
- Relasi antartabel dapat dibuktikan.

---

# 3. PHASE 1 — SQL Fundamentals

**Objective:** Menggunakan SQL untuk menjawab kebutuhan operasional bisnis.

## Case Study 1.1 — Order Monitoring

### Business Context

Departemen Sales membutuhkan laporan order harian.

Sales Manager ingin mengetahui order yang:

- Sudah selesai.
- Masih diproses.
- Dibatalkan.
- Belum dibayar.

### Business Problem

Tim Sales masih memeriksa transaksi satu per satu melalui aplikasi e-commerce.

Mereka membutuhkan laporan operasional yang dapat diperbarui menggunakan SQL.

### Technical Tasks

**Task 1 — SELECT**

Menampilkan:

- Order ID.
- Customer ID.
- Order Date.
- Order Status.
- Payment Status.

**Task 2 — WHERE**

Filter order berdasarkan status.

**Task 3 — ORDER BY**

Mengurutkan transaksi berdasarkan tanggal terbaru.

**Task 4 — LIMIT**

Mengambil 100 transaksi terbaru.

**Task 5 — DISTINCT**

Mengidentifikasi seluruh status order yang tersedia.

### Business Questions

1. Berapa order yang belum selesai?
2. Berapa order yang dibatalkan?
3. Siapa pelanggan yang melakukan order terbaru?
4. Bagaimana mengidentifikasi transaksi yang belum dibayar?
5. Bagaimana menampilkan order pada periode tertentu?

### Deliverables

- Daily Order Monitoring SQL.
- Unpaid Order Report.
- Cancelled Order Report.
- Order Status Summary.

### Acceptance Criteria

- Filter menghasilkan record yang sesuai.
- Tanggal ditampilkan dengan format konsisten.
- Tidak ada duplikasi akibat query.
- Query dapat dijalankan ulang untuk periode berbeda.

---

## Case Study 1.2 — Customer Purchase Monitoring

### Business Context

Departemen CRM ingin mengetahui pelanggan yang aktif melakukan pembelian.

### Business Problem

Perusahaan mempunyai ribuan pelanggan, tetapi belum mengetahui siapa yang pernah melakukan transaksi dan siapa yang belum pernah membeli.

### Technical Tasks

- Menggunakan SELECT.
- Menggunakan WHERE.
- Menggunakan AND dan OR.
- Menggunakan IN.
- Menggunakan BETWEEN.
- Menggunakan LIKE.
- Menggunakan IS NULL dan IS NOT NULL.

### Business Questions

1. Siapa pelanggan yang belum pernah membeli?
2. Siapa pelanggan yang melakukan pembelian dalam 30 hari terakhir?
3. Siapa pelanggan yang mempunyai lebih dari satu order?
4. Siapa pelanggan dengan alamat email tidak tersedia?
5. Bagaimana menemukan pelanggan berdasarkan pola nama?

### Deliverables

- Customer Activity Report.
- Inactive Customer List.
- Customer Data Completeness Report.

### Acceptance Criteria

- Kondisi filter sesuai kebutuhan CRM.
- NULL tidak diperlakukan sebagai string kosong.
- Periode tanggal menggunakan batas yang benar.
- Hasil dapat digunakan sebagai input segmentasi pelanggan.

---

# 4. PHASE 2 — Relational SQL

**Objective:** Menggabungkan data dari beberapa tabel untuk menghasilkan informasi bisnis.

## Case Study 2.1 — Customer Order Analysis

### Business Context

Sales Manager membutuhkan laporan transaksi lengkap dengan informasi pelanggan.

### Business Problem

Informasi pelanggan dan transaksi berada dalam tabel berbeda.

Tim Analytics tidak dapat menghasilkan laporan lengkap hanya dengan membaca tabel orders.

### Technical Tasks

**Task 1 — INNER JOIN**

Menggabungkan:

- customers
- orders

Tujuan: Menampilkan transaksi yang mempunyai pelanggan terkait.

**Task 2 — LEFT JOIN**

Menampilkan seluruh pelanggan termasuk yang belum pernah melakukan transaksi.

**Task 3 — Anti Join**

Mengidentifikasi pelanggan tanpa transaksi.

**Task 4 — FULL OUTER JOIN**

Membandingkan dua dataset yang mungkin mempunyai record tidak berpasangan.

**Task 5 — UNION ALL**

Menggabungkan transaksi dari dua sumber dengan struktur kolom yang kompatibel.

### Business Questions

1. Siapa pelanggan yang sudah melakukan transaksi?
2. Siapa pelanggan yang belum pernah membeli?
3. Apakah terdapat transaksi dengan customer_id yang tidak ditemukan?
4. Bagaimana menggabungkan transaksi dari dua platform?
5. Apa perbedaan INNER JOIN dan LEFT JOIN terhadap jumlah record?

### Deliverables

- Customer Order Dataset.
- Customers Without Orders Report.
- Orphan Transaction Report.
- Multi-Source Transaction Dataset.

### Acceptance Criteria

- Join key benar.
- Tidak terjadi fan-out akibat relasi yang tidak dipahami.
- Jumlah record sebelum dan sesudah JOIN dapat dijelaskan.
- Record yang tidak memiliki pasangan dapat diidentifikasi.

---

## Case Study 2.2 — Product Sales Performance

### Business Context

Departemen Product ingin mengetahui produk yang memberikan kontribusi penjualan terbesar.

### Business Problem

Data produk dan transaksi berada di tabel berbeda.

Manajemen membutuhkan informasi produk, kuantitas terjual, dan nilai penjualan.

### Technical Tasks

- INNER JOIN products dan order_items.
- JOIN order_items dengan orders.
- Menghitung quantity.
- Menghitung revenue.
- Menggunakan GROUP BY.
- Menggunakan HAVING.
- Menggunakan COUNT DISTINCT.

### Business Questions

1. Produk apa yang paling banyak terjual?
2. Produk apa yang menghasilkan revenue terbesar?
3. Berapa jumlah order untuk setiap produk?
4. Berapa pelanggan unik yang membeli produk tertentu?
5. Produk apa yang belum pernah terjual?

### Deliverables

- Product Performance Report.
- Top Selling Products.
- Product Revenue Analysis.
- Unsold Product Report.

### Acceptance Criteria

- Revenue dihitung berdasarkan definisi bisnis yang disepakati.
- Tidak terjadi penghitungan order berulang.
- Produk tanpa transaksi tetap dapat dianalisis.
- Hasil dapat direkonsiliasi dengan laporan Sales.

---

# 5. PHASE 3 — Analytical SQL

**Objective:** Mengubah data transaksi menjadi informasi untuk pengambilan keputusan.

## Case Study 3.1 — Monthly Sales Performance

### Business Context

CEO meminta laporan performa penjualan bulanan.

### Business Problem

Manajemen menerima laporan transaksi mentah dan kesulitan memahami perkembangan bisnis.

### Technical Tasks

**Aggregation**

- COUNT()
- SUM()
- AVG()
- MIN()
- MAX()

**Grouping**

- GROUP BY.
- HAVING.
- GROUP BY dengan beberapa kolom.

**Conditional Logic**

- CASE WHEN.
- COALESCE.
- NULLIF.

**Date Analysis**

- DATE_TRUNC.
- EXTRACT.
- Date filtering.

### Business Questions

1. Berapa total revenue setiap bulan?
2. Berapa jumlah order setiap bulan?
3. Berapa rata-rata nilai transaksi?
4. Bulan apa yang menghasilkan revenue tertinggi?
5. Berapa transaksi yang dibatalkan?
6. Bagaimana mengelompokkan order berdasarkan kategori nilai transaksi?

### Deliverables

- Monthly Sales Report.
- Revenue Summary.
- Average Order Value Report.
- Order Segmentation Report.

### Acceptance Criteria

- Periode pelaporan konsisten.
- Revenue menggunakan definisi yang benar.
- Order cancelled tidak tercampur dengan completed orders.
- Hasil agregasi dapat diverifikasi terhadap data transaksi.

---

## Case Study 3.2 — Customer Segmentation

### Business Context

Tim CRM ingin mengelompokkan pelanggan berdasarkan perilaku pembelian.

### Business Problem

Perusahaan melakukan promosi yang sama kepada semua pelanggan.

Strategi ini tidak efisien karena pelanggan mempunyai perilaku pembelian berbeda.

### Technical Tasks

Membangun segmentasi sederhana menggunakan SQL.

Contoh segmentasi:

| Segment | Business Definition |
|---|---|
| High Value | Total spending >= Rp10 juta |
| Medium Value | Rp2 juta - Rp9.999.999 |
| Low Value | Below Rp2 juta |
| Inactive | No purchase within defined period |
| New Customer | First purchase within defined period |

### Business Questions

1. Siapa pelanggan dengan total pembelian terbesar?
2. Siapa pelanggan yang sudah lama tidak bertransaksi?
3. Berapa rata-rata pengeluaran pelanggan?
4. Siapa pelanggan baru?
5. Berapa jumlah pelanggan dalam setiap segmen?

### Technical Requirements

- GROUP BY.
- CASE WHEN.
- COUNT DISTINCT.
- Aggregate Functions.
- Date Functions.
- CTE.

### Deliverables

- Customer Segmentation Dataset.
- Customer Value Report.
- Inactive Customer Report.
- CRM Targeting Dataset.

### Acceptance Criteria

- Setiap pelanggan hanya mempunyai satu segment berdasarkan aturan yang disepakati.
- Definisi segment terdokumentasi.
- Pelanggan tanpa transaksi tidak salah diklasifikasikan.
- Hasil dapat digunakan oleh tim CRM.

---

# 6. PHASE 4 — Advanced SQL

**Objective:** Mengembangkan query kompleks untuk kebutuhan analytics dan data processing.

## Case Study 4.1 — Latest Transaction Detection

### Business Context

Finance menerima transaksi dari beberapa sumber dan membutuhkan informasi transaksi terbaru setiap pelanggan.

### Business Problem

Satu pelanggan dapat mempunyai banyak transaksi.

Tim Finance kesulitan mengidentifikasi transaksi terbaru tanpa menghapus histori transaksi.

### Technical Tasks

Menggunakan:

- CTE (Common Table Expression).
- Subquery.
- ROW_NUMBER().
- RANK().
- DENSE_RANK().
- PARTITION BY.
- ORDER BY.

### Business Questions

1. Apa transaksi terbaru setiap pelanggan?
2. Siapa pelanggan dengan transaksi terbanyak?
3. Bagaimana menemukan transaksi duplikat?
4. Bagaimana mengambil satu record terbaru ketika terdapat beberapa record?
5. Bagaimana mempertahankan histori transaksi?

### Deliverables

- Latest Customer Transaction.
- Duplicate Transaction Report.
- Customer Transaction Ranking.

### Acceptance Criteria

- Ranking dilakukan dalam partition yang benar.
- Timestamp digunakan sebagai dasar pengurutan.
- Tie-breaking menggunakan kolom tambahan yang stabil.
- Tidak ada histori transaksi yang dihapus.

---

## Case Study 4.2 — Month-over-Month Revenue Analysis

### Business Context

Manajemen ingin mengetahui apakah revenue meningkat atau menurun dibandingkan bulan sebelumnya.

### Business Problem

Laporan bulanan hanya menunjukkan revenue saat ini tanpa konteks perubahan performa.

### Technical Tasks

Menggunakan:

- CTE.
- SUM().
- LAG().
- LEAD().
- Window Functions.
- Percentage Calculation.

### Business Questions

1. Berapa revenue bulan ini?
2. Berapa revenue bulan sebelumnya?
3. Berapa persentase pertumbuhan revenue?
4. Bulan apa yang mengalami penurunan?
5. Bagaimana mendeteksi tren pertumbuhan?

### Calculation

```sql
revenue_growth =
(
    current_revenue - previous_revenue
)
/
NULLIF(previous_revenue, 0) * 100
```

### Deliverables

- Monthly Revenue Trend.
- Month-over-Month Growth Report.
- Revenue Decline Detection.

### Acceptance Criteria

- Perhitungan menggunakan periode yang berurutan.
- Pembagian dengan nol ditangani.
- Bulan pertama tidak menghasilkan growth palsu.
- Missing months ditangani sesuai definisi bisnis.

---

## Case Study 4.3 — Data Consolidation

### Business Context

Perusahaan mempunyai dua platform penjualan.

Platform A menggunakan PostgreSQL, sedangkan Platform B menggunakan MySQL.

### Business Problem

Manajemen membutuhkan laporan gabungan dari kedua platform.

### Technical Tasks

- UNION ALL.
- CTE.
- CASE.
- COALESCE.
- Data type casting.
- Column standardization.

### Business Questions

1. Berapa total transaksi kedua platform?
2. Apakah format tanggal sama?
3. Apakah currency menggunakan satu standar?
4. Apakah order status memiliki definisi yang sama?
5. Bagaimana mengidentifikasi asal setiap transaksi?

### Deliverables

- Consolidated Sales Dataset.
- Source System Mapping.
- Standardized Transaction Schema.

### Acceptance Criteria

- Struktur kolom konsisten.
- Sumber data dapat dilacak.
- Tidak ada record yang hilang tanpa penjelasan.
- Perbedaan format data terdokumentasi.

---

# 7. PHASE 5 — SQL for Data Engineering

**Objective:** Menggunakan SQL dalam proses data engineering yang menyerupai lingkungan produksi.

## Case Study 5.1 — Data Cleaning Pipeline

### Business Context

Data Engineer menerima data pelanggan dari beberapa sistem.

Data mengandung:

- NULL values.
- Duplicate records.
- Invalid email.
- Inconsistent phone numbers.
- Inconsistent customer names.
- Invalid timestamps.

### Business Problem

Data Analytics tidak dapat menggunakan data mentah karena kualitasnya belum terjamin.

### Technical Tasks

**Data Profiling**

- COUNT().
- COUNT DISTINCT.
- NULL detection.
- Duplicate detection.
- Value distribution.

**Data Cleaning**

- TRIM().
- LOWER().
- UPPER().
- COALESCE().
- NULLIF().
- CASE WHEN.
- CAST().

**Deduplication**

- ROW_NUMBER().
- PARTITION BY.
- Deterministic ordering.

### Business Questions

1. Berapa persentase data pelanggan yang tidak mempunyai email?
2. Berapa record duplikat?
3. Bagaimana menstandarkan nomor telepon?
4. Bagaimana menentukan record pelanggan yang dipertahankan?
5. Bagaimana menangani invalid records?

### Deliverables

- Raw Data Profiling Report.
- Data Cleaning SQL.
- Deduplication Logic.
- Data Quality Report.

### Acceptance Criteria

- Raw data tetap dipertahankan.
- Cleaning rules terdokumentasi.
- Duplicate handling deterministik.
- Invalid records tidak dihapus diam-diam.
- Data quality metrics tersedia.

---

## Case Study 5.2 — Incremental Data Loading

### Business Context

Database e-commerce menerima ribuan transaksi setiap hari.

Data Warehouse perlu diperbarui tanpa memuat ulang seluruh data.

### Business Problem

Full refresh membutuhkan waktu dan resource yang semakin besar.

Data Engineer diminta membangun incremental loading.

### Technical Tasks

- Identify new records.
- Identify updated records.
- Watermark strategy.
- Timestamp filtering.
- INSERT.
- UPDATE.
- UPSERT.
- PostgreSQL ON CONFLICT.
- MERGE pada DBMS yang mendukungnya.

### Business Questions

1. Bagaimana mengidentifikasi record baru?
2. Bagaimana mendeteksi record yang mengalami perubahan?
3. Bagaimana mencegah duplicate loading?
4. Bagaimana menangani kegagalan proses?
5. Bagaimana memproses ulang data yang gagal?

### Deliverables

- Incremental Load SQL.
- Watermark Tracking.
- Upsert Logic.
- Load Audit Table.

### Acceptance Criteria

- Record baru berhasil dimuat.
- Record yang berubah berhasil diperbarui.
- Proses dapat dijalankan ulang tanpa duplikasi.
- Watermark tidak maju sebelum batch berhasil.
- Failed batches dapat diidentifikasi.

---

## Case Study 5.3 — Bronze, Silver, Gold Architecture

### Business Context

Perusahaan ingin mempunyai Data Warehouse terpusat.

### Business Problem

Data dari berbagai sistem belum mempunyai standar pemrosesan.

### Technical Architecture

**Bronze Layer — Raw Data**

Menyimpan data dari sumber asli.

Contoh:

- bronze.orders
- bronze.customers
- bronze.marketing_campaigns
- bronze.app_events

Requirements:

- Preserve source data.
- Record ingestion timestamp.
- Maintain source identifiers.
- Preserve lineage.

**Silver Layer — Cleaned Data**

Melakukan:

- Data cleaning.
- Deduplication.
- Standardization.
- Data type validation.
- Referential integrity validation.

Contoh:

- silver.orders
- silver.customers
- silver.products
- silver.campaigns

**Gold Layer — Business Ready Data**

Menyediakan dataset untuk kebutuhan bisnis.

Contoh:

- gold.monthly_sales
- gold.customer_lifetime_value
- gold.campaign_performance
- gold.product_performance

### Business Questions

1. Bagaimana menjaga raw data tetap tersedia?
2. Bagaimana memastikan data Silver sudah valid?
3. Bagaimana memastikan Gold mempunyai definisi bisnis yang konsisten?
4. Bagaimana melakukan backfill?
5. Bagaimana melakukan perubahan transformation tanpa merusak histori?

### Deliverables

- Medallion Architecture.
- SQL Transformation.
- Data Lineage Documentation.
- Data Quality Tests.
- Gold Business Dataset.

### Acceptance Criteria

- Setiap layer mempunyai tanggung jawab yang jelas.
- Data dapat ditelusuri ke sumber.
- Transformation dapat dijalankan ulang.
- Data Gold sesuai definisi bisnis.

---

# 8. PHASE 6 — Multi-DBMS Data Integration

**Objective:** Mengintegrasikan beberapa DBMS menjadi satu data platform.

## Case Study 6.1 — PostgreSQL E-Commerce Extraction

### Source System

PostgreSQL.

### Business Domain

Sales dan E-Commerce.

### Dataset

Olist Brazilian E-Commerce Dataset.

### Business Problem

Manajemen ingin menggabungkan informasi pelanggan, transaksi, pembayaran, produk, dan pengiriman.

### Technical Tasks

- Connect PostgreSQL.
- Inspect database schema.
- Extract relational tables.
- Analyze PK/FK.
- Build extraction queries.
- Validate extracted records.
- Store source metadata.

### Business Questions

1. Berapa total order?
2. Berapa total customer?
3. Bagaimana hubungan order dan payment?
4. Bagaimana hubungan order dan order_items?
5. Berapa order yang mengalami keterlambatan pengiriman?

### Deliverables

- PostgreSQL Extraction Script.
- Source Schema Documentation.
- Extraction Audit Report.

---

## Case Study 6.2 — MySQL Marketing Integration

### Source System

MySQL.

### Business Domain

Digital Marketing.

### Example Tables

- campaigns
- ad_platforms
- ad_performance
- marketing_costs
- campaign_conversions

### Business Problem

Marketing menggunakan sistem berbeda dari E-Commerce.

Manajemen ingin mengetahui kontribusi iklan terhadap penjualan.

### Technical Tasks

- Connect MySQL.
- Extract campaign data.
- Standardize campaign identifiers.
- Normalize date formats.
- Standardize currency.
- Load data into Bronze.

### Business Questions

1. Berapa biaya iklan setiap campaign?
2. Berapa jumlah klik dan impressions?
3. Berapa conversion setiap campaign?
4. Campaign mana yang memiliki biaya tertinggi?
5. Bagaimana menghubungkan campaign dengan transaksi?

### Deliverables

- MySQL Extraction Pipeline.
- Marketing Dataset.
- Campaign Standardization Rules.

---

## Case Study 6.3 — SQLite Application Data Integration

### Source System

SQLite.

### Business Domain

Customer Application.

### Example Tables

- app_users
- user_sessions
- app_events
- product_views
- cart_events

### Business Problem

Tim Product ingin memahami aktivitas pengguna sebelum melakukan pembelian.

### Technical Tasks

- Connect SQLite.
- Inspect application schema.
- Extract user events.
- Normalize event timestamps.
- Handle missing user identifiers.
- Load application events into Bronze.

### Business Questions

1. Berapa pengguna aktif?
2. Berapa pengguna yang melihat produk?
3. Berapa pengguna yang memasukkan produk ke cart?
4. Berapa pengguna yang menyelesaikan pembelian?
5. Pada tahap mana pengguna paling banyak meninggalkan proses pembelian?

### Deliverables

- SQLite Extraction Pipeline.
- Application Activity Dataset.
- User Activity Analysis.

---

# 9. PHASE 7 — Cross-Database Integration

## Case Study 7.1 — Unified Customer Data Platform

### Business Context

Perusahaan mempunyai customer information dari:

- PostgreSQL E-Commerce.
- MySQL Marketing.
- SQLite Application.

### Business Problem

Satu pelanggan dapat mempunyai identitas berbeda di setiap sistem.

Contoh:

| Source | Customer Identifier |
|---|---|
| PostgreSQL | customer_id |
| MySQL | customer_email |
| SQLite | app_user_id |

Tim CRM ingin membangun satu pandangan pelanggan.

### Technical Tasks

1. Extract customer data from all sources.
2. Standardize email and phone numbers.
3. Create source-to-canonical mapping.
4. Identify duplicate identities.
5. Build customer master dataset.
6. Maintain source identifiers.

### Business Questions

1. Apakah satu email digunakan di beberapa platform?
2. Bagaimana mengidentifikasi customer yang sama?
3. Bagaimana menangani pelanggan tanpa email?
4. Bagaimana menjaga hubungan antara source ID dan canonical ID?

### Deliverables

- Unified Customer Dataset.
- Customer Identity Mapping.
- Data Matching Report.
- Data Quality Report.

### Acceptance Criteria

- Source identifiers tetap dipertahankan.
- Matching rules terdokumentasi.
- Ambiguous matches tidak digabungkan secara otomatis.
- Customer master dapat ditelusuri ke sumbernya.

---

## Case Study 7.2 — Omnichannel Marketing Attribution

### Business Context

Marketing menginvestasikan anggaran pada berbagai platform.

Manajemen ingin mengetahui hubungan antara biaya iklan, aktivitas pengguna, dan transaksi.

### Business Problem

Data iklan, aktivitas aplikasi, dan transaksi tersimpan pada database berbeda.

Tidak tersedia laporan terintegrasi untuk mengevaluasi efektivitas marketing.

### Technical Tasks

Integrasikan:

- Marketing Campaigns.
- Ad Performance.
- Application Events.
- E-Commerce Orders.
- Payment Transactions.

Bangun Gold Dataset untuk:

- Marketing Spend.
- Impressions.
- Clicks.
- Conversions.
- Attributed Revenue.
- Return on Ad Spend (ROAS).

### Business Questions

1. Campaign mana yang menghasilkan revenue tertinggi?
2. Campaign mana yang memiliki ROAS terbaik?
3. Berapa biaya untuk setiap conversion?
4. Bagaimana hubungan aktivitas pengguna dengan transaksi?
5. Apakah terdapat campaign dengan biaya tinggi tetapi conversion rendah?

### Important Business Definitions

- **Impressions:** Jumlah penayangan iklan.
- **Clicks:** Jumlah klik pada iklan.
- **Conversion:** Tindakan yang dianggap sebagai hasil campaign.
- **Marketing Spend:** Biaya yang dikeluarkan untuk campaign.
- **Attributed Revenue:** Revenue yang dikaitkan dengan campaign berdasarkan model atribusi.
- **ROAS:** Revenue yang diatribusikan dibagi biaya iklan.

### Deliverables

- Unified Marketing Dataset.
- Campaign Performance Mart.
- ROAS Report.
- Attribution Documentation.

### Acceptance Criteria

- Revenue tidak dihitung berulang akibat join.
- Attribution model terdokumentasi.
- Marketing spend dapat direkonsiliasi dengan sumber.
- Periode dan currency konsisten.

---

# 10. PHASE 8 — Data Quality & Reliability

## Case Study 8.1 — Data Quality Monitoring

### Business Context

Data Analytics melaporkan bahwa jumlah transaksi di dashboard berbeda dengan sistem operasional.

### Business Problem

Tidak tersedia mekanisme untuk memastikan kualitas data sebelum digunakan.

### Technical Tasks

Implementasi pemeriksaan:

| Quality Dimension | Example Test |
|---|---|
| Completeness | customer_id tidak boleh NULL |
| Uniqueness | order_id harus unik |
| Validity | order_status harus sesuai daftar valid |
| Consistency | currency harus konsisten |
| Accuracy | total pembayaran sesuai sumber |
| Referential Integrity | order harus mempunyai customer valid |
| Timeliness | data harus tersedia sesuai SLA |

### Business Questions

1. Berapa record yang gagal validasi?
2. Apakah primary key mengalami duplikasi?
3. Apakah ada transaksi tanpa customer?
4. Apakah data terlambat masuk?
5. Bagaimana menangani data yang gagal validasi?

### Deliverables

- Data Quality Rules.
- Validation SQL.
- Failed Record Report.
- Quality Metrics.
- Data Quality Dashboard.

### Acceptance Criteria

- Setiap test mempunyai definisi yang jelas.
- Failed records dapat ditelusuri.
- Kegagalan kritis dapat menghentikan pipeline.
- Data quality results tercatat untuk setiap batch.

---

## Case Study 8.2 — Pipeline Observability

### Business Context

Data Warehouse harus diperbarui secara berkala.

### Business Problem

Pipeline terkadang gagal tanpa diketahui tim Data Engineering.

### Technical Tasks

Monitoring:

- Pipeline execution status.
- Execution duration.
- Records extracted.
- Records loaded.
- Failed records.
- Last successful run.
- Data freshness.
- Retry count.

### Business Questions

1. Pipeline mana yang gagal?
2. Kapan pipeline terakhir berhasil?
3. Berapa lama proses extraction?
4. Apakah jumlah record berubah secara tidak wajar?
5. Bagaimana mendeteksi data yang terlambat?

### Deliverables

- Pipeline Execution Log.
- Data Freshness Report.
- Failure Monitoring.
- Operational Metrics.

### Acceptance Criteria

- Setiap pipeline run mempunyai ID unik.
- Status proses tercatat.
- Kegagalan dapat ditelusuri.
- Retry tidak menghasilkan duplikasi.

---

# 11. PHASE 9 — Orchestration & Automation

## Case Study 9.1 — Automated Data Pipeline

### Business Context

Perusahaan membutuhkan pembaruan data warehouse setiap hari.

### Business Problem

Data Engineer masih menjalankan extraction dan transformation secara manual.

### Technical Tasks

Implementasi:

- Python extraction.
- Airbyte ingestion.
- dbt transformation.
- Pipeline orchestration.
- Scheduling.
- Dependency management.
- Retry mechanism.

### Pipeline Workflow

```text
PostgreSQL ──┐
MySQL ───────┼──> Ingestion
SQLite ──────┘
                  |
                  v
             Bronze Layer
                  |
                  v
           Data Validation
                  |
                  v
            Silver Layer
                  |
                  v
           dbt Transformation
                  |
                  v
              Gold Layer
                  |
                  v
          Analytics / BI
```

### Business Questions

1. Bagaimana menjalankan pipeline otomatis?
2. Bagaimana menentukan urutan proses?
3. Bagaimana menjalankan ulang proses yang gagal?
4. Bagaimana memastikan transformation tidak berjalan sebelum ingestion selesai?
5. Bagaimana mengelola konfigurasi dan credentials?

### Deliverables

- Automated Pipeline.
- Orchestration Workflow.
- Scheduling Configuration.
- Pipeline Documentation.

### Acceptance Criteria

- Pipeline dapat berjalan tanpa intervensi manual.
- Dependency antarproses benar.
- Failed task dapat diidentifikasi.
- Retry dan rerun aman terhadap duplikasi.
- Credentials tidak disimpan dalam source code.

---

# 12. PHASE 10 — Performance & Security

## Case Study 10.1 — Database Performance Optimization

### Business Context

Jumlah transaksi perusahaan meningkat secara signifikan.

### Business Problem

Query laporan penjualan membutuhkan waktu terlalu lama.

### Technical Tasks

- EXPLAIN.
- EXPLAIN ANALYZE.
- Indexing.
- Query optimization.
- Join optimization.
- Partitioning concepts.
- Query plan analysis.

### Business Questions

1. Query mana yang paling lambat?
2. Apakah database melakukan sequential scan?
3. Apakah index dapat meningkatkan performa?
4. Apakah JOIN menghasilkan terlalu banyak record?
5. Bagaimana mengukur dampak optimasi?

### Deliverables

- Query Performance Report.
- Before-and-After Benchmark.
- Indexing Strategy.
- Optimization Documentation.

### Acceptance Criteria

- Query plan dianalisis.
- Optimasi mempunyai hasil pengukuran.
- Hasil query sebelum dan sesudah optimasi tetap sama.
- Index dibuat berdasarkan kebutuhan akses, bukan secara sembarangan.

---

## Case Study 10.2 — Data Security & Access Control

### Business Context

Database perusahaan menyimpan informasi pelanggan dan transaksi keuangan.

### Business Problem

Tidak semua departemen boleh mengakses seluruh informasi.

### Technical Tasks

- Database users.
- Roles.
- GRANT.
- REVOKE.
- Least privilege.
- Schema-level permissions.
- Sensitive data handling.
- Credential management.

### Access Matrix

| Role | Bronze | Silver | Gold |
|---|---|---|---|
| Data Engineer | Read/Write | Read/Write | Controlled Write |
| Data Analyst | Restricted Read | Read | Read |
| Marketing Analyst | No Direct Access | Restricted Read | Read |
| Finance Analyst | No Direct Access | Restricted Read | Read |
| Administrator | Full Control | Full Control | Full Control |

### Business Questions

1. Siapa yang boleh membaca data pelanggan?
2. Siapa yang boleh mengubah data?
3. Bagaimana membatasi akses terhadap informasi sensitif?
4. Bagaimana melakukan credential rotation?
5. Bagaimana mencatat aktivitas akses?

### Deliverables

- Role-Based Access Control (RBAC).
- Database Permission Matrix.
- Security Documentation.
- Access Audit Log.

### Acceptance Criteria

- User hanya memperoleh akses sesuai tanggung jawabnya.
- Credentials tidak di-hardcode.
- Sensitive data dibatasi.
- Perubahan permission dapat diaudit.

---

# 13. Final Capstone — Enterprise Multi-DBMS Data Platform

## Business Scenario

Nusantara Commerce ingin membangun centralized data platform untuk mendukung seluruh departemen.

Kamu ditugaskan sebagai Junior Data Engineer untuk merancang dan membangun sistem tersebut.

## Source Systems

| Source | DBMS | Data |
|---|---|---|
| E-Commerce | PostgreSQL | Orders, Customers, Products |
| Marketing | MySQL | Campaigns, Ad Performance |
| Application | SQLite | User Activity, Events |
| Warehouse | PostgreSQL | Centralized Data |

## Required Architecture

```text
                 SOURCE SYSTEMS
                       |
          +------------+------------+
          |            |            |
      PostgreSQL     MySQL        SQLite
          |            |            |
          +------------+------------+
                       |
                       v
                DATA INGESTION
                       |
                       v
                 BRONZE LAYER
                       |
                       v
               DATA VALIDATION
                       |
                       v
                 SILVER LAYER
                       |
                       v
               DATA TRANSFORMATION
                       |
                       v
                  GOLD LAYER
                       |
             +---------+---------+
             |         |         |
           Sales    Marketing  Finance
             |         |         |
             +---------+---------+
                       |
                       v
                 BI / Analytics
```

## Final Business Requirements

1. Integrate at least three different DBMS.
2. Build automated extraction.
3. Implement incremental loading.
4. Maintain Bronze, Silver, and Gold layers.
5. Implement SQL transformation.
6. Implement data quality validation.
7. Implement pipeline logging.
8. Implement access control.
9. Optimize important analytical queries.
10. Produce business-ready datasets.

## Final Business Deliverables

| Department | Required Data Product |
|---|---|
| Sales | Monthly Sales Performance |
| Marketing | Campaign Performance & ROAS |
| Finance | Payment Reconciliation |
| Product | Product Performance |
| CRM | Customer Segmentation |
| Management | Executive Business Overview |

## Final Engineering Deliverables

- Architecture Diagram.
- ERD.
- Source Data Dictionary.
- Database Connection Configuration.
- Python Extraction Scripts.
- SQL Transformation.
- dbt Models and Tests.
- Incremental Loading.
- Data Quality Framework.
- Pipeline Orchestration.
- Logging and Monitoring.
- Security and Access Control.
- Technical Documentation.

---

# 14. Project Evaluation Rubric

| Evaluation Area | Weight |
|---|---:|
| Database Fundamentals | 10% |
| SQL Query Engineering | 15% |
| Relational & Analytical SQL | 15% |
| Data Modeling | 10% |
| Data Integration | 15% |
| Data Quality | 10% |
| Pipeline Engineering | 10% |
| Performance & Security | 10% |
| Documentation | 5% |
| **Total** | **100%** |

## Quality Levels

| Score | Level | Description |
|---|---|---|
| Below 50 | Foundation | Basic understanding |
| 50–64 | Developing | Can implement simple solutions |
| 65–74 | Intermediate | Can solve common engineering tasks |
| 75–84 | Job-Ready Foundation | Can build and explain an integrated project |
| 85–94 | Strong | Good engineering practices and validation |
| 95–100 | Excellent | Comprehensive implementation and documentation |

*Penilaian ini merupakan rubrik pembelajaran proyek, bukan standar sertifikasi industri.*

---

# 15. Recommended Repository Structure

```text
sql-data-engineering-case-studies/
│
├── README.md
│
├── docs/
│   ├── business-context.md
│   ├── architecture.md
│   ├── data-dictionary.md
│   ├── erd.md
│   └── data-quality-rules.md
│
├── datasets/
│   ├── olist/
│   └── synthetic/
│
├── phase-00-database-foundation/
│
├── phase-01-sql-fundamentals/
│
├── phase-02-relational-sql/
│
├── phase-03-analytical-sql/
│
├── phase-04-advanced-sql/
│
├── phase-05-sql-data-engineering/
│
├── phase-06-postgresql-integration/
│
├── phase-07-multi-dbms-integration/
│
├── phase-08-data-quality-observability/
│
├── phase-09-orchestration-automation/
│
├── phase-10-performance-security/
│
├── capstone/
│
└── reports/
```

---

# 16. Definition of Done

Setiap Case Study dianggap selesai jika:

- [ ] Business problem dapat dijelaskan.
- [ ] Data requirements telah diidentifikasi.
- [ ] SQL/Python implementation tersedia.
- [ ] Query atau pipeline berhasil dijalankan.
- [ ] Hasil telah divalidasi.
- [ ] Edge cases telah diuji.
- [ ] Dokumentasi teknis tersedia.
- [ ] Business result dapat dijelaskan kepada stakeholder.
- [ ] Source code tersimpan di GitHub.

**Prinsip utama:**

> Industry-grade engineering is not just about making queries work. It is about making data reliable, traceable, maintainable, secure, and useful for business decisions.

**End of Document — Version 1.0**
