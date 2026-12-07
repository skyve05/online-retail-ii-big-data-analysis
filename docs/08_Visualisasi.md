# BAB 8: VISUALISASI

## Rancangan Dashboard

Visualisasi data dibuat menggunakan Google Looker Studio dengan sumber utama tabel online_retail_analytics dari BigQuery. Dashboard final dibatasi menjadi enam visualisasi sesuai arahan penyusunan project, yaitu tiga kartu KPI, dua grafik analisis, dan satu tabel detail transaksi.

*Tabel 29. Daftar enam visualisasi pada dashboard Looker Studio*

| **Kode** | **Nama Visualisasi**            | **Metrik / Informasi**                                              | **Sumber dan Filter**                                          |
|----------|---------------------------------|---------------------------------------------------------------------|----------------------------------------------------------------|
| V1       | Total Penjualan (£)             | SUM(nilai_transaksi); total keseluruhan £20.476.260,45.             | online_retail_analytics; transaksi valid.                      |
| V2       | Total Invoice                   | 40.077 invoice unik.                                                | online_retail_analytics; transaksi valid.                      |
| V3       | Pelanggan Unik                  | 5.942 CustomerID unik.                                              | online_retail_analytics; bukan jumlah pelanggan RFM.           |
| V4       | Tren Penjualan Bulanan          | Grafik garis penjualan menurut periode bulan.                       | online_retail_analytics; transaksi valid.                      |
| V5       | Penjualan Berdasarkan Negara    | Diagram batang horizontal untuk negara dengan penjualan tertinggi.  | online_retail_analytics; transaksi valid.                      |
| V6       | Tabel Detail Analisis Transaksi | Tanggal, invoice, negara, deskripsi, Quantity, dan nilai_transaksi. | online_retail_analytics; transaksi valid dan interaksi filter. |

Filter transaksi valid pada komponen penjualan menggunakan is_cancellation = FALSE, Quantity \> 0, dan Price \> 0. KPI Pelanggan Unik menghitung 5.942 CustomerID unik yang tersedia pada tabel analytics. Angka ini berbeda dari 5.878 pelanggan pada tabel customer_rfm karena perhitungan RFM hanya memasukkan pelanggan yang memenuhi kriteria pembelian valid.

![Gambar](images/oretail_image31.png)

*Gambar 38. Tampilan tiga KPI dashboard pada kondisi keseluruhan: penjualan, invoice, dan pelanggan unik*

![Gambar](images/oretail_image32.png)

*Gambar 39. Dashboard final V1–V6 dengan tabel detail transaksi ketika filter Country = Australia dipilih*

Tautan dashboard final: \[TEMPEL TAUTAN LOOKER STUDIO YANG DAPAT DIAKSES DOSEN\].

## Filter dan Interaktivitas

Dashboard mendukung interaksi pemilihan periode atau negara pada grafik sehingga KPI, grafik lain, dan tabel detail dapat menyesuaikan selama komponen menggunakan sumber data serta field yang sesuai. V6 berfungsi sebagai tabel detail analisis transaksi yang menampilkan transaction_date, Invoice, Country, Description, Quantity, dan nilai_transaksi. Dengan demikian, pengguna dapat melihat rincian transaksi berdasarkan konteks yang dipilih pada grafik tren atau negara.

Gambar 39 menunjukkan salah satu kondisi interaksi dashboard ketika negara Australia dipilih. Pada saat tangkapan layar dibuat, KPI menampilkan penjualan sebesar £169,28 ribu, 95 invoice, dan 15 pelanggan unik. Angka tersebut merupakan hasil setelah filter Australia diterapkan, bukan nilai keseluruhan dataset. Dalam kondisi tanpa filter negara, KPI keseluruhan menunjukkan penjualan £20.476.260,45, 40.077 invoice, dan 5.942 pelanggan unik.
