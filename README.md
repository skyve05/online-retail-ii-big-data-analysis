# Analisis Big Data: Online Retail II

**Analisis Segmentasi Pelanggan RFM, Pola Transaksi Retur, dan Dinamika Penjualan Ritel Online Skala Besar Menggunakan Google BigQuery dan Looker Studio**

Project individu mata kuliah Big Data. Repositori ini berisi notebook cleaning, query SQL analisis (Q01–Q08), dan laporan lengkap yang dipecah per bab dalam format Markdown.

## Ringkasan Project

| Item | Keterangan |
|------|------------|
| Dataset | Online Retail II ([UCI](https://archive.ics.uci.edu/dataset/502/online+retail+ii) / [Kaggle](https://www.kaggle.com/datasets/mashlyn/online-retail-ii-uci)), lisensi CC BY 4.0 |
| Ukuran | 1.067.371 baris, 8 kolom (±94,85 MB) |
| Periode | Desember 2009 – Desember 2011 |
| Tools | Python/Pandas (profiling & cleaning), Google BigQuery (penyimpanan & SQL), Looker Studio (dashboard) |
| Arsitektur data | Raw → Clean → Prepared → Analytics (BigQuery) |
| Fokus analisis | Segmentasi RFM, pola pembatalan/retur, dinamika penjualan menurut waktu, produk, dan negara |

## Struktur Repositori

```
online-retail-ii-big-data-analysis/
│
├── README.md
├── .gitignore
│
├── Online_Retail_II_Cleaning_Simple.ipynb   # profiling & cleaning versi ringkas (Pandas)
│
├── notebook/
│   └── Online_Retail_II_Cleaning.ipynb      # versi lengkap: profiling, validasi, log, fitur turunan
│
├── sql/                                     # query analisis di BigQuery
│   ├── Q01_rfm.sql
│   ├── Q02_tren_penjualan.sql
│   ├── Q03_top_produk.sql
│   ├── Q04_penjualan_negara.sql
│   ├── Q05_pembatalan.sql
│   ├── Q06_quantity_negatif.sql
│   ├── Q07_stockcode_negatif.sql
│   └── Q08_ranking_produk.sql
│
└── docs/                                    # laporan per bab (Markdown)
    ├── 01_Evaluasi_Kasus_dan_Definisi_Masalah.md
    ├── 02_Identifikasi_Data.md
    ├── 03_Akuisisi_dan_Penyaringan_Data.md
    ├── 04_Ekstraksi_dan_Penyimpanan_Data.md
    ├── 05_Validasi_dan_Pembersihan_Data.md
    ├── 06_Agregasi_dan_Representasi_Data.md
    ├── 07_Analisis_Data.md
    ├── 08_Visualisasi.md
    └── 09_Pemanfaatan_Hasil.md
```

> Folder `data/` tidak disertakan (diabaikan lewat `.gitignore`). Unduh dataset dari tautan di atas.

## Alur Pengerjaan

1. **Akuisisi** — unduh `online_retail_II.csv` dan simpan di `data/raw/`.
2. **Profiling & cleaning** — jalankan `Online_Retail_II_Cleaning_Simple.ipynb` (ringkas) atau `notebook/Online_Retail_II_Cleaning.ipynb` (lengkap, dengan cleaning log dan pengukuran performa) dari root repo; hasilnya `data/clean/online_retail_clean.csv`. Hanya duplikat identik yang dihapus; nilai kosong, Quantity negatif, dan Price ≤ 0 dipertahankan untuk analisis.
3. **Penyimpanan** — unggah data ke BigQuery (project `big-data-online-retail-ii`, dataset `online_retail_ii`) sebagai tabel `online_retail_raw` dan `online_retail_clean`.
4. **Agregasi** — bentuk `online_retail_prepared` (fitur turunan), `dim_calendar`, `customer_rfm`, lalu `online_retail_analytics` (1.033.036 baris, 27 kolom). Rinciannya ada di [Bab 6](docs/06_Agregasi_dan_Representasi_Data.md).
5. **Analisis** — jalankan query di folder `sql/` pada BigQuery.
6. **Visualisasi** — dashboard interaktif di Looker Studio ([Bab 8](docs/08_Visualisasi.md)).

## Query Analisis

| File | Fokus | Jenis | Tabel Sumber |
|------|-------|-------|--------------|
| [`Q01_rfm.sql`](sql/Q01_rfm.sql) | Distribusi segmen pelanggan RFM | Deskriptif | `customer_rfm` |
| [`Q02_tren_penjualan.sql`](sql/Q02_tren_penjualan.sql) | Tren penjualan bulanan | Deskriptif | `online_retail_analytics` |
| [`Q03_top_produk.sql`](sql/Q03_top_produk.sql) | Sepuluh produk dengan penjualan tertinggi | Deskriptif | `online_retail_analytics` |
| [`Q04_penjualan_negara.sql`](sql/Q04_penjualan_negara.sql) | Penjualan berdasarkan negara | Deskriptif | `online_retail_analytics` |
| [`Q05_pembatalan.sql`](sql/Q05_pembatalan.sql) | Pola pembatalan bulanan | Diagnostik | `online_retail_analytics` |
| [`Q06_quantity_negatif.sql`](sql/Q06_quantity_negatif.sql) | Karakteristik Quantity negatif non-pembatalan | Diagnostik | `online_retail_analytics` |
| [`Q07_stockcode_negatif.sql`](sql/Q07_stockcode_negatif.sql) | StockCode dengan Quantity negatif terbesar | Diagnostik | `online_retail_analytics` |
| [`Q08_ranking_produk.sql`](sql/Q08_ranking_produk.sql) | Ranking produk per negara (window function) | Lanjutan | `online_retail_analytics` |

## Temuan Utama

- **Champions** berjumlah 1.299 pelanggan (22,10%) tetapi menyumbang 68,22% Monetary; **Hibernating** adalah segmen terbesar (1.527 pelanggan, 25,98%) dengan kontribusi hanya 3,68%.
- **Penjualan bulanan tertinggi** terjadi pada November 2010 sebesar £1.464.293,14.
- **United Kingdom** menyumbang sekitar 85,03% penjualan valid (£17.410.196,12).
- Seluruh **3.393 baris Quantity negatif non-pembatalan** berasal dari UK, tanpa CustomerID dan dengan Price = 0, sehingga Quantity negatif tidak otomatis berarti retur konsumen.

## Laporan per Bab

| Bab | Judul |
|-----|-------|
| 1 | [Evaluasi Kasus dan Definisi Masalah](docs/01_Evaluasi_Kasus_dan_Definisi_Masalah.md) |
| 2 | [Identifikasi Data](docs/02_Identifikasi_Data.md) |
| 3 | [Akuisisi dan Penyaringan Data](docs/03_Akuisisi_dan_Penyaringan_Data.md) |
| 4 | [Ekstraksi dan Penyimpanan Data](docs/04_Ekstraksi_dan_Penyimpanan_Data.md) |
| 5 | [Validasi dan Pembersihan Data](docs/05_Validasi_dan_Pembersihan_Data.md) |
| 6 | [Agregasi dan Representasi Data](docs/06_Agregasi_dan_Representasi_Data.md) |
| 7 | [Analisis Data](docs/07_Analisis_Data.md) |
| 8 | [Visualisasi](docs/08_Visualisasi.md) |
| 9 | [Pemanfaatan Hasil](docs/09_Pemanfaatan_Hasil.md) |

## Catatan

- Query SQL memakai nama project/dataset `big-data-online-retail-ii.online_retail_ii`; sesuaikan jika Anda memakai project BigQuery sendiri.
- Notebook disertakan tanpa output tersimpan; jalankan ulang untuk melihat hasil profiling dan waktu cleaning di lingkungan Anda.
- Dataset bersumber dari UCI Machine Learning Repository / Kaggle (CC BY 4.0). Mohon cantumkan atribusi bila digunakan kembali.
