# Big Data Individual Project — Online Retail II

**Judul:** Analisis Segmentasi Pelanggan RFM, Pola Transaksi Retur, dan Dinamika Penjualan Ritel Online Skala Besar Menggunakan Google BigQuery dan Looker Studio  
**Penulis:** Muhammad Fathir Akbar  
**Jalur teknologi:** A — Python + BigQuery + Looker Studio  
**Dataset:** Online Retail II — Kaggle (Mashlyn), metadata dataset asal UCI Machine Learning Repository.

Repository ini diselaraskan dengan dokumen `report/Laporan_Online_Retail_II.docx`. Penomoran tahap dan objek mengikuti laporan tersebut.

## Ringkasan project

Project menganalisis dataset transaksi ritel online historis yang memiliki **1.067.371 baris, 8 atribut, dan ukuran CSV 94.850.204 byte (sekitar 94,85 MB)**. Dataset mencakup transaksi 1 Desember 2009 sampai 9 Desember 2011.

Fokus analisis:
1. Segmentasi pelanggan menggunakan Recency, Frequency, dan Monetary (RFM).
2. Pola invoice pembatalan dan transaksi dengan Quantity negatif.
3. Dinamika penjualan berdasarkan waktu, produk, dan negara.

## Teknologi

- Python dan Pandas melalui Google Colab untuk profiling, validasi, dan cleaning.
- Google BigQuery (GoogleSQL) untuk penyimpanan tabel dan analisis SQL.
- Google Looker Studio untuk dashboard interaktif enam visualisasi.

## Struktur repository

```text
big-data-online-retail-ii/
├── README.md
├── .gitignore
├── data/
│   ├── raw/                 # file sumber lokal; tidak di-commit
│   ├── clean/               # keluaran cleaning; tidak di-commit
│   └── analytics/           # ekspor agregat bila diperlukan
├── notebooks/
│   └── Online_Retail_II_Cleaning_Simple.ipynb
├── sql/
│   ├── queries/             # Q01 sampai Q08, persis mengikuti Bab VII
│   ├── pipeline/            # catatan proses pembentukan objek BigQuery
│   └── query_performance.csv
├── docs/                    # business case, data dictionary, desain, hasil
├── logs/                    # acquisition log dan cleaning log
├── evidence/                # bukti gambar dikelompokkan menurut tahap
└── report/
    └── Laporan_Online_Retail_II.docx
```

## Sumber dataset

- Kaggle mirror yang digunakan: https://www.kaggle.com/datasets/mashlyn/online-retail-ii-uci
- Metadata dataset asal UCI: https://archive.ics.uci.edu/dataset/502/online+retail+ii
- DOI UCI: https://doi.org/10.24432/C5CG6D

Periksa lisensi dan ketentuan redistribusi pada sumber sebelum membagikan kembali file dataset. Untuk menghindari penyebaran data transaksi mentah, file CSV tidak dimasukkan ke repository publik.

## Ringkasan alur data dan objek BigQuery

**Google Cloud Project:** `big-data-online-retail-ii`  
**Dataset BigQuery:** `online_retail_ii`  
**Region:** `EU`

| Objek | Isi yang didokumentasikan |
|---|---|
| `online_retail_raw` | 1.067.371 baris, 8 kolom; data mentah hasil upload CSV |
| `online_retail_clean` | 1.033.036 baris, 8 kolom; 34.335 duplikasi identik dihapus |
| `online_retail_prepared` | 1.033.036 baris, 15 kolom; fitur dan indikator transaksi |
| `dim_calendar` | 9 kolom dimensi tanggal |
| `customer_rfm` | 5.878 pelanggan, 10 kolom; nilai RFM, skor, dan segmen |
| `online_retail_analytics` | 1.033.036 baris, 27 kolom; tabel analitik utama |
| `top10_products` | Tabel bantu berisi 10 produk teratas |
| `transaction_issue_summary` | Ringkasan dua kategori transaksi bermasalah, 7 kolom |

Tabel `online_retail_analytics` dibentuk dari `online_retail_prepared` dengan `LEFT JOIN` ke `dim_calendar` dan `customer_rfm`. Detail serta validasi ada pada Bab VI laporan.

## Menjalankan notebook cleaning

1. Unduh `online_retail_II.csv` dari sumber Kaggle yang dicantumkan.
2. Simpan pada Google Drive di `BIG_DATA_ONLINE_RETAIL_II/data/raw/online_retail_II.csv`.
3. Buka `notebooks/Online_Retail_II_Cleaning_Simple.ipynb` melalui Google Colab.
4. Jalankan sel dari atas ke bawah dan hubungkan Google Drive saat diminta.
5. Periksa kembali jumlah Raw (1.067.371), Clean (1.033.036), serta log cleaning.
6. Notebook menyimpan hasil pada folder `data/clean` di Google Drive. File CSV tidak di-commit ke repository.

## Menjalankan query analisis

Buka Google BigQuery dan gunakan project/dataset sesuai bagian Ringkasan alur data. Jalankan berkas dalam `sql/queries/` setelah objek tabel yang menjadi sumber query tersedia:

- Q01 menggunakan `customer_rfm`.
- Q02–Q08 menggunakan `online_retail_analytics`.

Kode Q01–Q08 pada folder SQL diambil dari blok kode Bab VII laporan. Ringkasan performa tersedia pada `sql/query_performance.csv`.

**Catatan reproduksibilitas:** laporan mencatat bahwa impor Raw dilakukan melalui BigQuery Console (Create Table → Upload) dan objek transformasi dibuat pada BigQuery. Repository ini memuat notebook cleaning dan delapan query analisis. Skrip SQL pembuatan setiap objek pipeline (`online_retail_clean`, `online_retail_prepared`, `dim_calendar`, `customer_rfm`, `online_retail_analytics`) belum diekspor sebagai file mandiri dari bahan final yang tersedia. Tambahkan skrip asli dari riwayat query BigQuery sebelum mengklaim seluruh pipeline dapat dibangun ulang hanya dari repository.

## Dashboard Looker Studio

Dashboard final terdiri dari enam visualisasi:

| Kode | Visualisasi |
|---|---|
| V1 | Total Penjualan (£) — £20.476.260,45 |
| V2 | Total Invoice — 40.077 |
| V3 | Pelanggan Unik — 5.942 |
| V4 | Tren Penjualan Bulanan — grafik garis |
| V5 | Penjualan Berdasarkan Negara — grafik batang horizontal |
| V6 | Tabel Detail Analisis Transaksi |

Tautan dashboard: **[lengkapi URL Looker Studio yang dapat diakses dosen]**.

KPI tersebut merupakan kondisi keseluruhan dengan filter transaksi valid. Tangkapan layar Country = Australia pada evidence/stage_08 adalah contoh interaksi filter, bukan KPI keseluruhan.

## Analisis Q01–Q08

| Kode | Jenis | Fokus |
|---|---|---|
| Q01–Q04 | Deskriptif | RFM, tren penjualan bulanan, top 10 produk, penjualan per negara |
| Q05–Q07 | Diagnostik | Pembatalan bulanan, karakteristik Quantity negatif non-pembatalan, StockCode Quantity negatif |
| Q08 | Lanjutan | Peringkat tiga produk teratas per negara dengan `ROW_NUMBER()` dan `PARTITION BY Country` |

## Riwayat commit bertahap

Instruksi tugas mensyaratkan minimal satu commit untuk setiap tahap. Lihat `COMMIT_PLAN.md` untuk urutan sembilan commit yang direkomendasikan. Jangan melakukan satu commit besar untuk seluruh folder; commit perubahan menurut tahap pengerjaan.

## Keamanan dan etika

- Jangan mengunggah CSV Raw/Clean ke repository publik.
- Jangan commit file service account JSON, API key, token, password, atau `.env`.
- Jangan menampilkan CustomerID individual pada dashboard publik.
- Gunakan hasil agregat dan cantumkan atribusi dataset.

## Laporan

Laporan final yang menjadi acuan repository berada di `report/Laporan_Online_Retail_II.docx`. Lengkapi placeholder identitas, tautan repository, tautan dashboard, tanggal akuisisi Kaggle, dan tanggal pengumpulan sebelum diserahkan.
