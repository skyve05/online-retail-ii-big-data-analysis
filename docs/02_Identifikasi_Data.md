# BAB 2: IDENTIFIKASI DATA

## Sumber Data

*Tabel 3. Identitas dan karakteristik sumber dataset Online Retail II*

| **Aspek**                 | **Keterangan**                                                                                                                                                                                                                  |
|---------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Nama dataset              | Online Retail II                                                                                                                                                                                                                |
| Penyedia dan tautan       | Salinan CSV yang digunakan: Kaggle, https://www.kaggle.com/datasets/mashlyn/online-retail-ii-uci. Metadata dan rujukan dataset asal: UCI Machine Learning Repository, https://archive.ics.uci.edu/dataset/502/online+retail+ii. |
| Pembuat dataset asal      | Daqing Chen; dataset dipublikasikan pada UCI Machine Learning Repository (Chen, 2012).                                                                                                                                          |
| Lisensi dan ketentuan     | Halaman UCI mencantumkan Creative Commons Attribution 4.0 International (CC BY 4.0). Ketentuan pada halaman salinan Kaggle juga perlu diperiksa sebelum mendistribusikan kembali berkas tersebut.                               |
| Rentang waktu dan cakupan | 1 Desember 2009 sampai 9 Desember 2011; transaksi perusahaan ritel online non-toko yang terdaftar di Inggris. Perusahaan menjual produk hadiah untuk berbagai kesempatan dan sebagian pelanggannya merupakan pedagang grosir.   |
| Format yang digunakan     | CSV, nama berkas online_retail_II.csv. Berkas proyek berukuran 94.850.204 byte (94,85 MB). UCI juga menyediakan workbook sumber .xlsx.                                                                                          |
| Struktur                  | Data terstruktur; satu baris mewakili satu baris produk pada invoice/transaksi, bukan satu pelanggan atau satu invoice agregat.                                                                                                 |

Catatan sumber: halaman Kaggle digunakan sebagai lokasi salinan CSV yang dipilih untuk project ini. Deskripsi, periode, jumlah instances, pencipta, dan lisensi dataset asal dirujuk pada halaman resmi UCI. UCI menyebut dataset mempunyai 1.067.371 instances dan mencakup transaksi dari 1 Desember 2009 sampai 9 Desember 2011 (Chen, 2012).

## Bukti Karakteristik 5V

*Tabel 4. Bukti karakteristik Big Data berdasarkan dimensi 5V*

| **Dimensi** | **Bukti pada Dataset**                                                                                                                                                                                                               | **Penilaian**                |
|-------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------|
| Volume      | 1.067.371 baris dan 8 kolom. Ukuran CSV lokal 94.850.204 byte (94,85 MB). Memenuhi kriteria project melalui ambang minimal 500.000 baris; ukuran belum mencapai alternatif 500 MB.                                                   | Ya, berdasarkan jumlah baris |
| Velocity    | Data historis statis yang diperoleh sebagai satu berkas dan dimuat secara batch. Tidak tersedia aliran transaksi streaming atau frekuensi pembaruan real-time.                                                                       | Batch / terbatas             |
| Variety     | Satu berkas CSV terstruktur dengan 8 atribut: pengenal invoice/produk, teks deskripsi, kuantitas integer, timestamp, harga numerik, ID pelanggan, dan negara. Ragam tipe data tersedia, tetapi format dan sumber data masih tunggal. | Ada variasi tipe data        |
| Veracity    | Pemeriksaan awal file menemukan 4.382 Description kosong (0,41%); 243.007 Customer ID kosong (22,77%); 34.335 baris duplikat identik berlebih (3,22%); 22.950 Quantity negatif (2,15%); serta 6.207 Price \<= 0 (0,58%).             | Perlu validasi dan cleaning  |
| Value       | Data dapat mendukung segmentasi pelanggan RFM, pemantauan pembatalan/retur, evaluasi performa produk dan negara, analisis tren bulanan/tahunan, serta perencanaan retensi dan pengelolaan produk.                                    | Ada potensi nilai analitik   |

Angka Veracity merupakan hasil pemeriksaan awal terhadap file CSV yang digunakan. Sebagian metrik telah direproduksi melalui query profiling di BigQuery. Velocity dinilai terbatas karena sumber yang tersedia berupa snapshot historis batch, bukan aliran data transaksi yang terus diperbarui.

## Data Dictionary Awal

*Tabel 5. Data dictionary awal dataset Online Retail II*

| **Nama Kolom** | **Tipe Data Raw BigQuery** | **Deskripsi**                                                                                                                      | **Contoh Nilai**                    |
|----------------|----------------------------|------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------|
| Invoice        | STRING                     | Nomor invoice transaksi. Nilai berawalan C digunakan sebagai penanda pembatalan menurut dokumentasi UCI.                           | 489434                              |
| StockCode      | STRING                     | Kode identifikasi produk/item. Disimpan sebagai teks agar kode yang memiliki huruf atau format khusus tidak berubah menjadi angka. | 85048                               |
| Description    | STRING                     | Nama atau deskripsi produk; pada file terdapat nilai kosong.                                                                       | 15CM CHRISTMAS GLASS BALL 20 LIGHTS |
| Quantity       | INTEGER                    | Jumlah unit produk pada baris invoice. Nilai negatif perlu diperiksa sebagai retur atau penyesuaian transaksi.                     | 12                                  |
| InvoiceDate    | TIMESTAMP                  | Tanggal dan waktu transaksi. Diimpor BigQuery sebagai TIMESTAMP.                                                                   | 2009-12-01 07:45:00                 |
| Price          | FLOAT                      | Harga satuan produk dalam Pound Sterling (£), mengikuti deskripsi dataset UCI.                                                     | 6.95                                |
| Customer ID    | FLOAT                      | ID pelanggan. Pada skema Raw BigQuery terdeteksi FLOAT karena adanya nilai kosong; di tabel Clean dikonversi ke INTEGER nullable.  | 13085.0                             |
| Country        | STRING                     | Nama negara pelanggan.                                                                                                             | United Kingdom                      |

Nama kolom pada file CSV yang digunakan sedikit berbeda dari label variabel dalam metadata UCI. Secara semantik, Invoice berpadanan dengan InvoiceNo, Price dengan UnitPrice, dan Customer ID dengan CustomerID. Data dictionary menggunakan nama kolom aktual pada CSV/BigQuery agar konsisten dengan query yang dijalankan.

## Aspek Legal dan Etika

Halaman resmi UCI mencantumkan lisensi Creative Commons Attribution 4.0 International (CC BY 4.0), yang memperbolehkan penggunaan, pembagian, dan adaptasi dengan pemberian atribusi yang sesuai (Chen, 2012). Oleh karena itu, laporan mencantumkan nama dataset, pencipta Daqing Chen, UCI Machine Learning Repository, DOI, dan tautan sumber. Karena file project diperoleh melalui salinan Kaggle, ketentuan lisensi dan atribusi pada halaman Kaggle juga perlu diperiksa sebelum berkas tersebut didistribusikan kembali.

Kolom Customer ID merupakan pengenal pelanggan berbentuk angka, bukan nama atau alamat langsung. Walaupun demikian, pengenal tersebut dapat menghubungkan beberapa transaksi milik pelanggan yang sama sehingga diperlakukan sebagai data pseudonim. Project tidak melakukan identifikasi ulang pelanggan dan tidak menampilkan Customer ID individual pada dashboard publik. Hasil disajikan dalam bentuk agregat, seperti jumlah pelanggan per segmen, nilai penjualan per negara, atau frekuensi retur per produk.

Data digunakan untuk kepentingan akademik. Akses ke project cloud dibatasi pada akun yang digunakan untuk pengerjaan. Kredensial, token, atau informasi autentikasi tidak dimasukkan ke repository GitHub. Dataset tidak digunakan untuk membuat keputusan mengenai individu tertentu; interpretasi dibatasi pada pola transaksi historis dan memiliki keterbatasan terkait data kosong, bias waktu, serta tidak tersedianya konteks operasional perusahaan.
