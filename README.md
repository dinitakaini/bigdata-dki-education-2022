# Analisis Data Pendidikan DKI Jakarta Tahun 2022

## Deskripsi Proyek

Proyek ini membahas analisis data pendidikan di Provinsi DKI Jakarta tahun 2022. Analisis dilakukan untuk mengetahui gambaran jumlah sekolah, guru, dan peserta didik berdasarkan jenjang dan status sekolah.

Selain analisis deskriptif, proyek ini juga menghitung rasio murid terhadap guru dan sekolah serta menerapkan metode Random Forest Regression untuk memprediksi jumlah peserta didik berdasarkan beberapa variabel pendidikan.

## Dataset

Dataset yang digunakan:

**Data Jumlah Sekolah, Guru, dan Murid Menurut Jenis Sekolah di Provinsi DKI Jakarta Tahun 2022.**

Sumber data:
- Data.go.id
- Satu Data Jakarta

File data mentah tersedia di folder `data/raw`, sedangkan data yang sudah dibersihkan tersedia di folder `data/processed`.

## Tujuan Analisis

1. Mengetahui gambaran jumlah sekolah, guru, dan peserta didik.
2. Menganalisis rasio murid terhadap guru (Student-Teacher Ratio).
3. Menganalisis rasio murid terhadap sekolah (Student-School Ratio).
4. Menerapkan Random Forest Regression untuk memprediksi jumlah peserta didik.
5. Mengevaluasi hasil prediksi menggunakan MAE, RMSE, dan R².
6. Menguji kestabilan model berdasarkan pembagian wilayah.

## Metode Analisis

Metode yang digunakan meliputi:
- Data cleaning untuk membersihkan data.
- Exploratory Data Analysis (EDA) untuk melihat karakteristik data.
- Analisis rasio murid terhadap guru dan sekolah.
- Feature engineering untuk menyiapkan variabel model.
- Random Forest Regression untuk pemodelan prediksi.
- Dummy Regressor sebagai model pembanding.
- Evaluasi menggunakan MAE, RMSE, dan R².
- Leave-One-Group-Out untuk pengujian kestabilan model.

## Struktur Folder

- `data/raw/` : dataset mentah.
- `data/processed/` : dataset hasil pengolahan.
- `src/` : kumpulan script Python.
- `tables/` : hasil analisis dalam format CSV.
- `figures/` : hasil visualisasi.
- `docs/` : dokumentasi dan laporan setiap tugas.
- `article/` : artikel ilmiah final.

## Persyaratan

Proyek ini menggunakan:
- Python 3.15.2
- pandas
- matplotlib
- scikit-learn
- openpyxl

### Cara Menjalankan Proyek

Pastikan Python sudah terpasang dan terminal berada di folder utama proyek.

### 1. Membuat virtual environment

```bash
python -m venv .venv
```

### 2. Mengaktifkan virtual environment

Untuk Windows CMD:

```bash
.venv\Scripts\activate
```

### 3. Menginstal library

```bash
python -m pip install -r requirements.txt
```

### 4. Menjalankan script analisis

Jalankan script berikut secara berurutan:

```bash
python src/cek_data.py
python src/clean_data.py
python src/eda.py
python src/feature_engineering.py
python src/model.py
python src/evaluation.py
python src/stability.py
python src/analisis_rasio.py
python src/visualisasi.py
python src/visualisasi_importance.py
python src/export_tables.py
python src/profile_data.py
python src/cek_outlier.py
python src/cek_konsistensi.py
```

Catatan: Jalankan setiap script secara berurutan agar file hasil dari tahap sebelumnya tersedia. Beberapa script juga menghasilkan tabel dan visualisasi untuk mendukung analisis.

### Pengujian Reproduksibilitas

Proyek telah diuji menggunakan virtual environment baru dengan menginstal library dari `requirements.txt`. Seluruh 14 script berhasil dijalankan tanpa error dan `pip check` menunjukkan tidak ada masalah dependensi.

## Hasil Analisis

Hasil pengujian Random Forest pada data testing:

- MAE: 542,11
- RMSE: 621,29
- R²: 0,289

Hasil tersebut menunjukkan bahwa model masih memiliki keterbatasan dalam memprediksi data pada wilayah pengujian.

Variabel jumlah guru memiliki tingkat kepentingan fitur paling tinggi, yaitu sekitar 93,33%. Nilai ini menunjukkan kontribusi relatif fitur dalam model, bukan hubungan sebab-akibat.

## Keterbatasan

1. Dataset hanya menggunakan data pendidikan tahun 2022.
2. Jumlah data yang digunakan sebanyak 77 baris.
3. Data testing hanya berasal dari Kabupaten Kepulauan Seribu.
4. Hasil pengujian menunjukkan performa model berbeda antarwilayah.
5. Model masih bersifat eksploratif dan belum ditujukan untuk penggunaan operasional.

## Anggota Kelompok

1. Dini Nitakaini — 2410631250009
2. Dwi Endah Saumi — 2410631250010

## Mata Kuliah

Pengantar Big Data  
Program Studi Sistem Informasi

## Data dan Code Availability

Dataset, script analisis, tabel hasil, dan dokumentasi proyek dapat diakses melalui GitHub:

https://github.com/dinitakaini/bigdata-dki-education-2022

## Lisensi

Proyek ini menggunakan lisensi MIT. Informasi lebih lanjut dapat dilihat pada file `LICENSE`.
