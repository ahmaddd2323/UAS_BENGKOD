# UAS Bengkel Koding Data Science: Prediksi Keinginan Pindah Kerja

**Nama:** Ahmad Fikri Prawiro Buwono
**NIM:** A11.2023.15365
**Kelas/Kelompok:** DS-01

## Deskripsi Proyek
Proyek ini membangun model klasifikasi untuk memprediksi apakah seorang peserta
**ingin pindah kerja** (`ingin_pindah_kerja` = 1) atau **tidak** (= 0) berdasarkan
data profil, pelatihan, dan pekerjaan peserta.

## Dataset
- File: `UAS_DS_BENGKOD.csv`
- Target: `ingin_pindah_kerja` (0 = tidak ingin pindah, 1 = ingin pindah)
- Distribusi target tidak seimbang (sekitar 75% : 25%)
- Sumber dataset: (isi sumber / link jika ada)

## Alur Pengerjaan
1. **EDA**: ukuran data, missing value, kualitas data, distribusi target, korelasi.
2. **Direct Modeling**: model dilatih dengan konversi minimal (imputasi + ordinal encoding), tanpa pembersihan.
3. **Modeling dengan Preprocessing**: pembersihan data, imputasi, IQR capping, scaling, one-hot encoding, `class_weight="balanced"`.
4. **Evaluasi**: accuracy, precision, recall, F1-score, confusion matrix, perbandingan Direct vs Preprocessing.

### Temuan utama EDA
- Missing value tinggi pada `ukuran_perusahaan`, `tipe_perusahaan`, `jenis_kelamin`, `jurusan`.
- Penulisan kategori tidak konsisten, ada placeholder (`?`, `-`, `tidak diisi`).
- Nilai tidak wajar: `indeks_pembangunan_kota` > 1, `jam_pelatihan` negatif/ekstrem, `skor_tes_awal` = 999.
- Format salah: `ukuran_perusahaan` berisi `Oct-49` (seharusnya `10-49`), kolom pengalaman bertipe teks.
- Fitur dibuang: `id_peserta`, `kode_departemen_asal`, `tanggal_daftar`, `kode_kota`, serta
  `sudah_ajukan_resign` dan `akses_lamaran_linkedin` (indikasi *data leakage*).

## Model
| Kategori | Model |
|---|---|
| Konvensional | Decision Tree |
| Ensemble bagging | Random Forest |
| Ensemble voting | Voting (Logistic Regression + KNN + Decision Tree, soft voting) |

Pengaturan sama di kedua skenario: `test_size=0.2`, `random_state=42`, stratified split.

## Hasil
> Isi dengan tabel dari notebook (`hasil_direct.csv` dan `hasil_preprocessing.csv`).

| Model | Skenario | Accuracy | Precision | Recall | F1-Score |
|---|---|---|---|---|---|
| Decision Tree | Direct | | | | |
| Random Forest | Direct | | | | |
| Voting | Direct | | | | |
| Decision Tree | Preprocessing | | | | |
| Random Forest | Preprocessing | | | | |
| Voting | Preprocessing | | | | |

## Struktur Repository
```
.
├── README.md
├── requirements.txt
├── UAS_BENGKOD.ipynb
├── utils_preprocessing.py
├── UAS_DS_BENGKOD.csv
├── hasil_direct.csv
└── hasil_preprocessing.csv
```

## Cara Menjalankan
```bash
pip install -r requirements.txt
jupyter notebook UAS_BENGKOD.ipynb
```
Jalankan sel secara berurutan. `utils_preprocessing.py` dan `UAS_DS_BENGKOD.csv`
harus berada di folder yang sama dengan notebook.

## Status Progres
- [x] EDA
- [x] Direct Modeling
- [x] Modeling dengan Preprocessing
- [ ] Hyperparameter tuning
- [ ] Deployment (Streamlit)
- [ ] Laporan akhir
