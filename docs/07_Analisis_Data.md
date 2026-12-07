# BAB 7: ANALISIS DATA

## Daftar Analisis

*Tabel 18. Daftar query analisis, teknik, dan jenis analisis*

| **Kode** | **Fokus Analisis**                             | **Teknik Utama**                                  | **Jenis Analisis** |
|----------|------------------------------------------------|---------------------------------------------------|--------------------|
| Q01      | Distribusi segmen RFM dan kontribusi Monetary. | GROUP BY, COUNT DISTINCT, SUM, persentase.        | Deskriptif         |
| Q02      | Tren penjualan bulanan.                        | Agregasi per tahun dan bulan.                     | Deskriptif         |
| Q03      | Sepuluh produk dengan penjualan tertinggi.     | Agregasi unit, invoice, dan nilai penjualan.      | Deskriptif         |
| Q04      | Penjualan menurut negara.                      | GROUP BY Country dan agregasi KPI.                | Deskriptif         |
| Q05      | Pola pembatalan bulanan.                       | Filter is_cancellation dan agregasi bulanan.      | Diagnostik         |
| Q06      | Karakteristik Quantity negatif non-pembatalan. | COUNTIF, SUM ABS dan pemeriksaan atribut.         | Diagnostik         |
| Q07      | StockCode dengan Quantity negatif terbesar.    | GROUP BY StockCode dan STRING_AGG.                | Diagnostik         |
| Q08      | Peringkat tiga produk tertinggi per negara.    | CTE dan ROW_NUMBER() OVER (PARTITION BY Country). | Lanjutan           |

Komposisi analisis memenuhi ketentuan minimal empat analisis deskriptif, tiga analisis diagnostik, dan satu analisis lanjutan. Q01–Q04 merupakan analisis deskriptif, Q05–Q07 merupakan analisis diagnostik, sedangkan Q08 menggunakan window function untuk membuat peringkat produk secara terpisah pada setiap negara.

*Tabel 19. Lokasi penyimpanan query analisis di Google BigQuery*

| **Kode** | **Lokasi Kode**                                                                            |
|----------|--------------------------------------------------------------------------------------------|
| Q01      | Google BigQuery → Project big-data-online-retail-ii → Dataset online_retail_ii → Query Q01 |
| Q02      | Google BigQuery → Project big-data-online-retail-ii → Dataset online_retail_ii → Query Q02 |
| Q03      | Google BigQuery → Project big-data-online-retail-ii → Dataset online_retail_ii → Query Q03 |
| Q04      | Google BigQuery → Project big-data-online-retail-ii → Dataset online_retail_ii → Query Q04 |
| Q05      | Google BigQuery → Project big-data-online-retail-ii → Dataset online_retail_ii → Query Q05 |
| Q06      | Google BigQuery → Project big-data-online-retail-ii → Dataset online_retail_ii → Query Q06 |
| Q07      | Google BigQuery → Project big-data-online-retail-ii → Dataset online_retail_ii → Query Q07 |
| Q08      | Google BigQuery → Project big-data-online-retail-ii → Dataset online_retail_ii → Query Q08 |

## Hasil dan Interpretasi

### Q01. Distribusi Segmentasi Pelanggan RFM

Query Q01 menghitung jumlah pelanggan, persentase pelanggan, total Monetary, rata-rata Monetary, dan kontribusi Monetary untuk setiap segmen pelanggan. Sumber data yang digunakan adalah tabel customer_rfm.

*Tabel 20. Distribusi pelanggan dan kontribusi Monetary berdasarkan segmen RFM*

| **Segmen**          | **Pelanggan** | **Persentase** | **Monetary (£)** | **Kontribusi Monetary** |
|---------------------|---------------|----------------|------------------|-------------------------|
| Champions           | 1.299         | 22,10%         | 11.853.813,68    | 68,22%                  |
| Loyal Customers     | 1.402         | 23,85%         | 2.689.755,36     | 15,48%                  |
| At Risk             | 825           | 14,04%         | 1.606.735,40     | 9,25%                   |
| Hibernating         | 1.527         | 25,98%         | 639.600,66       | 3,68%                   |
| Potential Loyalists | 436           | 7,42%          | 380.922,17       | 2,19%                   |
| Others              | 389           | 6,62%          | 203.976,99       | 1,17%                   |
| Total               | 5.878         | 100,00%        | 17.374.804,26    | 100,00%                 |

Hasil menunjukkan bahwa Champions berjumlah 1.299 pelanggan atau 22,10% dari pelanggan RFM, tetapi memberikan kontribusi Monetary sebesar 68,22%. Hibernating merupakan segmen dengan pelanggan terbanyak, yaitu 1.527 pelanggan atau 25,98%, dengan kontribusi Monetary sebesar 3,68%. Perbedaan tersebut menunjukkan bahwa jumlah anggota segmen tidak selalu sebanding dengan kontribusi nilai pembelian.

```sql
SELECT
customer_segment,
COUNT(DISTINCT CustomerID) AS jumlah_pelanggan,
ROUND(
COUNT(DISTINCT CustomerID) * 100.0 /
SUM(COUNT(DISTINCT CustomerID)) OVER (), 2
) AS persentase_pelanggan,
ROUND(SUM(monetary), 2) AS total_monetary,
ROUND(AVG(monetary), 2) AS rata_rata_monetary,
ROUND(
SUM(monetary) * 100.0 / SUM(SUM(monetary)) OVER (), 2
) AS kontribusi_monetary
FROM `big-data-online-retail-ii.online_retail_ii.customer_rfm`
GROUP BY customer_segment
ORDER BY total_monetary DESC;
```

*Gambar 20. Kode SQL Q01 untuk menghitung distribusi segmen pelanggan RFM*

![Gambar](images/oretail_image21.png)

*Gambar 21. Hasil query Q01 berupa jumlah pelanggan, persentase, Monetary, dan kontribusi per segmen*

### Q02. Tren Penjualan Bulanan

Query Q02 mengelompokkan transaksi penjualan valid berdasarkan tahun dan bulan. Metrik yang dihitung mencakup invoice unik, total unit, pelanggan unik, dan total nilai penjualan. Transaksi pembatalan, kuantitas tidak positif, dan harga tidak valid tidak dimasukkan ke dalam perhitungan penjualan.

*Tabel 21. Contoh periode dan nilai penjualan pada hasil query Q02*

| **Periode**    | **Total Penjualan (£)** |
|----------------|-------------------------|
| Desember 2009  | 822.483,95              |
| September 2010 | 921.696,99              |
| Oktober 2010   | 1.161.902,22            |
| November 2010  | 1.464.293,14            |
| Desember 2010  | 821.452,73              |

Di antara periode yang ditampilkan pada hasil query, November 2010 mencatat penjualan tertinggi sebesar £1.464.293,14. Perubahan penjualan bulanan dapat menjadi masukan untuk perencanaan persediaan dan kapasitas operasional. Namun, dataset tidak menyediakan informasi promosi atau faktor eksternal, sehingga penyebab kenaikan tidak dapat ditentukan hanya dari hasil agregasi ini.

```sql
SELECT
tahun,
bulan,
FORMAT('%04d-%02d', tahun, bulan) AS periode,
COUNT(DISTINCT Invoice) AS jumlah_invoice,
SUM(Quantity) AS total_unit,
COUNT(DISTINCT CustomerID) AS jumlah_pelanggan,
ROUND(SUM(nilai_transaksi), 2) AS total_penjualan
FROM `big-data-online-retail-ii.online_retail_ii.online_retail_analytics`
WHERE is_cancellation = FALSE
AND Quantity > 0
AND Price > 0
GROUP BY tahun, bulan
ORDER BY tahun, bulan;
```

*Gambar 22. Kode SQL Q02 untuk menghitung tren penjualan bulanan*

![Gambar](images/oretail_image22.png)

*Gambar 23. Hasil query Q02 mengenai tren penjualan bulanan*

### Q03. Sepuluh Produk dengan Penjualan Tertinggi

Query Q03 mengidentifikasi sepuluh produk dengan nilai penjualan tertinggi. Perhitungan hanya memasukkan transaksi valid dan mengecualikan kode StockCode M, DOT, dan POST serta baris yang tidak memiliki Description.

*Tabel 22. Sepuluh produk dengan penjualan tertinggi berdasarkan hasil query Q03*

| **Produk**                     | **Unit Terjual** | **Invoice** | **Penjualan (£)** |
|--------------------------------|------------------|-------------|-------------------|
| REGENCY CAKESTAND 3 TIER       | 26.478           | 3.918       | 330.590,32        |
| WHITE HANGING HEART T-LIGHT    | 94.142           | 5.356       | 257.546,20        |
| PAPER CRAFT, LITTLE BIRDIE     | 80.995           | 1           | 168.469,60        |
| PARTY BUNTING                  | 28.200           | 2.674       | 148.318,28        |
| JUMBO BAG RED RETROSPOT        | 77.280           | 3.245       | 145.961,83        |
| ASSORTED COLOUR BIRD ORNAMENT  | 80.082           | 2.807       | 129.324,49        |
| PAPER CHAIN KIT 50'S CHRISTMAS | 35.084           | 2.018       | 117.760,29        |
| MEDIUM CERAMIC TOP STORAGE JAR | 78.033           | 247         | 81.700,92         |
| CHILLI LIGHTS                  | 15.841           | 1.135       | 80.540,88         |
| ROTATING SILVER ANGELS T-LIGHT | 31.409           | 756         | 71.300,40         |

REGENCY CAKESTAND 3 TIER memiliki nilai penjualan tertinggi, sementara WHITE HANGING HEART T-LIGHT memiliki jumlah unit dan invoice lebih tinggi. PAPER CRAFT, LITTLE BIRDIE tercatat dalam satu invoice dengan kuantitas besar. Hasil ini perlu dibaca dengan memperhatikan transaksi grosir, karena satu invoice dapat menyumbang jumlah unit dan nilai yang tinggi.

```sql
SELECT
StockCode,
Description,
SUM(Quantity) AS total_unit_terjual,
COUNT(DISTINCT Invoice) AS jumlah_invoice,
ROUND(SUM(nilai_transaksi), 2) AS total_penjualan
FROM `big-data-online-retail-ii.online_retail_ii.online_retail_analytics`
WHERE is_cancellation = FALSE
AND Quantity > 0
AND Price > 0
AND StockCode NOT IN ('M', 'DOT', 'POST')
AND Description IS NOT NULL
GROUP BY StockCode, Description
ORDER BY total_penjualan DESC
LIMIT 10;
```

*Gambar 24. Kode SQL Q03 untuk menentukan sepuluh produk dengan penjualan tertinggi*

![Gambar](images/oretail_image23.png)

*Gambar 25. Hasil query Q03 berupa sepuluh produk dengan penjualan tertinggi*

### Q04. Penjualan Berdasarkan Negara

Query Q04 menghitung jumlah invoice, pelanggan unik, total unit, dan nilai penjualan untuk masing-masing negara. Hasil diurutkan berdasarkan nilai penjualan dari yang terbesar dan dibatasi pada sepuluh negara teratas.

*Tabel 23. Sepuluh negara dengan penjualan tertinggi pada hasil query Q04*

| **Negara**     | **Invoice** | **Pelanggan** | **Unit**  | **Penjualan (£)** |
|----------------|-------------|---------------|-----------|-------------------|
| United Kingdom | 36.535      | 5.350         | 9.187.753 | 17.410.196,12     |
| EIRE           | 626         | 5             | 336.329   | 658.767,31        |
| Netherlands    | 228         | 22            | 383.879   | 554.038,09        |
| Germany        | 789         | 107           | 225.154   | 425.019,71        |
| France         | 622         | 95            | 271.901   | 350.456,09        |
| Australia      | 95          | 15            | 103.759   | 169.283,46        |
| Spain          | 154         | 41            | 50.307    | 108.332,49        |
| Switzerland    | 93          | 22            | 52.762    | 100.685,59        |
| Sweden         | 105         | 19            | 88.633    | 91.869,82         |
| Denmark        | 43          | 12            | 237.471   | 68.580,69         |

United Kingdom mendominasi penjualan dengan nilai £17.410.196,12 atau sekitar 85,03% dari keseluruhan penjualan valid yang dihitung. Negara EIRE, Netherlands, Germany, dan France berada pada urutan berikutnya. Hasil ini menunjukkan konsentrasi penjualan pada pasar Inggris, tetapi tidak menjelaskan penyebab dominasi tersebut.

```sql
SELECT
Country,
COUNT(DISTINCT Invoice) AS jumlah_invoice,
COUNT(DISTINCT CustomerID) AS jumlah_pelanggan,
SUM(Quantity) AS total_unit,
ROUND(SUM(nilai_transaksi), 2) AS total_penjualan
FROM `big-data-online-retail-ii.online_retail_ii.online_retail_analytics`
WHERE is_cancellation = FALSE
AND Quantity > 0
AND Price > 0
GROUP BY Country
ORDER BY total_penjualan DESC
LIMIT 10;
```

*Gambar 26. Kode SQL Q04 untuk menghitung penjualan berdasarkan negara*

![Gambar](images/oretail_image24.png)

*Gambar 27. Hasil query Q04 mengenai penjualan berdasarkan negara*

### Q05. Pola Pembatalan Bulanan

Query Q05 berfokus pada invoice pembatalan yang ditandai oleh is_cancellation = TRUE. Agregasi dilakukan per tahun dan bulan, dengan metrik jumlah invoice pembatalan, jumlah baris, total unit absolut, dan nilai transaksi terkait.

*Tabel 24. Contoh hasil agregasi pembatalan pada beberapa periode*

| **Periode**   | **Invoice** | **Baris** | **Unit Absolut** | **Nilai Terkait (£)** |
|---------------|-------------|-----------|------------------|-----------------------|
| Desember 2009 | 401         | 1.013     | 10.016           | 25.835,45             |
| Januari 2010  | 300         | 686       | 3.880            | 28.675,61             |
| Maret 2010    | 407         | 841       | 4.477            | 67.668,02             |
| Oktober 2010  | 476         | 1.037     | 11.500           | 81.290,74             |
| November 2010 | 576         | 1.192     | 17.716           | 47.595,94             |
| Januari 2011  | 260         | 700       | 79.844           | 131.363,05            |

Jumlah invoice dan unit pembatalan berfluktuasi antarbulan. Pada contoh periode yang ditampilkan, November 2010 mencatat 576 invoice pembatalan, sedangkan Januari 2011 mencatat 79.844 unit absolut. Nilai transaksi terkait tidak otomatis sama dengan kerugian bersih atau uang yang hilang, karena dataset tidak menyediakan komponen biaya dan penyelesaian transaksi secara lengkap.

```sql
SELECT
tahun,
bulan,
FORMAT('%04d-%02d', tahun, bulan) AS periode,
COUNT(DISTINCT Invoice) AS jumlah_invoice_batal,
COUNT(*) AS jumlah_baris_pembatalan,
SUM(ABS(Quantity)) AS total_unit_dibatalkan,
ROUND(SUM(ABS(nilai_transaksi)), 2) AS nilai_transaksi_dibatalkan
FROM `big-data-online-retail-ii.online_retail_ii.online_retail_analytics`
WHERE is_cancellation = TRUE
GROUP BY tahun, bulan
ORDER BY tahun, bulan;
```

*Gambar 28. Kode SQL Q05 untuk menganalisis pola pembatalan bulanan*

![Gambar](images/oretail_image25.png)

*Gambar 29. Hasil query Q05 mengenai jumlah invoice, baris, unit, dan nilai transaksi pembatalan per bulan*

### Q06. Karakteristik Quantity Negatif Non-Pembatalan

Query Q06 menelaah baris dengan Quantity negatif yang bukan bagian dari invoice pembatalan. Pemeriksaan dilakukan terhadap negara, jumlah invoice, jumlah baris, total unit absolut, CustomerID kosong, dan Price nol.

*Tabel 25. Ringkasan karakteristik transaksi Quantity negatif non-pembatalan*

| **Negara**     | **Invoice** | **Baris** | **Unit Absolut** | **CustomerID Kosong** | **Price = 0** |
|----------------|-------------|-----------|------------------|-----------------------|---------------|
| United Kingdom | 3.393       | 3.393     | 569.314          | 3.393                 | 3.393         |

Hasil query menunjukkan bahwa seluruh 3.393 baris Quantity negatif non-pembatalan berasal dari United Kingdom. Seluruh baris tidak memiliki CustomerID dan seluruhnya memiliki Price = 0. Dengan kondisi tersebut, data belum cukup untuk mengidentifikasi pelanggan yang melakukan retur maupun menghitung nilai kerugian moneter.

```sql
SELECT
Country,
COUNT(DISTINCT Invoice) AS jumlah_invoice,
COUNT(*) AS jumlah_baris,
SUM(ABS(Quantity)) AS total_unit_negatif,
COUNTIF(CustomerID IS NULL) AS customer_id_kosong,
COUNTIF(Price = 0) AS price_nol
FROM `big-data-online-retail-ii.online_retail_ii.online_retail_analytics`
WHERE is_negative_qty_non_c = TRUE
GROUP BY Country
ORDER BY jumlah_baris DESC;
```

*Gambar 30. Kode SQL Q06 untuk menganalisis karakteristik Quantity negatif non-pembatalan*

![Gambar](images/oretail_image26.png)

*Gambar 31. Hasil query Q06 berupa karakteristik Quantity negatif non-pembatalan*

### Q07. StockCode dengan Quantity Negatif Terbesar

Query Q07 mengurutkan StockCode berdasarkan jumlah absolut Quantity negatif pada transaksi non-pembatalan. Deskripsi produk digabungkan berdasarkan StockCode menggunakan STRING_AGG agar kode produk tidak terpecah menjadi beberapa baris karena variasi penulisan deskripsi.

*Tabel 26. Sepuluh StockCode dengan Quantity negatif absolut terbesar*

| **StockCode** | **Deskripsi yang Teramati**  | **Invoice** | **Unit Absolut** |
|---------------|------------------------------|-------------|------------------|
| 84016         | Ebay sales by the box        | 5           | 20.899           |
| 23005         | Printing smudges/thrown away | 2           | 19.200           |
| 20852         | Given away                   | 5           | 18.800           |
| 22126         | Given away                   | 3           | 16.400           |
| 22197         | Deskripsi tidak tersedia     | 2           | 10.220           |
| 22759         | Check                        | 2           | 9.927            |
| 23003         | Printing smudges/thrown away | 1           | 9.058            |
| 16235         | ?                            | 1           | 9.000            |
| 10120         | Zebra invoicing error        | 1           | 9.000            |
| 22752         | Deskripsi tidak tersedia     | 1           | 6.000            |

Deskripsi yang muncul meliputi Given away, Printing smudges/thrown away, Ebay sales by the box, Check, dan Zebra invoicing error. Ragam keterangan tersebut menunjukkan bahwa Quantity negatif dapat mencerminkan penyesuaian internal, barang yang diberikan, atau koreksi pencatatan. Karena itu, semua baris Quantity negatif tidak dapat langsung disebut sebagai retur konsumen.

```sql
SELECT
StockCode,
COALESCE(
STRING_AGG(DISTINCT Description, ' | '),
'Deskripsi tidak tersedia'
) AS deskripsi_produk,
COUNT(DISTINCT Invoice) AS jumlah_invoice,
COUNT(*) AS jumlah_baris,
SUM(ABS(Quantity)) AS total_unit_negatif
FROM `big-data-online-retail-ii.online_retail_ii.online_retail_analytics`
WHERE is_negative_qty_non_c = TRUE
GROUP BY StockCode
ORDER BY total_unit_negatif DESC
LIMIT 10;
```

*Gambar 32. Kode SQL Q07 untuk menentukan StockCode dengan Quantity negatif terbesar*

![Gambar](images/oretail_image27.png)

*Gambar 33. Hasil query Q07 berupa sepuluh StockCode dengan Quantity negatif absolut terbesar*

### Q08. Ranking Produk per Negara dengan Window Function

Query Q08 merupakan analisis lanjutan yang menggunakan Common Table Expression (CTE) dan fungsi window ROW_NUMBER(). Produk diagregasi berdasarkan negara dan StockCode, kemudian diberi peringkat secara terpisah pada setiap negara menggunakan PARTITION BY Country. Hasil akhir hanya menampilkan tiga produk teratas untuk masing-masing negara.

*Tabel 27. Cuplikan tiga produk teratas per negara pada hasil query Q08*

| **Negara** | **Peringkat** | **StockCode – Deskripsi Produk**    | **Unit** | **Invoice** |
|------------|---------------|-------------------------------------|----------|-------------|
| Australia  | 1             | 23084 – RABBIT NIGHT LIGHT          | 1.884    | 6           |
| Australia  | 2             | 22423 – REGENCY CAKESTAND 3 TIER    | 266      | 9           |
| Australia  | 3             | 21731 – RED TOADSTOOL LED NIGHT LI… | 1.668    | 13          |
| Austria    | 1             | 15056N – EDWARDIAN PARASOL NATURAL  | 120      | 4           |
| Austria    | 2             | 15056BL – EDWARDIAN PARASOL BLACK   | 108      | 4           |
| Austria    | 3             | 20679 – EDWARDIAN PARASOL RED       | 108      | 4           |
| Belgium    | 1             | 22326 – ROUND SNACK BOXES SET OF…   | 504      | 49          |
| Belgium    | 2             | 22630 – DOLLY GIRL LUNCH BOX        | 572      | 34          |
| Belgium    | 3             | 22629 – SPACEBOY LUNCH BOX          | 560      | 35          |

Hasil query memperlihatkan bahwa peringkat produk dimulai kembali dari angka satu untuk setiap negara. Pada cuplikan hasil terlihat negara Australia, Austria, Bahrain, dan Belgium. Pendekatan ini memungkinkan perbandingan produk teratas secara lokal pada masing-masing pasar, bukan hanya berdasarkan peringkat penjualan global.

Pada cuplikan tersebut, REGENCY CAKESTAND 3 TIER yang memiliki penjualan tertinggi secara keseluruhan pada Q03 hanya menempati peringkat kedua di Australia, sedangkan peringkat pertama ditempati RABBIT NIGHT LIGHT dengan 1.884 unit dari 6 invoice. Di Belgium, peringkat pertama ditempati StockCode 22326 dengan 504 unit dari 49 invoice. Nilai total penjualan setiap baris dapat dilihat pada Gambar hasil query Q08.

```sql
WITH agregat AS (
SELECT
Country,
StockCode,
STRING_AGG(DISTINCT Description, ' | ') AS deskripsi_produk,
SUM(Quantity) AS total_unit,
COUNT(DISTINCT Invoice) AS jumlah_invoice,
ROUND(SUM(nilai_transaksi), 2) AS total_penjualan
FROM `big-data-online-retail-ii.online_retail_ii.online_retail_analytics`
WHERE is_cancellation = FALSE
AND Quantity > 0
AND Price > 0
AND StockCode NOT IN ('M', 'DOT', 'POST')
AND Description IS NOT NULL
GROUP BY Country, StockCode
), ranking AS (
SELECT
*,
ROW_NUMBER() OVER (
PARTITION BY Country
ORDER BY total_penjualan DESC
) AS peringkat
FROM agregat
)
SELECT
Country, peringkat, StockCode, deskripsi_produk,
total_unit, jumlah_invoice, total_penjualan
FROM ranking
WHERE peringkat <= 3
ORDER BY Country, peringkat;
```

*Gambar 34. Kode SQL Q08 untuk membuat peringkat produk per negara dengan window function*

![Gambar](images/oretail_image28.png)

*Gambar 35. Hasil query Q08 yang menampilkan tiga peringkat produk pada setiap negara*

## Performa dan Optimasi

Performa query dievaluasi dari durasi, bytes processed, bytes billed, dan slot milliseconds pada informasi Job Details di BigQuery. Seluruh query selesai dalam waktu kurang dari satu detik pada sesi pengujian yang terdokumentasi.

*Tabel 28. Ringkasan performa eksekusi query Q01–Q08*

| **Query** | **Durasi** | **Bytes Processed** | **Bytes Billed** | **Slot Milliseconds** |
|-----------|------------|---------------------|------------------|-----------------------|
| Q01       | 128 ms     | 167,69 KB           | 10 MB            | 14                    |
| Q02       | 199 ms     | 38,62 MB            | 39 MB            | 1.299                 |
| Q03       | 267 ms     | 59,78 MB            | 60 MB            | 1.806                 |
| Q04       | 190 ms     | 45,91 MB            | 46 MB            | 608                   |
| Q05       | 163 ms     | 32,53 MB            | 33 MB            | 255                   |
| Q06       | 172 ms     | 45,91 MB            | 46 MB            | 177                   |
| Q07       | 183 ms     | 51,90 MB            | 52 MB            | 254                   |
| Q08       | 255 ms     | 74,96 MB            | 75 MB            | 2.276                 |

Q01 memproses data paling sedikit, yaitu 167,69 KB, tetapi nilai bytes billed yang ditampilkan adalah 10 MB. Q08 memproses data paling banyak, yaitu 74,96 MB, dan memiliki slot milliseconds tertinggi sebesar 2.276 ms. Slot milliseconds merupakan akumulasi waktu komputasi slot dan tidak sama dengan durasi elapsed time. Tabel analitik belum menerapkan partisi dan clustering, sehingga optimasi tersebut dapat dievaluasi pada pengembangan berikutnya.

![Gambar](images/oretail_image29.png)

*Gambar 36. Job Details Q01 sebagai bukti performa query dengan pemrosesan data paling kecil*

![Gambar](images/oretail_image30.png)

*Gambar 37. Job Details Q08 sebagai bukti performa query dengan bytes processed dan slot milliseconds tertinggi*

## Pemodelan Machine Learning

Pemodelan machine learning tidak dilakukan pada project ini. Analisis berfokus pada query SQL deskriptif, diagnostik, dan lanjutan (window function) terhadap tabel analitik online_retail_analytics dan customer_rfm.
