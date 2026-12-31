# Klasifikasi Emosi pada Ilustrasi Digital 2D Berbasis Fitur HSV dan KNN

Repositori kode program dan hasil eksperimen untuk skripsi Program Studi Teknik Informatika, Universitas Muhammadiyah Kalimantan Timur (UMKT).

- **Penulis:** Katlya Aranda Kusnadi (2311102441225)
- **Versi Rilis:** `v1.0`

## Struktur Folder

- `notebooks/` — Notebook Google Colab utama (`29_12_2026_KNN.ipynb`).
- `results/` — Luaran tabel CSV dan visualisasi PNG (300 dpi) dari ekstraksi fitur, evaluasi KNN, uji statistik, audit *tie-break*, dan ablasi diagnostik.
- `src/` — Keterangan struktur kode sumber terintegrasi.

## Ringkasan Metodologi

- **Dataset:** 120 ilustrasi digital 2D primer (30 citra per kelas: `senang`, `marah`, `sedih`, `netral`) dari 160 kandidat awal yang dilabeli 3 anotator independen (*Fleiss' Kappa* = `0,6240`). Citra mentah tidak dipublikasikan demi hak cipta portofolio.
- **Pra-pemrosesan:** Pengubahan ukuran ke `1080 × 1080` piksel dengan *premultiplied alpha* (`INTER_AREA` / `INTER_LINEAR`).
- **Fitur:** 6 statistik dasar HSV (`circ_mean_h`, `circ_std_h`, `mean_s`, `std_s`, `mean_v`, `std_v`) untuk analisis deskriptif dan 7 fitur masukan KNN (`mean_cos_h`, `mean_sin_h`, `circ_std_h`, `mean_s`, `std_s`, `mean_v`, `std_v`).
- **Pemodelan:** `StandardScaler` di dalam `Pipeline` + `KNeighborsClassifier` (jarak *Euclidean*, `weights='uniform'`), kandidat ganjil `k = 1–15`, *Stratified 5-Fold Cross-Validation* (`random_state=42`).

## Hasil Utama (`k = 13`)

- **Akurasi *out-of-fold*:** `43,33%` (52/120), *p* < 0,001 dibanding tebakan acak 25% (CI 95%: `34,32%–52,69%`).
- ***Macro F1-score*:** `0,4194` (rerata *fold*) / `0,4260` (*out-of-fold*).
- **Uji *Kruskal-Wallis*:** 4 fitur signifikan (`mean_v`, `std_s`, `mean_cos_h`, `mean_sin_h`).
- **Audit *tie-break*:** 16/120 citra mengalami suara seri alfabetis.

## Cara Menjalankan

1. Unggah dataset berstruktur 4 folder kelas (`senang/`, `marah/`, `sedih/`, `netral/`) ke Google Drive pada path `/content/drive/MyDrive/dataset`.
2. Buka `notebooks/29_12_2026_KNN.ipynb` di **Google Colab**.
3. Jika ingin menghitung ulang *Fleiss' Kappa* dan *Cohen's Kappa*, sesuaikan variabel `RESPONSES_PATH` di sel terakhir ke lokasi berkas Excel respons Google Form.
4. Klik **Runtime → Restart session and run all**.
5. Seluruh berkas CSV dan grafik 300 dpi akan tersimpan ke `/content/drive/MyDrive/hasil_skripsi_hsv_knn`.
