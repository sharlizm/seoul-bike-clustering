# Tipe Hari Layanan Sepeda Sewa Seoul: Kapan Ramai dan Seberapa Ramai

Final Project Unsupervised Machine Learning · S1 Sains Data ITS · Gasal 2026/2027

# Kelompok 6
## Tujuan proyek

Proyek ini mengelompokkan hari-hari layanan sepeda sewa Seoul untuk mendukung perencanaan armada. Pertanyaan
analisisnya:

> Bagaimana hari-hari layanan sepeda sewa Seoul dapat dikelompokkan untuk mendukung perencanaan armada, baik dari
> sisi **kapan** permintaan memuncak dalam sehari maupun dari sisi **seberapa besar** permintaan pada kondisi cuaca,
> musim, dan jenis hari tertentu?

- **Unit observasi:** satu hari kalender, 352 hari (1 Des 2017 - 30 Nov 2018) setelah hari layanan tutup dikeluarkan.
- **Lapis A, kapan ramai:** mengelompokkan bentuk kurva permintaan 24 jam (proporsi sewa per jam, jarak Hellinger).
  Metode yang dibandingkan adalah K-means dan Ward.
- **Lapis B, seberapa ramai:** mengelompokkan level permintaan harian bersama cuaca, musim, dan jenis hari
  (7 variabel numerik + 2 kategorik). Metode yang dibandingkan adalah Gower-PAM dan K-prototypes.

## Hasil utama

| Lapis | Solusi terpilih | Kelompok yang ditemukan | Bukti utama |
|---|---|---|---|
| A | K-means, k = 3 | Komuter (216 hari), santai/libur (123), hari hujan (13) | Unggul atas Ward di semua indeks; semua cluster stabil (Jaccard ≥ 0,90) |
| B | K-prototypes, k = 3, γ = 0,5 | Sepi-dingin (121 hari), sedang-hujan (47), ramai hangat-kering (184) | Silhouette Gower 0,324 vs 0,308 (PAM), Jaccard ≥ 0,98; Gower-PAM hanya menyalin musim |

**Rekomendasi:**
- Perawatan besar armada dijadwalkan di Desember-Februari, saat hampir semua hari berlevel sepi.
- Redistribusi sebelum pukul 07.00 dan 16.00 pada hari komuter, dan sebelum pukul 15.00 pada hari santai.

## Sumber dan akses data

- **Dataset:** *Seoul Bike Sharing Demand*, UCI Machine Learning Repository,
  https://archive.ics.uci.edu/dataset/560/seoul+bike+sharing+demand (lisensi CC BY 4.0).
- **Isi:** 8.760 baris data per jam (jumlah sepeda disewa, cuaca, musim, hari libur, status layanan). Data berupa
  agregat seluruh kota dan tidak memuat data pribadi.
- **Cara mengakses** (otomatis di sel 0.3 notebook, dicoba berurutan):
  1. Membaca `SeoulBikeData.csv` jika file sudah ada di folder yang sama dengan notebook.
  2. Jika belum ada, mengunduh otomatis dari UCI.
  3. Jika unduhan gagal dan notebook berjalan di Google Colab, muncul tombol untuk mengunggah file secara manual.

## Tautan notebook

[Notebook Analisis (Google Colab)](https://colab.research.google.com/drive/1Fm9BJGOy_c-jgwGU7TLt3G9hpYQYxt0C)

## Cara menjalankan analisis

1. Buka `Final_Project_USML_Seoul_Bike.ipynb` di Google Colab.
2. (Opsional) Unggah `SeoulBikeData.csv` ke panel *Files* Colab. Jika dilewati, notebook akan mengunduhnya sendiri.
3. Pilih **Runtime → Run all**. Sel pertama memasang pustaka `kmodes` secara otomatis.
4. Seluruh proses selesai sekitar 1-2 menit. Hasilnya:
   - grafik di folder `figures/` (PNG 300 dpi);
   - angka kunci di `outputs/ringkasan_angka.json`;
   - label Lapis A dan Lapis B per hari di `outputs/label_harian.csv`;
   - `requirements.txt` berisi versi pustaka yang dipakai.

Untuk menjalankan di komputer sendiri: Python ≥ 3.10 dengan `numpy`, `pandas`, `scikit-learn`, `scipy`,
`matplotlib`, `seaborn`, dan `kmodes` (`pip install numpy pandas scikit-learn scipy matplotlib seaborn kmodes`),
lalu jalankan notebook dari atas ke bawah.

## Alur notebook

| Bagian | Isi |
|---|---|
| 0 | Instalasi, impor pustaka, akses data |
| 1 | Rumusan masalah |
| 2 | Load dan inspeksi data |
| 3 | Persiapan data: hari tutup, agregasi harian, pemilihan variabel, histogram kemiringan hujan dan salju, representasi Hellinger, data campuran |
| 4 | Lapis A: pemilihan k, stabilitas bootstrap, K-means vs Ward, profil dan jam ramai, scatter PCA |
| 5 | Lapis B: jarak Gower, PAM, pemilihan k dan γ, stabilitas bootstrap k = 2-4, Gower-PAM vs K-prototypes, uji visibilitas, profil level, scatter PCoA |
| 6 | Hubungan kedua lapis |
| 7 | Rekomendasi, satu keterbatasan, satu hal yang perlu diperiksa |
| 8 | Ringkasan angka untuk infografis, deklarasi AI, dependensi, referensi |

## Struktur berkas

```
Final_Project_USML_Seoul_Bike.ipynb   notebook utama, sudah dijalankan
README.md                             dokumen ini
Infografis_*.pdf                      infografis satu halaman
SeoulBikeData.csv                     (opsional) data mentah dari UCI
figures/, outputs/, requirements.txt  dibuat otomatis saat notebook dijalankan
```

## Anggota dan kontribusi

| Nama | NRP | Kontribusi |
|---|---|---|
| Sharliz Mayalpen Zafirah | 5052241003 | Menyusun dan mendalami analisis notebook (persiapan data, implementasi Lapis A dan B, evaluasi, interpretasi, README); Mendesain infografis |
| Nabila Chesaria | 5052241006 | Mendesain infografis (tata letak dan visual), memilih visualisasi hasil yang ditampilkan |
| Amelia Widiastuti | 5052241007 | Menyusun notebook dasar awal yang dikembangkan menjadi notebook akhir; Mendesain infografis |

## Deklarasi penggunaan AI

- **Alat:** Claude (Anthropic).
- **Tujuan penggunaan:** membantu merancang alur analisis, merapikan dan memastikan kode tidak ada kekeliruan yang tidak disengaja,
  serta menjelaskan konsep metode-metode yang belum terlalu dikuasai (jarak Hellinger, Gower, K-prototypes, stabilitas
  bootstrap, PCoA) kepada tim.
- **Cara verifikasi oleh tim:**
  - menjalankan ulang notebook dari awal di Google Colab;
  - menguji keputusan yang dipertanyakan tim, misalnya pengaruh memasukkan atau mengeluarkan radiasi dan
    visibilitas, sebelum dipakai;
  - mengonsultasikan desain analisis pada sesi asistensi.

Tim bertanggung jawab atas seluruh kode, analisis, visualisasi, dan kesimpulan yang dikumpulkan.
