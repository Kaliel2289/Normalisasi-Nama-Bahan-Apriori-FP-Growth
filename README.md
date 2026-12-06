# Pengaruh Normalisasi Nama Bahan terhadap Kinerja Apriori dan FP-Growth dalam Menemukan Pola Kombinasi Bahan Resep

Repositori kode untuk Tugas Besar Data Mining (Teknik Komputer, Universitas Negeri Makassar).

- **Kelompok 02/ Kelas:SC-C 24**
- **Penulis:** Irgadiel Pabisa, Muhammad Ali Asfar, Nur Amalia
- **Pembimbing:** Dewi Fatmarani Surianto, Muhammad Fadhlullah Khalilullah Taqwal Qulub
- **Tugas:** Association Rule Mining (Apriori dan FP-Growth)

## 1. Deskripsi

Nama bahan pada data resep ditulis dengan beragam bentuk (misalnya _eggs_ dan _egg_), sehingga bahan yang sama dapat dihitung sebagai item terpisah. Penelitian ini mengukur pengaruh normalisasi nama bahan terhadap hasil penambangan aturan asosiasi pada 231.637 resep.

**Desain eksperimen** (satu faktor: kondisi data):

| Unsur               | Isi                                                                                 |
| ------------------- | ----------------------------------------------------------------------------------- |
| Data A (_baseline_) | Tanpa normalisasi: hanya huruf kecil dan perapian spasi                             |
| Data B (usulan)     | Normalisasi 5 tahap berbasis aturan (_regular expression_) dan _lemmatization_ NLTK |
| Algoritma           | Apriori dan FP-Growth (`mlxtend`)                                                   |
| _Minimum support_   | 0,1%; 0,5%; 1%; 5%                                                                  |
| Parameter tetap     | _minimum confidence_ 60%, _lift_ ≥ 1,2, `max_len` = 3, 5 pengulangan                |
| Skenario            | S01–S08 (_baseline_), S09–S16 (usulan) = 16 skenario                                |

Setiap pasangan _baseline_–usulan memakai algoritma dan _minimum support_ yang sama, sehingga selisih hasil dikaitkan dengan normalisasi. Yang diukur: jumlah item unik, _frequent itemset_, aturan asosiasi, kualitas aturan (_support_, _confidence_, _lift_), kesamaan aturan (indeks Jaccard), waktu eksekusi, dan memori puncak.

## 2. Sumber Dataset

- **Dataset:** Food.com Recipes and User Interactions (Kaggle)
- **Tautan:** https://www.kaggle.com/datasets/shuyangli94/food-com-recipes-and-user-interactions
- **Sumber asli:** B. P. Majumder, S. Li, J. Ni, dan J. McAuley, "Generating Personalized Recipes from Historical User Preferences," EMNLP-IJCNLP 2019. Data dikumpulkan dari Food.com.
- **Berkas yang dipakai:** `RAW_recipes.csv` (231.637 baris × 12 kolom, ±294 MB). Berkas lain di dataset tidak dipakai karena tidak berisi komposisi bahan.
- **Atribut yang dipakai:** `id` dan `ingredients` (utama), `name` dan `n_ingredients` (pendukung).

**Kamus data (`RAW_recipes.csv`):**

| Kolom            | Tipe           | Deskripsi                                 | Dipakai |
| ---------------- | -------------- | ----------------------------------------- | ------- |
| `name`           | teks           | Judul resep                               | Ya      |
| `id`             | integer        | Pengenal unik resep (identitas transaksi) | Ya      |
| `minutes`        | integer        | Durasi memasak                            | Tidak   |
| `contributor_id` | integer        | Pengenal penyumbang resep                 | Tidak   |
| `submitted`      | teks (tanggal) | Tanggal unggah                            | Tidak   |
| `tags`           | teks (list)    | Label kategori resep                      | Tidak   |
| `nutrition`      | teks (list)    | Kandungan gizi                            | Tidak   |
| `n_steps`        | integer        | Jumlah langkah                            | Tidak   |
| `steps`          | teks (list)    | Uraian langkah                            | Tidak   |
| `description`    | teks           | Deskripsi resep                           | Tidak   |
| `ingredients`    | teks (list)    | Daftar bahan; sumber _item_               | Ya      |
| `n_ingredients`  | integer        | Jumlah bahan (validasi hasil _parsing_)   | Ya      |

> Dataset tidak disertakan di repositori karena ukurannya melebihi batas GitHub. Unduh dari tautan di atas.

## 3. Struktur Repositori

```
.
├── README.md
├── requirements.txt
├── notebook/
│   └── Baseline_Eksperimen.ipynb      # kode lengkap: data -> evaluasi
├── dataset/                           # letakkan RAW_recipes.csv di sini (tidak di-commit)
└── notebook/output_revisi/            # dibuat otomatis saat notebook dijalankan
    ├── figures/                       # gambar (PNG, 300 DPI)
    ├── tables/                        # tabel hasil (CSV)
    └── ringkasan_hasil_untuk_artikel.txt
```

## 4. Dependensi

- Python 3.12.10
- Pustaka (versi yang digunakan penulis):

| Pustaka            | Versi                           |
| ------------------ | ------------------------------- |
| pandas             | 3.0.5                           |
| numpy              | 2.5.2                           |
| mlxtend            | 0.25.0                          |
| nltk               | 3.10.3                          |
| scikit-learn       | 1.9.0                           |
| matplotlib         | 3.11.1                          |
| jupyter / notebook | (versi terbaru yang kompatibel) |

- Korpus NLTK `wordnet` dan `omw-1.4` diunduh otomatis saat sel pertama dijalankan (perlu koneksi internet pada run pertama).

Isi `requirements.txt`:

```
pandas==3.0.5
numpy==2.5.2
mlxtend==0.25.0
nltk==3.10.3
scikit-learn==1.9.0
matplotlib==3.11.1
notebook
```

**Perangkat penulis:** Windows 11, Intel Core i5-11400H, RAM 16 GB DDR4 3200 MHz. Disarankan RAM minimal 8 GB.

## 5. Cara Menjalankan

1. **Kloning repositori**
   ```bash
   git clone [URL repositori]
   cd [nama repositori]
   ```
2. **Buat lingkungan virtual dan pasang dependensi**
   ```bash
   python -m venv .venv
   # Windows: .venv\Scripts\activate    |   Linux/macOS: source .venv/bin/activate
   pip install -r requirements.txt
   ```
3. **Unduh dataset** dari tautan Kaggle di atas, lalu letakkan `RAW_recipes.csv` di folder `dataset/`.
4. **Atur lokasi dataset.** Buka `notebook/Baseline_Eksperimen.ipynb`, lalu pada sel parameter ubah:
   ```python
   DATASET_CSV = "../dataset/RAW_recipes.csv"
   ```
   (Notebook juga membaca `RAW_recipes.csv` di folder yang sama, `RAW_recipes.zip`, atau jalur Kaggle `/kaggle/input/food-com-recipes-and-user-interactions/`.)
5. **Jalankan notebook**
   ```bash
   cd notebook
   jupyter notebook Baseline_Eksperimen.ipynb
   ```
   Pilih _Run All Cells_. Waktu eksekusi cukup lama karena 16 skenario dijalankan dengan pengulangan pengukuran (5 kali untuk waktu dan 5 run terpisah untuk memori).
6. **Hasil** tersimpan di `notebook/output_revisi/` (gambar, tabel CSV, dan ringkasan teks).

**Parameter** dapat diubah pada sel konfigurasi: `SUPPORTS`, `MIN_CONF`, `MIN_LIFT`, `MAX_LEN`, `REPEATS`, dan `TRIVIAL_TH`.

## 6. Alur Pipeline

1. Akuisisi data, audit (tipe data, nilai kosong, duplikat), dan _parsing_ kolom `ingredients`.
2. Pembentukan transaksi (satu resep = satu transaksi, bahan = _item_).
3. Pembentukan Data A (tanpa normalisasi) dan Data B (normalisasi 5 tahap).
4. Transformasi ke matriks _Boolean sparse_ (_one-hot encoding_).
5. Penambangan _frequent itemset_ dan aturan asosiasi dengan Apriori dan FP-Growth pada empat _minimum support_.
6. Seleksi aturan (trivial dan redundan dibuang) dan uji validitas (hasil kedua algoritma harus identik).
7. Pengukuran waktu eksekusi dan memori puncak.
8. Perbandingan Data B terhadap Data A (Δ%, indeks Jaccard, analisis sensitivitas daftar bahan umum).

## 7. Pemetaan Artikel ke Kode

| Hasil di artikel                         | Bagian notebook     | Berkas keluaran                                                    |
| ---------------------------------------- | ------------------- | ------------------------------------------------------------------ |
| Tabel 2 (sampel data)                    | Bagian 2            | `01b_tabel1_sampel_data.csv`                                       |
| Tabel 3 (contoh normalisasi)             | Bagian 3            | `03b_top20_penggabungan_normalisasi.csv`                           |
| Statistik data (Bagian 3.1 artikel)      | Bagian 2–4          | `02_statistik_n_ingredients.csv`, `06_ringkasan_onehot_A_vs_B.csv` |
| Tabel 5 (hasil _baseline_ S01–S08)       | Bagian 6            | `TABEL4_baseline_dataA_apriori_fpgrowth.csv`                       |
| Tabel 6 (aturan teratas _baseline_)      | Bagian 6            | keluaran sel "Top-10 Aturan Relevan Baseline"                      |
| Tabel 7 (hasil usulan S09–S16)           | Bagian 7            | `TABEL5_eksperimen_dataB_apriori_fpgrowth.csv`                     |
| Tabel 8 (aturan teratas usulan)          | Bagian 7            | keluaran sel "Top-10 Aturan Relevan Eksperimen"                    |
| Tabel 9 (Δ% terhadap _baseline_)         | Bagian perbandingan | `TABEL7_dampak_normalisasi_eksperimen_vs_baseline.csv`             |
| Tabel 10 (_speedup_ dan rasio memori)    | Bagian perbandingan | `TABEL6_perbandingan_efisiensi_apriori_vs_fpgrowth.csv`            |
| Indeks Jaccard                           | Bagian perbandingan | `TABEL7b_jaccard_overlap_aturan.csv`                               |
| Sensitivitas daftar bahan umum           | Bagian 8            | `12_sensitivitas_daftar_trivial.csv`                               |
| Gambar 2 (_frequent itemset_ dan aturan) | Bagian perbandingan | `fig05_dampak_normalisasi_fi_dan_rules.png`                        |
| Grafik waktu dan memori                  | Bagian perbandingan | `fig04_perbandingan_waktu_memori_baseline_vs_eksperimen.png`       |

Penomoran berkas `TABEL4`–`TABEL7` mengikuti versi awal notebook. Pemetaan di atas yang berlaku untuk artikel final.

## 8. Ringkasan Hasil

- Normalisasi menurunkan item unik dari 14.941 menjadi 11.299 (reduksi 24,38%).
- _Frequent itemset_ naik 51,76% sampai 62,13% pada keempat ambang.
- Jumlah aturan asosiasi naik 274,18% sampai 425,00%, tetapi rata-rata _lift_ semua aturan turun 8,88% sampai 26,78%.
- Apriori dan FP-Growth menghasilkan _frequent itemset_, _support_, dan aturan yang identik pada seluruh pasangan skenario.
- FP-Growth lebih cepat hanya pada _minimum support_ 0,1%, sedangkan pada 0,5% ke atas Apriori lebih cepat, baik sebelum maupun sesudah normalisasi.

## 9. Catatan Reproduksibilitas

- Jumlah item, _frequent itemset_, aturan, dan metrik kualitas bersifat deterministik (tidak ada pengacakan).
- Waktu eksekusi dan memori bergantung pada perangkat dan kondisi sistem, sehingga angkanya dapat berbeda dari artikel. Urutan antar-skenario seharusnya serupa.

## 10. Sitasi

Jika memakai kode atau hasil ini, sitir artikel: _Pengaruh Normalisasi Nama Bahan terhadap Kinerja Apriori dan FP-Growth dalam Menemukan Pola Kombinasi Bahan Resep_, Jicom: Journal Information dan Computer.
