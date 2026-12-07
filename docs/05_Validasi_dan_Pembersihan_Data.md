# BAB 5: VALIDASI DAN PEMBERSIHAN DATA

## Profiling Data

Dataset Raw terdiri atas 1.067.371 baris dan 8 kolom. Dari keseluruhan 8.538.968 sel, ditemukan 247.389 sel kosong atau sekitar 2,90%. Nilai kosong berasal dari atribut Customer ID sebanyak 243.007 dan Description sebanyak 4.382. Selain itu ditemukan 34.335 baris duplikat identik berlebih, 22.950 baris dengan Quantity negatif, serta 6.207 baris dengan Price nol atau negatif.

*Tabel 11. Hasil profiling awal dataset Raw*

| **Indikator Profiling**    | **Hasil Raw**   | **Keterangan**                                   |
|----------------------------|-----------------|--------------------------------------------------|
| Jumlah baris               | 1.067.371       | Seluruh baris pada berkas sumber.                |
| Jumlah kolom               | 8               | Delapan atribut transaksi.                       |
| Total elemen               | 8.538.968       | Jumlah baris dikalikan jumlah kolom.             |
| Customer ID kosong         | 243.007         | Identitas pelanggan tidak tersedia.              |
| Description kosong         | 4.382           | Deskripsi produk tidak tersedia.                 |
| Total sel kosong           | 247.389 (2,90%) | Berasal dari Customer ID dan Description.        |
| Duplikasi identik berlebih | 34.335          | Baris identik yang dihapus pada proses cleaning. |
| Quantity negatif           | 22.950          | Dipertahankan untuk analisis transaksi khusus.   |
| Price nol atau negatif     | 6.207           | Dipertahankan untuk pemeriksaan kualitas.        |
| Memori DataFrame Raw       | 345,120 MiB     | Diukur menggunakan memory_usage(deep=True).      |

![Gambar](images/oretail_image9.png)

*Gambar 8. Pemeriksaan struktur dataset Raw pada Google Colab*

Hasil pembacaan menunjukkan bahwa dataset berhasil dimuat ke dalam DataFrame. Pemeriksaan lanjutan dilakukan terhadap tipe data masing-masing atribut agar pengolahan tanggal, harga, kuantitas, dan identitas pelanggan dapat dilakukan secara konsisten.

![Gambar](images/oretail_image10.png)

*Gambar 9. Pemeriksaan tipe data delapan atribut dataset Raw*

Atribut Invoice, StockCode, Description, InvoiceDate, dan Country terbaca sebagai objek/string; Quantity terbaca sebagai bilangan bulat; Price sebagai bilangan desimal; sedangkan Customer ID terbaca sebagai float karena terdapat nilai kosong. Pada tahap cleaning, InvoiceDate dikonversi ke tipe datetime dan Customer ID diseragamkan menjadi CustomerID bertipe integer nullable.

![Gambar](images/oretail_image11.png)

*Gambar 10. Hasil pemeriksaan missing value, duplikasi, dan jumlah nilai unik*

## Aturan Validasi dan Penanganan

Aturan pembersihan disusun dengan mempertimbangkan tujuan project. Data transaksi anonim dan baris dengan karakteristik khusus tidak langsung dihapus, karena masih relevan untuk analisis penjualan dan pemeriksaan retur/pembatalan. Penghapusan hanya dilakukan terhadap baris duplikat identik berlebih, sedangkan nilai kosong CustomerID dan Description tetap dipertahankan.

*Tabel 12. Aturan validasi dan penanganan kualitas data*

| **No.** | **Aturan Validasi**    | **Temuan Raw**                     | **Penanganan dan Alasan**                                     |
|---------|------------------------|------------------------------------|---------------------------------------------------------------|
| 1       | Duplikasi baris        | 34.335 baris identik berlebih.     | Menghapus duplikasi identik menggunakan drop_duplicates().    |
| 2       | Customer ID kosong     | 243.007 nilai kosong.              | Dipertahankan sebagai transaksi anonim; tidak diimputasi.     |
| 3       | Description kosong     | 4.382 nilai kosong.                | Dipertahankan; atribut deskripsi tidak direkayasa.            |
| 4       | Quantity negatif       | 22.950 baris.                      | Dipertahankan untuk analisis pembatalan/penyesuaian.          |
| 5       | Price nol atau negatif | 6.207 baris.                       | Dipertahankan agar transaksi khusus dapat diperiksa.          |
| 6       | Tipe InvoiceDate       | Terbaca sebagai object/string.     | Dikonversi menjadi datetime untuk pengolahan waktu.           |
| 7       | Tipe Customer ID       | Terbaca float akibat nilai kosong. | Dikonversi menjadi Int64 nullable tanpa mengisi nilai kosong. |

## Metrik Kualitas Data

Setelah proses penghapusan duplikasi identik, jumlah baris berkurang menjadi 1.033.036. Jumlah baris duplikat menjadi nol. Nilai kosong CustomerID dan Description serta jumlah transaksi khusus ikut berkurang karena beberapa baris yang mengandung nilai tersebut juga merupakan duplikasi identik yang terhapus, bukan karena dilakukan imputasi atau penghapusan khusus terhadap atribut tersebut.

*Tabel 13. Perbandingan metrik kualitas data sebelum dan sesudah pembersihan*

| **Indikator**                   | **Sebelum Cleaning** | **Sesudah Cleaning** |
|---------------------------------|----------------------|----------------------|
| Jumlah baris                    | 1.067.371            | 1.033.036            |
| Jumlah kolom                    | 8                    | 8                    |
| Baris duplikat identik berlebih | 34.335               | 0                    |
| CustomerID kosong               | 243.007              | 235.151              |
| Description kosong              | 4.382                | 4.275                |
| Quantity negatif                | 22.950               | 22.496               |
| Price nol atau negatif          | 6.207                | 6.019                |
| Memori DataFrame                | 345,120 MiB          | 283,760 MiB          |

![Gambar](images/oretail_image12.png)

*Gambar 11. Perbandingan metrik dataset Raw dan Clean*

![Gambar](images/oretail_image13.png)

*Gambar 12. Ringkasan pemeriksaan kualitas dataset setelah cleaning*

Hasil cleaning menunjukkan bahwa semua duplikasi identik berlebih telah dihapus dan jumlah baris tetap konsisten pada proses penyimpanan. Nilai Quantity negatif, Price nol atau negatif, serta nilai kosong tetap ada sesuai kebijakan penanganan; hal ini memungkinkan analisis transaksi khusus dilakukan pada tahap berikutnya.

## Kode Pembersihan

Pembersihan dilakukan dengan membuat salinan DataFrame, menghapus baris duplikat identik, menyeragamkan tipe data CustomerID, serta mengonversi InvoiceDate menjadi datetime. Potongan kode utama ditampilkan berikut untuk menjelaskan operasi yang diterapkan pada notebook Google Colab.

```sql
# Membuat salinan data untuk proses cleaning
df_clean = df.copy()
# Menghapus baris duplikat identik
df_clean = df_clean.drop_duplicates().copy()
# Menyeragamkan Customer ID menjadi integer nullable
df_clean["CustomerID"] = pd.to_numeric(
df_clean["Customer ID"], errors="coerce"
).astype("Int64")
# Menghapus nama kolom lama setelah konversi
df_clean = df_clean.drop(columns=["Customer ID"])
# Mengubah InvoiceDate menjadi datetime
df_clean["InvoiceDate"] = pd.to_datetime(
df_clean["InvoiceDate"], errors="coerce"
)
```

*Gambar 13. Kode utama proses cleaning dataset menggunakan Pandas*

Dataset hasil pembersihan disimpan sebagai online_retail_clean.csv pada folder data/clean. Ringkasan perubahan dicatat pada cleaning log. Proses tidak melakukan imputasi nilai kosong serta tidak menghapus seluruh baris dengan Quantity negatif atau Price nol, karena kondisi tersebut dipakai sebagai bahan pemeriksaan pada tahap analisis.

## Skalabilitas Proses Cleaning

*Tabel 14. Ringkasan performa proses cleaning pada Pandas dan BigQuery*

| **Aspek**                 | **Hasil Pengukuran** | **Keterangan**                                               |
|---------------------------|----------------------|--------------------------------------------------------------|
| Waktu cleaning Pandas     | 1,238 detik          | Waktu proses cleaning pada sesi Google Colab yang digunakan. |
| Memori DataFrame Raw      | 345,120 MiB          | Penggunaan memori sebelum cleaning.                          |
| Memori DataFrame Clean    | 283,760 MiB          | Turun sekitar 17,78%.                                        |
| Ukuran CSV Raw            | 90,460 MiB           | Ukuran berkas sumber.                                        |
| Ukuran CSV Clean          | 86,010 MiB           | Turun sekitar 4,92%.                                         |
| Durasi job Clean BigQuery | 2,709 detik          | Waktu pembuatan tabel online_retail_clean.                   |
| Bytes processed / billed  | 90,88 MB / 91 MB     | Informasi pemrosesan pada BigQuery.                          |
| Slot milliseconds         | 9.784 ms             | Akumulasi waktu komputasi slot.                              |

![Gambar](images/oretail_image14.png)

*Gambar 14. Pengukuran waktu cleaning dan penggunaan memori DataFrame pada Google Colab*

![Gambar](images/oretail_image15.png)

*Gambar 15. Job Details pembuatan tabel online_retail_clean pada BigQuery*

Nilai bytes billed adalah volume data yang dihitung oleh mekanisme pemrosesan BigQuery dan bukan nominal biaya yang dibayarkan. Pengujian ini menggambarkan performa pada sesi dan ukuran dataset yang digunakan, sehingga tidak dapat digeneralisasi sebagai waktu proses pada perangkat atau dataset lain.
