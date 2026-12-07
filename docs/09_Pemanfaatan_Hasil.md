# BAB 9: PEMANFAATAN HASIL

## Insight Utama

Hasil delapan query menghasilkan beberapa temuan yang relevan untuk memahami kontribusi pelanggan, dinamika penjualan, serta kualitas pencatatan pembatalan dan transaksi berkuantitas negatif. Temuan disajikan dalam bentuk agregat dan tidak dimaksudkan sebagai bukti hubungan sebab-akibat.

*Tabel 30. Insight utama berdasarkan hasil analisis Q01–Q08*

| **No.** | **Temuan dan bukti**                                                                                                                                                                                                                                                               | **Makna**                                                                                                                                              | **Rekomendasi**                                                                                                                                                                   |
|---------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 1       | Q01 menunjukkan Champions berjumlah 1.299 pelanggan (22,10%) tetapi menyumbang £11.853.813,68 atau 68,22% Monetary. Hibernating merupakan segmen terbesar (1.527 pelanggan; 25,98%) dengan kontribusi 3,68%, sedangkan At Risk berjumlah 825 pelanggan (14,04%).                   | Kontribusi nilai pembelian terkonsentrasi pada sebagian kecil pelanggan; jumlah anggota segmen tidak sebanding dengan nilai yang disumbangkan.         | Prioritaskan program retensi dan loyalitas untuk Champions. Jalankan kampanye reaktivasi terukur untuk Hibernating dan At Risk berdasarkan pembelian ulang dan perubahan Recency. |
| 2       | Q02 menunjukkan November 2010 mencatat penjualan £1.464.293,14, tertinggi di antara periode yang ditampilkan, diikuti Oktober 2010 sebesar £1.161.902,22.                                                                                                                          | Penjualan berfluktuasi antarbulan dan meningkat menjelang akhir tahun pada periode yang ditampilkan; penyebabnya tidak dapat ditetapkan dari data ini. | Gunakan tren bulanan sebagai masukan perencanaan stok dan kapasitas, sambil memeriksa periode lain sebelum menetapkan pola musiman.                                               |
| 3       | Q03 menunjukkan REGENCY CAKESTAND 3 TIER memiliki penjualan tertinggi (£330.590,32; 3.918 invoice), sedangkan WHITE HANGING HEART T-LIGHT memiliki unit (94.142) dan invoice (5.356) lebih banyak. PAPER CRAFT, LITTLE BIRDIE masuk sepuluh besar dari satu invoice (80.995 unit). | Peringkat produk dipengaruhi transaksi grosir; satu invoice berkuantitas besar dapat menaikkan peringkat produk secara signifikan.                     | Sajikan peringkat produk bersama jumlah invoice dan periksa transaksi berkuantitas sangat besar sebelum digunakan sebagai dasar keputusan stok.                                   |
| 4       | Q04 menunjukkan United Kingdom menghasilkan £17.410.196,12 atau sekitar 85,03% dari penjualan valid, diikuti EIRE (£658.767,31) dan Netherlands (£554.038,09).                                                                                                                     | Penjualan terkonsentrasi pada pasar Inggris.                                                                                                           | Pertahankan kualitas layanan di United Kingdom dan evaluasi peluang pasar EIRE, Netherlands, Germany, dan France menggunakan indikator penjualan dan biaya layanan.               |
| 5       | Q05 menunjukkan November 2010 mencatat 576 invoice pembatalan, sedangkan Januari 2011 mencatat 260 invoice pembatalan dengan 79.844 unit absolut.                                                                                                                                  | Pembatalan berfluktuasi antarbulan; nilai transaksi terkait tidak otomatis sama dengan kerugian bersih.                                                | Pantau pembatalan secara periodik dan telusuri bulan dengan lonjakan unit pembatalan.                                                                                             |
| 6       | Q06 menemukan 3.393 baris Quantity negatif non-pembatalan; seluruhnya berasal dari United Kingdom, tidak memiliki CustomerID, dan memiliki Price = 0.                                                                                                                              | Data belum cukup untuk mengidentifikasi pelanggan yang melakukan retur maupun menghitung nilai kerugian moneter.                                       | Tinjau proses pencatatan dan klasifikasi transaksi Quantity negatif.                                                                                                              |
| 7       | Q07 menemukan deskripsi seperti Given away, Printing smudges/thrown away, Ebay sales by the box, dan Zebra invoicing error pada StockCode dengan Quantity negatif terbesar.                                                                                                        | Quantity negatif dapat mencakup koreksi atau penyesuaian internal, bukan hanya retur konsumen.                                                         | Tambahkan kode alasan untuk setiap transaksi Quantity negatif agar retur, barang rusak, dan penyesuaian internal dapat dibedakan.                                                 |
| 8       | Q08 menunjukkan peringkat produk berbeda antarnegara. Di Australia, peringkat pertama ditempati RABBIT NIGHT LIGHT (1.884 unit; 6 invoice), sedangkan REGENCY CAKESTAND 3 TIER berada di peringkat kedua.                                                                          | Produk dengan penjualan tertinggi secara keseluruhan belum tentu menjadi produk unggulan di setiap negara.                                             | Gunakan peringkat produk per negara untuk menyesuaikan penawaran dan persediaan pada masing-masing pasar.                                                                         |

## Jawaban atas Pertanyaan Analisis

*Tabel 31. Jawaban atas pertanyaan analisis berdasarkan hasil query*

| **Pertanyaan Analisis**                                                    | **Jawaban Berdasarkan Hasil Query**                                                                                                                                                                                                      |
|----------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Q1 - Bagaimana distribusi segmen pelanggan dan kontribusi nilai pembelian? | Champions menyumbang kontribusi Monetary terbesar, yaitu 68,22%, sedangkan Hibernating memiliki jumlah anggota paling banyak, yaitu 25,98% dari pelanggan RFM.                                                                           |
| Q2 - Bagaimana pola pembatalan dan transaksi berkuantitas negatif?         | Pembatalan berfluktuasi antarbulan. Baris Quantity negatif non-pembatalan pada Q06 seluruhnya memiliki CustomerID kosong dan Price nol, sehingga tidak dapat dipastikan sebagai retur pelanggan atau dihitung nilai kerugiannya.         |
| Q3 - Bagaimana dinamika penjualan menurut waktu, produk, dan negara?       | Penjualan berubah antarbulan; November 2010 merupakan salah satu periode tertinggi yang ditampilkan. REGENCY CAKESTAND 3 TIER memiliki nilai penjualan tertinggi pada Q03, dan United Kingdom menyumbang sekitar 85,03% penjualan valid. |

## Rekomendasi Tindakan

1.  Tim pemasaran dapat mempertahankan pelanggan Champions dan Loyal Customers melalui program loyalitas, penawaran yang relevan, serta pemantauan perubahan frekuensi pembelian.

2.  Tim CRM dapat merancang kampanye reaktivasi terpisah untuk Hibernating dan At Risk, kemudian mengevaluasi keberhasilan melalui tingkat pembelian ulang dan perubahan Recency.

3.  Tim penjualan dan persediaan dapat menggunakan tren bulanan sebagai masukan untuk pengaturan stok dan kapasitas, sambil memeriksa data periode lain sebelum menetapkan pola musiman secara permanen.

4.  Tim operasional perlu meninjau proses pencatatan invoice pembatalan dan Quantity negatif, termasuk alasan koreksi, barang rusak, barang yang diberikan, dan penyesuaian internal.

5.  Tim data dapat menambahkan aturan validasi atau kode alasan untuk transaksi Quantity negatif agar CustomerID, Price, dan alasan penyesuaian dapat ditelusuri.

6.  Tim bisnis dapat menjaga kualitas layanan pada pasar United Kingdom sekaligus mengevaluasi peluang pasar EIRE, Netherlands, Germany, dan France menggunakan indikator penjualan dan biaya layanan.

## Keterbatasan dan Pengembangan

1.  Dataset bersifat historis dan hanya mencakup periode 1 Desember 2009 sampai 9 Desember 2011, sehingga tidak menggambarkan kondisi ritel saat ini.

2.  Data tidak menyediakan informasi lengkap tentang biaya, margin, promosi, alasan retur, pengiriman, atau kepuasan pelanggan.

3.  CustomerID kosong pada sebagian baris menyebabkan tidak semua transaksi dapat dimasukkan ke dalam perhitungan RFM.

4.  Sebagian baris Quantity negatif mempunyai Price nol dan CustomerID kosong, sehingga nilai moneter dan identitas pelanggan tidak dapat ditelusuri.

5.  Analisis agregat menunjukkan pola dan perbedaan distribusi, tetapi tidak membuktikan hubungan sebab-akibat.

6.  Partisi dan clustering BigQuery belum diterapkan. Pengembangan selanjutnya dapat menambahkan kode alasan retur dan penyesuaian, informasi biaya dan margin, data persediaan, pengujian partisi dan clustering, serta validasi hasil pada data periode dan wilayah lain.

## Refleksi Etika

Project menggunakan dataset transaksi historis untuk kepentingan akademik. Identitas pelanggan tidak ditampilkan pada dashboard dan temuan disajikan dalam bentuk agregat. Atribusi sumber data dicantumkan pada laporan. Akses project cloud perlu dibatasi sesuai kebutuhan, sedangkan repository tidak boleh memuat kredensial, token, atau informasi pribadi. Hasil analisis tidak digunakan untuk mengambil keputusan otomatis terhadap individu dan interpretasi dibatasi pada pola transaksi yang tercatat dalam dataset.
