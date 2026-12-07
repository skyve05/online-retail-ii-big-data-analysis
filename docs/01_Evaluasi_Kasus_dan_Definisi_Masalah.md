# BAB 1: EVALUASI KASUS DAN DEFINISI MASALAH

## Latar Belakang

Perdagangan ritel online menghasilkan catatan transaksi yang dapat digunakan untuk memahami perilaku pembelian, kontribusi pelanggan, kinerja produk, dan perubahan permintaan dari waktu ke waktu. Setiap baris transaksi dapat memuat identitas invoice, kode dan deskripsi produk, kuantitas, waktu transaksi, harga satuan, identitas pelanggan, serta negara pelanggan. Jika dianalisis bersama, atribut tersebut membantu pengelola ritel menyusun keputusan yang lebih terukur mengenai retensi pelanggan, pengelolaan produk, dan evaluasi transaksi pembatalan atau retur.

Project ini menggunakan dataset Online Retail II. Menurut UCI Machine Learning Repository, dataset tersebut berisi 1.067.371 catatan transaksi dari perusahaan ritel online non-toko yang terdaftar di Inggris, dengan periode 1 Desember 2009 sampai 9 Desember 2011. Perusahaan dalam deskripsi dataset terutama menjual produk hadiah untuk berbagai kesempatan dan memiliki pelanggan yang sebagian merupakan pedagang grosir (Chen, 2012). Dataset menyediakan delapan atribut transaksi yang dapat dipakai untuk analisis pelanggan, produk, waktu, dan wilayah.

Tiga persoalan analitis menjadi fokus project ini. Pertama, transaksi yang berulang dari pelanggan dapat digunakan untuk membentuk segmentasi RFM (Recency, Frequency, Monetary), sehingga pelanggan dengan pola nilai dan aktivitas berbeda dapat dikenali. Kedua, data memuat nomor invoice yang diawali huruf “C” sebagai penanda pembatalan, serta kuantitas negatif yang perlu diperiksa sebagai indikasi transaksi retur atau penyesuaian. Ketiga, waktu transaksi, harga, kuantitas, produk, dan negara dapat digunakan untuk melihat dinamika penjualan. UCI menjelaskan bahwa invoice berawalan huruf “C” menunjukkan pembatalan transaksi (Chen, 2012).

Analisis ini penting karena keputusan pemasaran dan operasional tidak cukup hanya didasarkan pada total penjualan. Pengelola juga perlu mengetahui pelanggan mana yang memberikan kontribusi terbesar, kapan pembatalan atau pengembalian terjadi, produk mana yang sering muncul dalam transaksi bermasalah, serta bagaimana penjualan berubah menurut bulan dan negara. Hasil project akan disajikan sebagai temuan deskriptif dan diagnostik berbasis data historis; project ini tidak menyimpulkan hubungan sebab-akibat karena dataset tidak menyediakan seluruh konteks strategi, promosi, maupun kondisi operasional perusahaan.

## Pertanyaan Analisis dan Indikator

*Tabel 1. Pertanyaan analisis, indikator, dan metrik yang digunakan dalam project*

| **Kode** | **Pertanyaan Analisis**                                                                                                                                          | **KPI / Metrik**                                                                                                                          | **Jenis Analisis** |
|----------|------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------|--------------------|
| Q1       | Bagaimana distribusi segmen pelanggan berdasarkan Recency, Frequency, dan Monetary (RFM), serta segmen mana yang memberikan kontribusi nilai pembelian terbesar? | Jumlah pelanggan per segmen; skor R, F, M; total dan rata-rata Monetary per segmen; proporsi kontribusi nilai pembelian.                  | Deskriptif         |
| Q2       | Bagaimana pola pembatalan dan transaksi berkuantitas negatif menurut waktu, produk, dan negara?                                                                  | Jumlah baris invoice berawalan C; jumlah baris Quantity negatif; nilai/kuantitas negatif; tingkat kejadian per produk, bulan, dan negara. | Diagnostik         |
| Q3       | Bagaimana dinamika penjualan menurut bulan, tahun, produk, dan negara selama periode dataset?                                                                    | Nilai penjualan bruto terdefinisi; jumlah unit positif; jumlah invoice; jumlah pelanggan teridentifikasi; rata-rata nilai invoice.        | Deskriptif         |

Definisi operasional KPI akan diterapkan secara konsisten pada query analisis. Untuk RFM, perhitungan pelanggan hanya dilakukan pada baris yang memiliki Customer ID dan memenuhi kriteria transaksi pembelian yang ditetapkan. Untuk analisis penjualan, transaksi anonim tetap dapat dihitung apabila memenuhi kriteria transaksi penjualan yang valid. Pembatalan berawalan C dan kuantitas negatif non-C dilaporkan secara terpisah agar tidak terjadi penghitungan ganda atau salah klasifikasi.

## Tujuan dan Manfaat

Tujuan umum project ini adalah menerapkan alur analitik Big Data pada dataset transaksi ritel online untuk menghasilkan informasi mengenai segmentasi pelanggan, pola pembatalan/retur, serta dinamika penjualan dengan menggunakan BigQuery dan Looker Studio.

1.  Mengidentifikasi kelompok pelanggan berdasarkan tiga komponen RFM dan mengukur kontribusi nilai pembelian masing-masing kelompok.

2.  Mengukur dan membandingkan pola invoice pembatalan serta baris transaksi berkuantitas negatif berdasarkan waktu, produk, dan negara.

3.  Menggambarkan perubahan penjualan secara temporal dan geografis serta mengidentifikasi produk dan pasar dengan kontribusi transaksi terbesar.

4.  Membangun alur pengolahan data yang dapat ditelusuri melalui lapisan Raw, Clean, dan Prepared, disertai query SQL dan bukti eksekusi.

5.  Menyajikan hasil analisis dalam dashboard interaktif agar informasi lebih mudah dipahami dan digunakan sebagai bahan pertimbangan bisnis.

Manfaat akademis project adalah memberikan contoh penerapan siklus analitik data dari identifikasi sumber hingga pemanfaatan hasil. Manfaat praktisnya adalah menyediakan kerangka informasi yang dapat membantu pengambil keputusan merancang program retensi pelanggan, meninjau proses penanganan pembatalan/retur, serta mengevaluasi produk dan pasar. Rekomendasi yang dihasilkan tetap perlu disesuaikan dengan konteks operasional perusahaan karena dataset bersifat historis dan tidak memuat seluruh variabel bisnis.

## Justifikasi Pendekatan Big Data

File CSV yang digunakan berisi 1.067.371 baris, delapan kolom, dan berukuran 94.850.204 byte (sekitar 94,85 MB). Dataset memenuhi syarat volume project melalui ambang minimal 500.000 baris, walaupun ukuran berkasnya belum mencapai alternatif 500 MB. Metadata UCI juga mencatat 1.067.371 instances (Chen, 2012).

Satu worksheet Microsoft Excel dibatasi hingga 1.048.576 baris, sehingga dataset ini melampaui batas tersebut sebanyak 18.795 baris (Microsoft, n.d.). Python/Pandas tetap dapat mengolah data pada mesin dengan memori memadai. BigQuery dipilih bukan karena Pandas tidak mampu membaca dataset, melainkan untuk menyediakan penyimpanan terpusat, pengelolaan tabel, dan eksekusi SQL yang mudah direproduksi.

BigQuery merupakan data warehouse terkelola dengan arsitektur serverless untuk penyimpanan dan analisis SQL tanpa pengelolaan infrastruktur komputasi oleh pengguna (Google Cloud, n.d.-a). BigQuery menyimpan tabel Raw, Clean, dan Prepared. Python/Pandas di Google Colab akan digunakan untuk profiling, mereproduksi aturan cleaning, dan memvalidasi hasil secara silang pada Tahap 5; Looker Studio digunakan pada tahap visualisasi.

Project menggunakan BigQuery Sandbox tanpa mengaktifkan penagihan. Sandbox memiliki kuota dan batas penggunaan yang perlu diperhatikan sesuai ketentuan akun (Google Cloud, n.d.-b). Karena itu, CSV asli tetap disimpan secara lokal sebagai cadangan dan hasil pekerjaan perlu didokumentasikan.

*Tabel 2. Pertimbangan pemilihan pendekatan Big Data*

| **Pertimbangan**                 | **Penjelasan**                                                                                                                                                                                          |
|----------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Ukuran data dan laju pertumbuhan | 1.067.371 baris, 8 kolom, ukuran CSV 94,85 MB. Dataset merupakan snapshot historis; laju pertumbuhan streaming tidak tersedia.                                                                          |
| Keterbatasan alat konvensional   | Jumlah baris melampaui batas satu worksheet Excel sebanyak 18.795 baris. Pandas masih dapat digunakan pada mesin dengan memori memadai, tetapi pengolahan berulang perlu pengendalian memori dan waktu. |
| Manfaat platform yang dipilih    | BigQuery menyediakan penyimpanan tabel dan eksekusi SQL terkelola; Python/Pandas mendukung profiling dan validasi; Looker Studio menyajikan hasil secara visual.                                        |
| Biaya dan kelayakan              | BigQuery Sandbox digunakan tanpa mengaktifkan billing. Penggunaan mengikuti kuota dan batas Sandbox; tabel serta hasil perlu didokumentasikan dan dicadangkan.                                          |
