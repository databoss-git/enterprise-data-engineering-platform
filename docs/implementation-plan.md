# Implementation Plan

## V1 — Database foundation
- [ ] Buat inventory tabel dan kolom dari seluruh CSV.
- [ ] Dokumentasikan grain, primary key kandidat, dan relasi.
- [ ] Buat ERD Olist.
- [ ] Buat PostgreSQL DDL untuk schema `raw`.
- [ ] Buat profiling SQL: row count, null, duplicate, referential integrity.
- [ ] Tulis query order monitoring dan sales performance.

## V2 — Ingestion
- [ ] Buat konfigurasi koneksi dari environment variables.
- [ ] Buat loader CSV -> PostgreSQL dengan batch insert.
- [ ] Tambahkan audit columns: `ingested_at`, `source_file`, `batch_id`.
- [ ] Terapkan rerun-safe/idempotent loading.
- [ ] Tambahkan integration test.

## V3 — Transformation
- [ ] Transform raw -> staging.
- [ ] Standarkan tipe data dan timestamp.
- [ ] Bangun fact/dimension models.
- [ ] Buat sales dan customer marts.

## V4 — Reliability
- [ ] Data quality checks.
- [ ] Structured logging dan error handling.
- [ ] RBAC dan PII handling.
- [ ] Monitoring pipeline.

## V5 — Orchestration
- [ ] Docker Compose untuk local stack.
- [ ] Airflow DAG dengan dependency dan retry.
- [ ] CI untuk lint/test.
- [ ] Dokumentasi deployment dan recovery.
