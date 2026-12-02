# LAPORAN UJI REPRODUKSIBILITAS PROYEK

## 1. Tujuan Pengujian

Uji reproduksibilitas dilakukan untuk memastikan bahwa proyek analisis data pendidikan DKI Jakarta tahun 2022 dapat dijalankan kembali menggunakan lingkungan Python yang baru. Pengujian ini bertujuan untuk mengetahui apakah seluruh tahapan analisis dapat berjalan dengan baik dan menghasilkan nilai yang konsisten dengan pengerjaan sebelumnya.

## 2. Lingkungan Pengujian

Pengujian dilakukan menggunakan perangkat dan lingkungan berikut:

- Sistem operasi: Windows
- Python: 3.15.2
- Virtual environment: `.venv-repro`
- Dependensi: `requirements.txt`
- Repository: https://github.com/dinitakaini/bigdata-dki-education-2022

## 3. Tahapan Pengujian

Pengujian dimulai dengan membuat virtual environment baru menggunakan perintah `python -m venv .venv-repro`, kemudian mengaktifkannya. Setelah itu, seluruh library dipasang menggunakan perintah:

`python -m pip install -r requirements.txt`

Pemeriksaan dependensi dilakukan menggunakan `python -m pip check`. Hasilnya menunjukkan bahwa tidak ditemukan konflik dependensi (`No broken requirements found`).

Selanjutnya, dilakukan pengujian terhadap seluruh script yang terdapat pada folder `src`, yaitu:

1. `cek_data.py`
2. `clean_data.py`
3. `eda.py`
4. `feature_engineering.py`
5. `model.py`
6. `evaluation.py`
7. `stability.py`
8. `analisis_rasio.py`
9. `visualisasi.py`
10. `visualisasi_importance.py`
11. `export_tables.py`
12. `profile_data.py`
13. `cek_outlier.py`
14. `cek_konsistensi.py`

Seluruh script dijalankan menggunakan virtual environment baru dan berhasil diselesaikan tanpa error.

## 4. Hasil Pengujian

Berdasarkan pengujian yang dilakukan, diperoleh hasil sebagai berikut:

- Pemeriksaan data menunjukkan terdapat 77 baris dan 8 kolom, tanpa data kosong maupun duplikat.
- Proses cleaning berhasil menghasilkan data bersih dengan 77 baris dan 8 kolom.
- Feature engineering menghasilkan 77 baris dan 13 kolom.
- Model Random Forest menghasilkan MAE sebesar 542,11, RMSE sebesar 621,29, dan R² sebesar 0,289 pada data testing.
- Nilai MAPE pada pengujian sebesar 153,25%.
- Pengujian kestabilan model menghasilkan rata-rata R² sebesar 0,786.
- Analisis rasio, pemeriksaan outlier, dan konsistensi kategori berhasil dijalankan.
- Seluruh visualisasi dan tabel hasil analisis berhasil dibuat atau diperbarui.

Hasil pengujian model menunjukkan nilai yang konsisten dengan hasil pengerjaan sebelumnya. Dengan demikian, seluruh script proyek dapat dijalankan kembali pada lingkungan virtual yang terpisah.

## 5. Kesimpulan

Berdasarkan pengujian, proyek analisis data pendidikan DKI Jakarta tahun 2022 berhasil dijalankan kembali menggunakan virtual environment baru. Seluruh library berhasil dipasang tanpa konflik dan 14 script pada folder `src` dapat dijalankan tanpa error.

Meskipun demikian, model masih memiliki keterbatasan, terutama pada hasil prediksi data testing dan perbedaan performa antarwilayah. Pengujian ini juga masih dilakukan pada perangkat pengembang, sehingga pengujian oleh anggota kelompok lain pada perangkat berbeda masih diperlukan untuk memastikan proyek dapat dijalankan di lingkungan lain.