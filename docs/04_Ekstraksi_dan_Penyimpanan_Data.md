# BAB 4: EKSTRAKSI DAN PENYIMPANAN DATA

## Arsitektur Penyimpanan

Alur pengolahan project adalah:

1.  Kaggle sebagai sumber salinan berkas CSV online_retail_II.csv

2.  Penyimpanan lokal sebagai cadangan berkas data mentah

3.  Google BigQuery tabel online_retail_raw sebagai lapisan Raw

4.  Proses SQL untuk membentuk online_retail_clean melalui deduplikasi dan konversi tipe Customer ID

5.  Tabel online_retail_prepared, dim_calendar, dan customer_rfm yang digabungkan menjadi online_retail_analytics untuk query analisis

6.  Google Looker Studio untuk dashboard.

Jalur teknologi yang dipilih adalah Jalur A (Python + BigQuery + Looker Studio). BigQuery telah digunakan untuk menyimpan dan mentransformasikan tabel Raw, Clean, dan Prepared. Pada Tahap 5, Google Colab dengan Pandas akan digunakan untuk melakukan profiling, menerapkan aturan cleaning, dan memvalidasi hasil secara silang terhadap BigQuery; kode serta hasil eksekusinya akan disajikan pada Bab V. Looker Studio digunakan pada Tahap 8 untuk menyajikan hasil analisis dalam dashboard.

![Gambar](images/oretail_image2.png)

*Gambar 1. Alur arsitektur penyimpanan dan pengolahan data project Online Retail II*

## Lapisan Penyimpanan

*Tabel 9. Lapisan penyimpanan data dalam alur pengolahan*

| **Lapisan**          | **Lokasi**                                                                                         | **Format**                                                   | **Ukuran / Isi**                                                                                                                    | **Partisi / Cluster**              |
|----------------------|----------------------------------------------------------------------------------------------------|--------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------|------------------------------------|
| Raw (mentah)         | Project big-data-online-retail-ii; dataset online_retail_ii; tabel online_retail_raw; region EU.   | BigQuery Native table (diunggah dari CSV).                   | 1.067.371 baris; 90,88 MB logical bytes. Berkas CSV lokal: 94,85 MB.                                                                | Tidak dipartisi; tidak di-cluster. |
| Clean (bersih)       | Project big-data-online-retail-ii; dataset online_retail_ii; tabel online_retail_clean; region EU. | BigQuery Native table (hasil SELECT DISTINCT dan SAFE_CAST). | 1.033.036 baris; 87,94 MB logical bytes.                                                                                            | Tidak dipartisi; tidak di-cluster. |
| Prepared / Referensi | Dataset online_retail_ii; tabel online_retail_prepared dan dim_calendar; region EU.                | BigQuery Native table.                                       | online_retail_prepared: 1.033.036 baris dan 15 kolom. dim_calendar: 9 kolom; jumlah tanggal belum dicatat pada bukti yang tersedia. | Belum dipartisi; belum di-cluster. |

Catatan: nilai logical bytes BigQuery merupakan ukuran logis tabel pada platform, sedangkan ukuran 94,85 MB merupakan ukuran berkas CSV lokal. Keduanya berasal dari representasi penyimpanan yang berbeda sehingga tidak dibandingkan sebagai ukuran fisik yang identik. Pada tahap ini partisi dan clustering belum diterapkan; optimasi tabel dapat dipertimbangkan setelah rancangan query dan kebutuhan filter analisis ditetapkan.

## Skema dan Bukti Penyimpanan

Skema Raw hasil Auto detect memuat delapan kolom. Customer ID pada tabel Raw terdeteksi sebagai FLOAT karena adanya nilai kosong pada kolom pengenal pelanggan. Pada tabel Clean, kolom tersebut dikonversi menjadi INTEGER nullable setelah validasi bahwa seluruh nilai non-NULL dapat dikonversi tanpa pecahan. Tabel Prepared memiliki delapan kolom transaksi dan tujuh indikator tambahan bertipe BOOLEAN.

*Tabel 10. Skema awal tabel Raw pada Google BigQuery*

| **Nama Kolom** | **Tipe Data** | **Keterangan**              |
|----------------|---------------|-----------------------------|
| Invoice        | STRING        | Nomor invoice transaksi     |
| StockCode      | STRING        | Kode produk                 |
| Description    | STRING        | Deskripsi produk            |
| Quantity       | INTEGER       | Kuantitas produk            |
| InvoiceDate    | TIMESTAMP     | Tanggal dan waktu transaksi |
| Price          | FLOAT         | Harga satuan                |
| Customer ID    | FLOAT         | ID pelanggan; dapat NULL    |
| Country        | STRING        | Negara pelanggan            |

Skema Clean mempertahankan delapan atribut, dengan perubahan nama kolom Customer ID menjadi CustomerID dan tipe INTEGER. Skema Prepared memuat atribut transaksi yang sama serta has_customer_id, has_description, is_valid_price, is_cancellation, is_negative_quantity, is_negative_qty_non_c, dan is_normal_sale; seluruh indikator tambahan bertipe BOOLEAN.

*Gambar 2. Informasi penyimpanan tabel Raw pada Google BigQuery*

![Gambar](images/oretail_image3.png)

*Gambar 3. Skema tabel Raw pada Google BigQuery*

![Gambar](images/oretail_image4.png)

*Gambar 4. Informasi penyimpanan tabel Clean pada Google BigQuery*

![Gambar](images/oretail_image5.png)

*Gambar 5. Skema tabel Clean pada Google BigQuery*

![Gambar](images/oretail_image6.png)

*Gambar 6. Skema tabel Prepared pada Google BigQuery*

![Gambar](images/oretail_image7.png)

*Gambar 7. Skema tabel dim_calendar pada Google BigQuery*

![Gambar](images/oretail_image8.png)

Bukti validasi jumlah baris Raw menunjukkan hasil COUNT(\*) sebesar 1.067.371. Validasi tabel Clean menunjukkan 1.033.036 baris setelah 34.335 kemunculan berlebih dari baris identik dihilangkan. Tabel Prepared mempertahankan jumlah 1.033.036 baris dan menambahkan tujuh indikator kualitas/jenis transaksi. Tabel dim_calendar telah dibuat dan skemanya terdiri atas sembilan kolom; validasi jumlah tanggal masih perlu ditambahkan pada dokumentasi Tahap 6.

## Alasan Pemilihan Format dan Platform

CSV dipilih sebagai format pertukaran karena salinan yang digunakan dari Kaggle tersedia dalam bentuk tabular dan dapat diunggah langsung melalui BigQuery Console. Pada project ini CSV tidak dikonversi ke Parquet, sehingga laporan tidak mengklaim manfaat optimasi Parquet yang belum diuji. BigQuery dipilih sebagai data warehouse terkelola dengan arsitektur serverless yang menyediakan penyimpanan tabel dan eksekusi SQL tanpa pengelolaan infrastruktur oleh pengguna (Google Cloud, n.d.-a). Fitur tersebut sesuai untuk mengelola lebih dari satu juta baris, memisahkan lapisan Raw/Clean/Prepared, serta menjalankan query validasi dan analisis yang dapat direproduksi.

Project menggunakan BigQuery Sandbox tanpa mengaktifkan billing. Penggunaan Sandbox mengikuti batas penyimpanan, pemrosesan kueri, dan masa kedaluwarsa yang ditetapkan Google. Karena itu, CSV asli tetap disimpan secara lokal sebagai cadangan. File diunggah langsung dari komputer ke BigQuery Console; Cloud Storage tidak digunakan pada tahap impor awal. HDFS/Hadoop tidak dipilih karena project tidak membangun klaster sendiri, sedangkan Looker Studio dipilih untuk visualisasi pada Tahap 8.
