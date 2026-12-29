# SQL Zero to Hero — Industry-Oriented Learning Roadmap

**Version:** 1.0  
**Focus:** SQL for Data Analytics & Data Engineering  
**Database engine:** PostgreSQL  
**SQL client:** DBeaver  
**Supporting tool:** `psql` (command line)

---

## 1. Learning Objectives

Roadmap ini dirancang untuk membangun kemampuan SQL dari dasar hingga penerapan dalam pekerjaan data.

Pada akhir pembelajaran, targetnya adalah mampu:

- Memahami struktur database relasional dan hubungan antar tabel.
- Membaca skema database yang belum pernah digunakan.
- Menulis query SQL dari sederhana hingga kompleks.
- Menggabungkan tabel tanpa kehilangan atau menggandakan data secara tidak sengaja.
- Melakukan agregasi dan menghasilkan metrik bisnis.
- Membersihkan, memvalidasi, dan mentransformasi data.
- Memahami pola SQL yang digunakan dalam pipeline Data Engineering.
- Menjelaskan alasan teknis di balik query yang dibuat.

**Prinsip belajar:** jangan hanya menghafal syntax. Pahami masalah data yang diselesaikan, grain data, asumsi query, dan konsekuensi hasilnya.

---

## 2. Dataset Pembelajaran

Gunakan dua dataset dengan fungsi yang berbeda.

### A. Dataset utama — Brazilian E-Commerce (Olist)

- [Kaggle — Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)
- Dataset historis e-commerce Brasil.
- Terdiri dari 9 file CSV utama.
- Cocok untuk mempelajari relasi tabel dan kasus bisnis yang realistis.

Tabel utama:

| Table | Grain (satu baris mewakili) |
|---|---|
| `customers` | Satu record customer |
| `orders` | Satu pesanan |
| `order_items` | Satu item/baris produk dalam pesanan |
| `order_payments` | Satu catatan pembayaran |
| `order_reviews` | Satu review |
| `products` | Satu produk |
| `sellers` | Satu seller |
| `geolocation` | Satu record geolokasi |
| `product_category_name_translation` | Satu terjemahan kategori |

**Catatan:** `customer_id` pada tabel Olist mengidentifikasi customer dalam konteks order. `customer_unique_id` digunakan untuk mengidentifikasi pelanggan unik lintas pesanan.

Perhatikan lisensi dan ketentuan penggunaan dataset di halaman Kaggle sebelum penggunaan atau publikasi.

### B. Dataset pendukung — Synthetic E-Commerce CSV

[Download Synthetic E-Commerce CSV ZIP](sql_zero_to_hero_synthetic_csv.zip)

Dataset sintetis ini dibuat untuk roadmap ini. Seluruh record bersifat fiktif dan digunakan untuk pembelajaran, bukan data pelanggan atau bisnis nyata.

| CSV | Jumlah baris | Grain |
|---|---:|---|
| `customers.csv` | 120 | Satu customer |
| `sellers.csv` | 12 | Satu seller |
| `products.csv` | 35 | Satu product |
| `orders.csv` | 400 | Satu order |
| `order_items.csv` | 1.004 | Satu item pesanan |
| `order_payments.csv` | 472 | Satu catatan pembayaran |
| `order_reviews.csv` | 300 | Satu review |
| `marketing_campaigns.csv` | 8 | Satu campaign |
| `website_sessions.csv` | 1.000 | Satu sesi website |

**Total:** 3.351 baris di sembilan file CSV.

Dataset sintetis berguna untuk latihan yang terkontrol, tetapi belum merupakan ledger finansial yang sepenuhnya direkonsiliasi. Jangan menganggap nilai pembayaran dan nilai item selalu cocok.

### Peran masing-masing dataset

| Tahap | Olist | Synthetic |
|---|---|---|
| Phase 0 — Foundation | Utama | Pendukung |
| Phase 1 — Fundamentals | Utama | Latihan |
| Phase 2 — JOIN | Utama | Eksperimen relasi |
| Phase 3 — Aggregations | Utama | Latihan |
| Phase 4 — Advanced SQL | Utama | Latihan |
| Phase 5 — Data Engineering | Utama | Pengujian tambahan |

---

## 3. Tools dan Environment

| Tool | Fungsi |
|---|---|
| PostgreSQL | Database engine untuk menyimpan dan memproses data |
| DBeaver Community | GUI untuk eksplorasi database, SQL Editor, Data Viewer, dan ER Diagram |
| `psql` | Command-line client untuk menjalankan SQL dan operasi database |
| Git & GitHub | Version control untuk menyimpan query dan dokumentasi |

Referensi resmi:

- [PostgreSQL Documentation](https://www.postgresql.org/docs/)
- [DBeaver Community](https://dbeaver.io/)
- [DBeaver Documentation](https://dbeaver.com/docs/dbeaver/)

**Pembagian peran:** DBeaver menjadi laboratorium visual database; PostgreSQL adalah mesin databasenya; `psql` melatih workflow berbasis terminal. Jangan bergantung pada GUI untuk memahami SQL.

---

## 4. Roadmap Pembelajaran

### PHASE 0 — Database Foundation

**Tujuan:** memahami cara database relasional menyimpan dan menghubungkan data.

Materi:

- Database, schema, table, row, dan column.
- Data types.
- Primary Key (PK) — identitas unik record.
- Foreign Key (FK) — referensi ke key pada tabel lain.
- Relationships — hubungan antar tabel.
- Cardinality — pola jumlah hubungan (1:1, 1:N, M:N).
- Data Grain — tingkat detail yang direpresentasikan satu baris.
- NULL — nilai yang tidak tersedia atau tidak diketahui.
- ERD (Entity Relationship Diagram) — diagram hubungan entitas.

Praktik:

- Eksplorasi sembilan tabel Olist.
- Identifikasi primary key dan foreign key.
- Baca struktur kolom dan tipe data.
- Hitung jumlah baris setiap tabel.
- Buat atau periksa ERD.

**Output:** mampu menjelaskan struktur database dan grain tabel sebelum menulis JOIN.

### PHASE 1 — SQL Fundamentals

**Tujuan:** mengambil, menyaring, dan mengurutkan data.

Materi:

- `SELECT`, `FROM`
- `WHERE`
- `AND`, `OR`, `NOT`
- `IN`, `BETWEEN`, `LIKE`
- `IS NULL`, `IS NOT NULL`
- `ORDER BY`
- `LIMIT`
- `DISTINCT`

Studi kasus:

- Cari order dengan status tertentu.
- Filter order berdasarkan tanggal.
- Cari produk berdasarkan kategori.
- Temukan record yang memiliki nilai kosong.
- Tampilkan daftar customer atau seller tertentu.

**Output:** mampu membaca dan mengambil subset data sesuai kebutuhan.

### PHASE 2 — Relational SQL & JOIN

**Tujuan:** menggabungkan tabel dengan menjaga ketepatan hasil.

Materi:

- `INNER JOIN`
- `LEFT JOIN`
- Anti JOIN (misalnya `LEFT JOIN ... WHERE right_table.key IS NULL`)
- `FULL OUTER JOIN`
- `CROSS JOIN`
- `UNION`
- `UNION ALL`
- Join keys, cardinality, dan join multiplication.

Studi kasus:

- Hubungkan customers dengan orders.
- Hubungkan orders dengan order_items.
- Cari order tanpa review.
- Temukan item yang tidak memiliki pasangan produk.
- Bandingkan jumlah baris sebelum dan sesudah JOIN.

**Output:** mampu memilih jenis JOIN dan menjelaskan dampaknya pada jumlah baris.

### PHASE 3 — Aggregations & Business SQL

**Tujuan:** mengubah data transaksi menjadi informasi bisnis.

Materi:

- `COUNT`, `COUNT(DISTINCT ...)`
- `SUM`, `AVG`, `MIN`, `MAX`
- `GROUP BY`
- `HAVING`
- `CASE WHEN`
- String functions: `TRIM`, `UPPER`, `LOWER`, `SUBSTRING`
- Date/time functions: `CURRENT_DATE`, `CURRENT_TIMESTAMP`, `DATE_TRUNC`, date arithmetic
- `COALESCE` dan NULL handling
- `CAST`

Studi kasus:

- Jumlah order per bulan.
- Revenue per kategori.
- Rata-rata nilai order.
- Distribusi metode pembayaran.
- Klasifikasi status order.
- Standarisasi teks dan tanggal.

**Output:** mampu menghasilkan metrik bisnis dan melakukan transformasi dasar.

### PHASE 4 — Advanced SQL

**Tujuan:** menyusun logika query kompleks dan analisis berbasis urutan atau histori.

Materi:

- CTE (`WITH`) — Common Table Expression, yaitu hasil query bernama yang digunakan dalam query berikutnya.
- Multiple CTEs.
- Subqueries di `FROM`, `WHERE`, dan `SELECT`.
- Window functions:
  - `ROW_NUMBER()`
  - `RANK()`
  - `DENSE_RANK()`
  - `COUNT() OVER`
  - `SUM() OVER`
  - `LAG()` dan `LEAD()`
- Partitioning dan ordering dalam window.
- Deduplication menggunakan window functions.

Studi kasus:

- Ambil order terbaru per customer.
- Cari produk terlaris per kategori.
- Bandingkan penjualan bulan ini dengan bulan sebelumnya.
- Temukan record duplikat.
- Siapkan data dari beberapa tahap query sebelum JOIN.

**Output:** mampu menulis query analitis yang terstruktur dan dapat dipelihara.

### PHASE 5 — SQL for Data Engineering

**Tujuan:** menerapkan SQL dalam proses transformasi dan pengelolaan data.

Materi:

- Data profiling dan exploration.
- Data cleaning.
- Deduplication.
- Data validation dan constraint.
- Incremental loading.
- `INSERT`, `UPDATE`, `DELETE`.
- Upsert (`INSERT ... ON CONFLICT` di PostgreSQL).
- `MERGE` (sesuai kebutuhan dan versi PostgreSQL).
- Transactions: `BEGIN`, `COMMIT`, `ROLLBACK`.
- Indexing dan `EXPLAIN ANALYZE`.
- Bronze, Silver, Gold data layers.
- Fact table, dimension table, dan data mart.

Studi kasus:

- Validasi primary key dan foreign key.
- Deteksi NULL dan duplikasi.
- Bersihkan data sebelum masuk Silver.
- Buat agregasi Gold untuk laporan penjualan.
- Simulasikan incremental load.
- Bandingkan query plan sebelum dan sesudah indexing.

**Output:** mampu membangun transformasi SQL yang dapat diuji dan digunakan dalam pipeline data.

---

## 5. Pemetaan SQL ke Persoalan Bisnis

| SQL concept | Contoh persoalan |
|---|---|
| `WHERE` | Mencari order yang belum selesai |
| `LEFT JOIN` | Mencari order yang belum memiliki review |
| `INNER JOIN` | Menghubungkan order dengan item produk |
| `GROUP BY` | Menghitung order per bulan |
| `COUNT(DISTINCT)` | Menghitung customer unik |
| `CASE WHEN` | Mengelompokkan keterlambatan |
| CTE | Menyusun laporan penjualan bertahap |
| `ROW_NUMBER()` | Mengambil record terbaru |
| `LAG()` | Membandingkan metrik dengan periode sebelumnya |
| `UNION ALL` | Menggabungkan data dari sumber sejenis |
| `COALESCE` | Menentukan nilai fallback untuk NULL |
| `EXPLAIN ANALYZE` | Memeriksa performa query |

---

## 6. Prinsip Teknis yang Harus Dibiasakan

1. **Pahami grain sebelum JOIN.** Ketahui apa arti satu baris di setiap tabel.
2. **Periksa cardinality.** Relasi one-to-many dapat memperbanyak baris hasil JOIN.
3. **Jangan menjumlahkan metrik setelah JOIN secara membabi buta.** Agregasikan tabel ke grain yang sesuai jika diperlukan.
4. **Jangan mengganti semua NULL secara otomatis.** Tentukan arti NULL dan kebutuhan bisnisnya terlebih dahulu.
5. **Gunakan `COUNT(DISTINCT)` secara sadar.** Pastikan definisi entitas unik dan alasan penggunaannya jelas.
6. **Jangan menggunakan `DISTINCT` untuk menutupi JOIN yang salah.** Cari akar penyebab duplikasi.
7. **Tulis query yang mudah dibaca.** Gunakan alias, indentasi, dan CTE jika membantu.
8. **Validasi hasil.** Periksa row count, key uniqueness, NULL, dan total agregasi.
9. **Perhatikan performa.** Gunakan `EXPLAIN ANALYZE` pada query yang relevan.
10. **Dokumentasikan asumsi.** Terutama definisi revenue, status order, dan aturan tanggal.

---

## 7. Struktur Repository yang Disarankan

```text
sql-zero-to-hero/
│
├── README.md
├── datasets/
│   ├── olist/
│   └── synthetic/
│
├── sql/
│   ├── phase-00-foundation/
│   ├── phase-01-fundamentals/
│   ├── phase-02-joins/
│   ├── phase-03-aggregations/
│   ├── phase-04-advanced/
│   └── phase-05-data-engineering/
│
├── exercises/
├── solutions/
├── notes/
│
└── docs/
    ├── database-erd/
    ├── data-dictionary/
    └── learning-progress/
```

Simpan query latihan dan solusi secara terpisah. Jangan memasukkan kredensial database atau file `.env` ke GitHub.

---

## 8. Metode Belajar dan Evaluasi

Untuk setiap lesson:

1. **Concept:** pahami konsep dan istilah industri.
2. **Visual:** lihat struktur tabel, relasi, atau contoh hasil query.
3. **Demonstration:** pelajari satu contoh query.
4. **Guided Practice:** kerjakan latihan dengan petunjuk.
5. **Independent Practice:** selesaikan kasus tanpa melihat solusi.
6. **Validation:** periksa hasil dan jelaskan alasan teknis.
7. **Documentation:** simpan rangkuman dan query ke repository.

Ukuran keberhasilan bukan jumlah syntax yang dihafal, melainkan kemampuan menyelesaikan masalah data dan menjelaskan hasilnya.

---

## 9. Progress Tracker

- [ ] Phase 0 — Database Foundation
- [ ] Phase 1 — SQL Fundamentals
- [ ] Phase 2 — Relational SQL & JOIN
- [ ] Phase 3 — Aggregations & Business SQL
- [ ] Phase 4 — Advanced SQL
- [ ] Phase 5 — SQL for Data Engineering
- [ ] Capstone — E-Commerce SQL Data Project

### Current checkpoint

**Phase 0 — Lesson 01: Database Foundation**

Materi yang telah dibahas:

- Database, table, row, dan column.
- Data Grain.
- Primary Key dan Foreign Key (pengantar).
- Cardinality: 1:1, 1:N, M:N.
- JOIN multiplication.

Berikutnya:

**Phase 0 — Lesson 02: Primary Key, Foreign Key & Database Relationships**

Fokus: membedah ERD Olist, memahami key dan relasi tabel, lalu mempraktikkan eksplorasi database melalui PostgreSQL dan DBeaver.

---

## 10. Referensi

- [What SQL do you need to learn for Data Engineers - (I Let Claude Analyze 17 Years of My Code)](https://www.youtube.com/watch?v=H7Nigb6ixYM)
- [Olist Brazilian E-Commerce Dataset — Kaggle](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)
- [PostgreSQL Documentation](https://www.postgresql.org/docs/)
- [DBeaver Community](https://dbeaver.io/)
- [DBeaver Documentation](https://dbeaver.com/docs/dbeaver/)

---

**Roadmap principle:** Learn the data model. Understand the grain. Write the query. Validate the result. Explain the trade-off.
