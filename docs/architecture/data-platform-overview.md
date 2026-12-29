# Data Platform Overview

## Business context
Nusantara Commerce mengoperasikan domain e-commerce, marketing, dan customer application. Sumber data berbeda perlu disatukan untuk analitik lintas departemen.

## Logical layers
1. **Source**: Olist CSV (transaksi e-commerce) dan synthetic CSV (marketing/activity simulasi).
2. **Bronze/raw**: salinan data sumber dengan perubahan minimal dan metadata ingestion.
3. **Silver/staging**: standardisasi tipe data, nama kolom, timestamp, deduplikasi, dan validasi relasi.
4. **Gold/marts**: model analitik untuk sales, customer, product, dan marketing.

## Important distinction
Olist dan synthetic adalah dua sumber dengan karakteristik dan provenance berbeda. Jangan menggabungkan customer IDs atau menyatakan keduanya berasal dari sistem yang sama tanpa aturan identity resolution yang terdokumentasi.
