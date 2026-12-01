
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

- Python 3.15.2
- Library pandas
- Library matplotlib
- Library scikit-learn
- Library openpyxl

## Cara Menjalankan Proyek

Pastikan terminal berada di folder utama proyek.

### 1. Instalasi library

```bash
python -m pip install -r requirements.txt
```

### 2. Membersihkan data

```bash
python src/clean_data.py
```

### 3. Feature engineering

```bash
python src/feature_engineering.py
```

### 4. Menjalankan model

```bash
python src/model.py
```

### 5. Evaluasi model

```bash
python src/evaluation.py
```

### 6. Pengujian kestabilan model

```bash
python src/stability.py
```

### 7. Membuat visualisasi feature importance

```bash
python src/visualisasi_importance.py
```

Catatan: Jalankan setiap tahap secara berurutan agar file hasil dari tahap sebelumnya tersedia.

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
