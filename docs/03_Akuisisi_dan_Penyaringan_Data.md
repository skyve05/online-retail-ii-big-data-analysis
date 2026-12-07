# BAB 3: AKUISISI DAN PENYARINGAN DATA

## Cara Akuisisi

*Tabel 6. Informasi proses akuisisi dataset*

| **Aspek**                                      | **Keterangan**                                                                                                                                 |
|------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------|
| Metode                                         | Unduh manual berkas CSV dari halaman Kaggle yang dipilih, kemudian unggah dari komputer lokal melalui BigQuery Console: Create Table → Upload. |
| Tanggal akuisisi dari Kaggle                   | \[Lengkapi berdasarkan tanggal unduh aktual pada riwayat browser/Downloads\].                                        |
| Tanggal upload/pembuatan tabel Raw di BigQuery | 6 Desember 2026, berdasarkan aktivitas dan metadata proyek BigQuery.                                                                           |
| Jumlah dan ukuran berkas                       | 1 berkas: online_retail_II.csv; 94.850.204 byte (94,85 MB).                                                                                    |
| Lokasi data mentah lokal                       | Folder Data pada direktori proyek. Lengkapi path file lokal yang sebenarnya sebelum laporan final.                                             |
| Lokasi data mentah cloud                       | Project: big-data-online-retail-ii; Dataset: online_retail_ii; Table: online_retail_raw; Region: EU.                                           |

## Log Akuisisi

*Tabel 7. Log tahapan akuisisi dan pemeriksaan data*

| **No.** | **Langkah**                             | **Perintah atau Skrip**                                                                           | **Hasil**                                                                                           |
|---------|-----------------------------------------|---------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------|
| 1       | Mengakses halaman dataset Kaggle        | Browser; https://www.kaggle.com/datasets/mashlyn/online-retail-ii-uci                             | Halaman dataset dipilih sebagai sumber salinan CSV. Tanggal unduh mengikuti riwayat unduhan aktual. |
| 2       | Mengunduh dan menyimpan berkas CSV      | Unduh manual; nama berkas online_retail_II.csv                                                    | Berkas CSV tersedia; ukuran terukur 94.850.204 byte.                                                |
| 3       | Menyiapkan project dan dataset BigQuery | Google Cloud Console; project big-data-online-retail-ii; dataset online_retail_ii                 | Dataset BigQuery dibuat pada region EU.                                                             |
| 4       | Mengunggah data mentah ke BigQuery      | BigQuery → Create Table → Upload; format CSV; Auto detect; delimiter comma; quote double quote    | Tabel Native online_retail_raw berhasil dibuat; skema memuat 8 kolom.                               |
| 5       | Memverifikasi jumlah record             | GoogleSQL: SELECT COUNT(\*) FROM \`big-data-online-retail-ii.online_retail_ii.online_retail_raw\` | Hasil query: 1.067.371 baris; sesuai jumlah instances UCI.                                          |

Konfigurasi impor yang terlihat pada proses pembuatan tabel menggunakan Source = Upload, File format = CSV, Destination dataset = online_retail_ii, Table = online_retail_raw, Table type = Native table, Auto detect, delimiter Comma, dan quote character Double quote. Data berhasil dimuat dan diperiksa melalui query COUNT(\*).

## Penyaringan Awal

Penyaringan awal pada tahap akuisisi tidak melakukan pembersihan isi data. Seluruh baris dan delapan kolom dipertahankan agar tabel Raw merepresentasikan salinan sumber secara utuh. Deduplikasi, konversi tipe data Customer ID, dan penandaan transaksi baru dilakukan pada Tahap 5 (Validasi dan Pembersihan Data), bukan pada Tahap 3.

*Tabel 8. Hasil penyaringan awal dataset*

| **Filter**                                | **Alasan**                                                                            | **Baris / Ukuran Sebelum**                                         | **Baris / Ukuran Sesudah**                           |
|-------------------------------------------|---------------------------------------------------------------------------------------|--------------------------------------------------------------------|------------------------------------------------------|
| Tidak ada filter baris pada saat akuisisi | Mempertahankan cakupan periode dan seluruh transaksi sumber.                          | 1.067.371 baris                                                    | 1.067.371 baris                                      |
| Tidak ada penghapusan kolom               | Seluruh 8 atribut dipakai untuk analisis pelanggan, produk, waktu, harga, dan negara. | 8 kolom                                                            | 8 kolom                                              |
| Tidak ada deduplikasi pada Tahap 3        | Duplikasi ditangani pada Tahap 5 di tabel Clean; tabel Raw tetap tidak diubah.        | 34.335 baris duplikat berlebih teridentifikasi pada profiling awal | Tetap tersimpan pada Raw; tidak dihapus pada Tahap 3 |
