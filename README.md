# Customer Segmentation untuk Personalisasi Pemasaran Ritel

Segmentasi pelanggan toko ritel online dengan **RFM (Recency, Frequency, Monetary)** dan **K-Means Clustering**, lengkap dengan rekomendasi strategi pemasaran per segmen. Hasilnya dipresentasikan lewat dashboard Looker Studio.

> Proyek capstone tim **A25-CS312**, program Asah 2025 led by Dicoding in association with Accenture. Proyek ini terpilih sebagai **Best Capstone Project** (14 Januari 2026).

## Masalah

Kampanye promosi massal yang sama untuk semua pelanggan boros biaya dan membuat engagement rendah. Proyek ini mengelompokkan pelanggan berdasarkan perilaku belanja agar promosi bisa dibuat lebih tertarget.

## Hasil

Dari 5.852 pelanggan unik (total pendapatan sekitar £17,07 juta), model membentuk 4 segmen:

| Segmen | Pelanggan | % Pelanggan | % Pendapatan | Recency (hari) | Frequency | Monetary (rata-rata) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| VIP | 340 | 5,8% | 30,4% | 2 | 24 | £15.237 |
| Loyalist | 1.195 | 20,4% | 50,0% | 67 | 14 | £7.146 |
| At Risk | 2.225 | 38,0% | 16,2% | 179 | 4 | £1.244 |
| Lost | 2.092 | 35,7% | 3,4% | 331 | 1 | £278 |

Temuan utama: segmen At Risk dan Lost mencakup sekitar 74% pelanggan tetapi hanya menyumbang sekitar 20% pendapatan, sedangkan VIP dan Loyalist menghasilkan sekitar 80% pendapatan. Prioritas anggaran: selamatkan At Risk sebelum menjadi Lost, perlakukan VIP sebagai aset eksklusif, dan lakukan win-back yang selektif untuk Lost.

## Metode

1. **Pembersihan data**: hapus duplikat, transaksi tanpa Customer ID, transaksi batal (invoice berawalan "C"), kuantitas dan harga tidak valid, serta kode non-produk (misalnya POST, ADJUST).
2. **Feature engineering**: hitung Recency, Frequency, dan Monetary per pelanggan.
3. **Transformasi**: log transform pada Frequency dan Monetary (distribusi miring), inverse pada Recency, lalu StandardScaler.
4. **Pemodelan**: K-Means dengan jumlah klaster dipilih lewat elbow method (k = 4).
5. **Evaluasi**:
   - Silhouette 0,400
   - Davies-Bouldin 0,828
   - Calinski-Harabasz 5.573
   - Stabilitas klaster antar-run (ARI) rata-rata 0,921
6. **Rekomendasi**: aturan segmen (makro) dan skor RFM 1 sampai 5 (mikro) menghasilkan saran diskon, kanal komunikasi, template pesan, tingkat urgensi, estimasi ROI, dan health score per pelanggan.

## Struktur

```text
.
├── customer_segmentation_rfm_kmeans.ipynb   # Seluruh alur: cleaning sampai rekomendasi
├── requirements.txt
└── README.md
```

## Cara menjalankan

1. Unduh dataset **Online Retail II** dari [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/502/online+retail+ii) (file CSV gabungan kedua tahun transaksi). Dataset tidak disertakan di repo ini.
2. Pasang dependensi:

   ```bash
   pip install -r requirements.txt
   ```

3. Buka notebook, lalu ubah sel **DATA COLLECTION** agar membaca file CSV lokal, misalnya `pd.read_csv("online_retail_II.csv")`. Versi asli membaca dataset dari tautan Google Drive.
4. Jalankan seluruh sel secara berurutan.

## Keterbatasan

- **Batas antarsegmen tidak sepenuhnya tegas.** Silhouette 0,400 menunjukkan sebagian pelanggan berada di perbatasan dua segmen.
- **Data lama dari satu toko.** Transaksinya berasal dari satu peritel online di Inggris, Desember 2009 sampai Desember 2011, dan banyak pelanggannya pedagang grosir. Hasilnya tidak bisa langsung dipakai untuk toko lain.
- **Hanya memakai tiga variabel.** Segmentasi memakai RFM saja, tanpa jenis produk, demografi, atau respons terhadap promosi.
- **Rekomendasi belum diuji.** Estimasi ROI, nilai pelanggan, saran diskon, dan anggaran berasal dari aturan yang kami tetapkan, bukan hasil kampanye nyata.
- **Simbol mata uang di dashboard keliru.** Dashboard menampilkan €, sedangkan harga di dataset asli tercatat dalam pound sterling (£). Angkanya tidak dikonversi.

## Dashboard

[Lihat dashboard Looker Studio](https://datastudio.google.com/u/0/reporting/bad38d6f-c491-48a9-9db6-89003f766fea/page/p_l0esxw4uyd)

Berisi ringkasan eksekutif (KPI, distribusi segmen, pendapatan per segmen, tren kuartal, peta pelanggan, alokasi anggaran) dan ringkasan per segmen dengan rekomendasi tindakan.

## Tim A25-CS312

Muhammad Ridho Pratama, Lucky Fauzy, Matt Zhang, dan Nadhyla Rachellya.

## Lisensi

MIT. Lihat berkas [LICENSE](LICENSE).
