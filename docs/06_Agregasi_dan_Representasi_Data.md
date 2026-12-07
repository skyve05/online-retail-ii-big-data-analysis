# BAB 6: AGREGASI DAN REPRESENTASI DATA

## Fitur Turunan

Tabel online_retail_prepared mempertahankan 1.033.036 baris dari tabel Clean dan menambahkan indikator untuk memudahkan pemilahan transaksi. Nilai transaksi dihitung dari Quantity dikalikan Price. Penanda pembatalan dan kuantitas negatif dibuat secara terpisah agar invoice pembatalan tidak tercampur dengan baris berkuantitas negatif yang tidak termasuk pembatalan.

*Tabel 15. Fitur turunan dan indikator pada tabel online_retail_prepared*

| **Fitur Turunan**     | **Aturan Pembentukan**                      | **Tujuan Analisis**                                          |
|-----------------------|---------------------------------------------|--------------------------------------------------------------|
| nilai_transaksi       | Quantity × Price                            | Menghitung nilai transaksi per baris.                        |
| has_customer_id       | CustomerID IS NOT NULL                      | Membedakan transaksi dengan dan tanpa ID pelanggan.          |
| has_description       | Description IS NOT NULL                     | Menandai ketersediaan deskripsi produk.                      |
| is_valid_price        | Price \> 0                                  | Memilih transaksi dengan harga valid untuk metrik penjualan. |
| is_cancellation       | Invoice diawali huruf C                     | Menandai invoice pembatalan.                                 |
| is_negative_quantity  | Quantity \< 0                               | Menandai baris berkuantitas negatif.                         |
| is_negative_qty_non_c | Quantity \< 0 dan bukan pembatalan          | Memisahkan penyesuaian negatif non-pembatalan.               |
| is_normal_sale        | Bukan pembatalan, Quantity \> 0, Price \> 0 | Memilih transaksi penjualan valid.                           |

Dimensi kalender dim_calendar memuat sembilan atribut, yaitu transaction_date, tahun, kuartal, bulan, nama_bulan, hari, hari_dalam_minggu, nama_hari, dan is_weekend. Tabel customer_rfm dibentuk dari transaksi yang memiliki CustomerID, bukan pembatalan, Quantity positif, dan Price positif. Recency dihitung dari tanggal anchor (tanggal transaksi maksimum ditambah satu hari) dikurangi tanggal pembelian terakhir. Frequency merupakan jumlah invoice unik, sedangkan Monetary merupakan total Quantity × Price. Skor quintile menggunakan NTILE(5), dengan urutan Recency terbalik dan Frequency serta Monetary searah.

![Gambar](images/oretail_image16.png)

*Gambar 16. Skema tabel customer_rfm pada Google BigQuery*

Tabel customer_rfm memuat 5.878 pelanggan yang memenuhi kriteria pembelian valid dan membaginya ke dalam enam segmen berdasarkan kombinasi skor Recency, Frequency, dan Monetary. Distribusi dan kontribusi setiap segmen dibahas pada analisis Q01 (Subbab 7.2.1).

## Integrasi Data

Tabel online_retail_analytics dibentuk dari online_retail_prepared dengan LEFT JOIN ke dim_calendar berdasarkan DATE(InvoiceDate) = transaction_date dan ke customer_rfm berdasarkan CustomerID. LEFT JOIN digunakan agar seluruh baris transaksi tetap dipertahankan meskipun suatu baris tidak mempunyai CustomerID atau tidak memenuhi kriteria perhitungan RFM.

*Tabel 16. Hasil validasi integrasi tabel online_retail_analytics*

| **Indikator Validasi Integrasi**   | **Hasil** | **Penjelasan**                                                                 |
|------------------------------------|-----------|--------------------------------------------------------------------------------|
| Jumlah baris analytics             | 1.033.036 | Seluruh baris Clean dan Prepared dipertahankan.                                |
| Jumlah kolom analytics             | 27        | Gabungan atribut transaksi, kalender, dan RFM.                                 |
| Tanggal transaksi tidak terpetakan | 0         | Seluruh tanggal transaksi memiliki pasangan pada dim_calendar.                 |
| Baris dengan segmen RFM terisi     | 797.754   | Baris transaksi yang memiliki CustomerID dan dapat dipetakan ke pelanggan RFM. |
| Baris tanpa segmen RFM             | 235.282   | Transaksi anonim atau tidak memenuhi kriteria RFM.                             |

![Gambar](images/oretail_image18.png)

*Gambar 17. Hasil validasi jumlah baris, tanggal yang tidak terpetakan, dan pemetaan segmen RFM*

## Desain Tabel Analitik

Tabel utama analisis adalah online_retail_analytics pada project big-data-online-retail-ii dan dataset online_retail_ii dengan lokasi EU. Tabel tersebut memiliki 1.033.036 baris dan 27 kolom. Ukuran logical tercatat sebesar 181,38 MB. Partisi dan clustering belum diterapkan pada tabel analitik.

*Tabel 17. Desain tabel analitik dan objek pendukung pada BigQuery*

| **Objek BigQuery**        | **Jumlah / Ukuran**                          | **Fungsi**                                                |
|---------------------------|----------------------------------------------|-----------------------------------------------------------|
| online_retail_raw         | 1.067.371 baris; 8 kolom                     | Menyimpan data sumber sebelum cleaning.                   |
| online_retail_clean       | 1.033.036 baris; 8 kolom                     | Data setelah penghapusan duplikasi identik.               |
| online_retail_prepared    | 1.033.036 baris; fitur turunan               | Menambahkan indikator validasi dan nilai transaksi.       |
| dim_calendar              | 9 kolom                                      | Menyediakan atribut dimensi waktu.                        |
| customer_rfm              | 5.878 pelanggan; 10 kolom                    | Menyimpan nilai RFM, skor, dan segmen pelanggan.          |
| online_retail_analytics   | 1.033.036 baris; 27 kolom; 181,38 MB logical | Tabel utama untuk query analisis dan dashboard.           |
| top10_products            | 10 baris produk teratas                      | Tabel bantu analisis produk terlaris.                     |
| transaction_issue_summary | 2 kategori; 7 kolom                          | Ringkasan pembatalan dan Quantity negatif non-pembatalan. |

![Gambar](images/oretail_image19.png)

*Gambar 18. Pemeriksaan jumlah kolom tabel online_retail_analytics*

![Gambar](images/oretail_image20.png)

*Gambar 19. Informasi penyimpanan tabel online_retail_analytics pada BigQuery*

Pembuatan tabel analitik dilakukan tanpa partisi dan clustering. Pengembangan selanjutnya dapat mempertimbangkan partisi berdasarkan transaction_date serta clustering berdasarkan Country atau CustomerID apabila pola penggunaan query dan ukuran data membenarkan penerapannya.
