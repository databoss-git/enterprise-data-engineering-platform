# Enterprise Data Engineering Platform

Portfolio project untuk membangun platform integrasi data multi-sumber pada skenario perusahaan e-commerce **Nusantara Commerce**. Repository ini disusun dari materi training, roadmap SQL, roadmap Multi-DBMS, dataset Olist, dan dataset synthetic yang disediakan.

## Tujuan
- Mengintegrasikan data dari beberapa sumber dan DBMS.
- Membangun pipeline ETL/ELT yang dapat diulang.
- Menyediakan warehouse berlapis: raw/bronze, staging/silver, dan marts/gold.
- Menambahkan validasi kualitas, orkestrasi, keamanan, dan observability secara bertahap.

## Arsitektur target

```text
Olist CSV (real) ----\
                      +--> Ingestion --> PostgreSQL (raw/bronze)
Synthetic CSV -------/                         |
                                               v
                                      Staging / Silver
                                               |
                                               v
                                      Marts / Gold
                                               |
                                      Analytics / BI

Tahap lanjutan: Airflow orchestration, dbt transformations/tests, Docker, CI/CD, monitoring.
```

## Struktur repository

```text
.
├── data/                  # dataset sumber; bukan data hasil olahan
│   ├── raw/olist/         # dataset Olist
│   └── raw/synthetic/     # data simulasi marketing dan aplikasi
├── docs/                  # business case, roadmap, arsitektur, data dictionary
├── infra/                 # Docker dan inisialisasi database
├── notebooks/             # eksplorasi; bukan pipeline produksi
├── orchestration/airflow/ # DAG orchestration (fase lanjutan)
├── reports/               # profiling dan hasil quality checks
├── scripts/               # perintah operasional/helper
├── sql/                   # DDL, staging, intermediate, data marts
├── src/                   # kode ingestion, transformasi, quality, utilities
└── tests/                 # unit dan integration tests
```

## Dataset
- `data/raw/olist/`: dataset publik Brazilian E-Commerce (Olist).
- `data/raw/synthetic/`: dataset simulasi untuk domain tambahan seperti marketing campaign dan website sessions.
- Jangan menyebut dataset synthetic sebagai data produksi/real. Periksa lisensi dan ketentuan sumber dataset sebelum publikasi ulang ke GitHub.

## Roadmap implementasi
| Versi | Fokus | Deliverable utama | Status awal |
|---|---|---|---|
| V1 | SQL & database foundation | Profiling, ERD, DDL, query bisnis | Struktur disiapkan |
| V2 | Multi-source ingestion | Python loader dan raw tables | Belum diimplementasikan |
| V3 | Transformation & warehouse | Staging, intermediate, marts | Belum diimplementasikan |
| V4 | Quality & reliability | Tests, logging, monitoring, security | Belum diimplementasikan |
| V5 | Orchestration & deployment | Airflow, Docker, CI/CD | Belum diimplementasikan |

## Quick start (dokumentasi awal)
1. Buat virtual environment Python.
2. Install dependensi: `pip install -r requirements.txt`.
3. Salin `.env.example` menjadi `.env`, lalu sesuaikan konfigurasi lokal.
4. Siapkan PostgreSQL lokal.
5. Mulai dari `docs/roadmap/sql-zero-to-hero.md` dan case study di `docs/case-studies-original.md`.

> Catatan: repository ini adalah scaffold yang terorganisasi. Pipeline ingestion, DDL, Airflow DAG, dan dbt project belum diklaim selesai; implementasikan bertahap sesuai roadmap.

## Prinsip engineering
- Idempotent load: menjalankan ulang pipeline tidak menggandakan data.
- Pisahkan raw, staging, dan marts.
- Simpan credential di environment variables/secrets, bukan source code.
- Tambahkan test untuk primary key, nullability, referential integrity, dan business rules.
- Dokumentasikan grain dan definisi metrik.
