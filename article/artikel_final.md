# ANALISIS PREDIKSI JUMLAH PESERTA DIDIK MENGGUNAKAN RANDOM FOREST PADA DATA PENDIDIKAN DKI JAKARTA TAHUN 2022

*PREDICTION ANALYSIS OF STUDENT ENROLLMENT USING RANDOM FOREST ON DKI JAKARTA EDUCATION DATA IN 2022*

**Dini Nitakaini¹, Dwi Endah Saumi²**

¹² Program Studi Sistem Informasi, Fakultas Ilmu Komputer, Universitas Singaperbangsa Karawang

Email:
Dini Nitakaini: 2410631250009@student.unsika.ac.id
Dwi Endah Saumi: 2410631250010@student.unsika.ac.id

## ABSTRACT

Education data can provide an overview of school conditions, including the number of schools, teachers, and students. This study aims to analyze education data in DKI Jakarta in 2022 and predict the number of students using the Random Forest Regression method. The dataset consists of 77 records covering six administrative regions. The features used include the number of schools, number of teachers, education level, and school status, while the target variable is the number of students. A Dummy Regressor with a mean strategy was used as a baseline comparison. Data splitting was performed based on administrative regions, and model evaluation used Mean Absolute Error (MAE), Root Mean Squared Error (RMSE), and R-squared (R²). The Random Forest model obtained an MAE of 542.11, RMSE of 621.29, and R² of 0.289 on the test data. The results indicate that the model can learn patterns from the available data, but its performance on the test region remains limited. Therefore, further testing using more diverse data is needed before the model can be applied more broadly.

**Keywords:** Education Data, Prediction, Random Forest, Regression, Student Enrollment

## ABSTRAK

Data pendidikan dapat memberikan gambaran mengenai kondisi sekolah, termasuk jumlah sekolah, guru, dan peserta didik. Penelitian ini bertujuan untuk menganalisis data pendidikan DKI Jakarta tahun 2022 serta memprediksi jumlah peserta didik menggunakan metode Random Forest Regression. Dataset yang digunakan terdiri dari 77 baris data yang mencakup enam wilayah administratif. Fitur yang digunakan meliputi jumlah sekolah, jumlah guru, jenjang pendidikan, dan status sekolah, sedangkan target prediksinya adalah jumlah peserta didik. Sebagai pembanding, penelitian ini menggunakan Dummy Regressor dengan strategi mean. Pembagian data dilakukan berdasarkan kelompok wilayah, sedangkan evaluasi model menggunakan Mean Absolute Error (MAE), Root Mean Squared Error (RMSE), dan R-squared (R²). Hasil pengujian menunjukkan bahwa Random Forest memperoleh MAE sebesar 542,11, RMSE sebesar 621,29, dan R² sebesar 0,289 pada data testing. Hasil tersebut menunjukkan bahwa model dapat mempelajari pola dari data yang digunakan, tetapi kemampuannya pada wilayah pengujian masih terbatas. Oleh karena itu, diperlukan pengujian menggunakan data yang lebih beragam agar model dapat dikembangkan lebih lanjut.

**Kata Kunci:** Data Pendidikan, Jumlah Peserta Didik, Prediksi, Random Forest, Regresi

## 1. PENDAHULUAN

Pendidikan merupakan salah satu bidang yang membutuhkan pengelolaan data untuk mengetahui kondisi dan perkembangan layanan pendidikan. Data mengenai jumlah sekolah, guru, dan peserta didik dapat digunakan untuk melihat gambaran penyelenggaraan pendidikan di suatu wilayah. Pengolahan data tersebut juga dapat membantu memberikan informasi mengenai perbandingan jumlah peserta didik dengan tenaga pengajar maupun jumlah sekolah.

DKI Jakarta memiliki beberapa wilayah administratif dengan kondisi pendidikan yang berbeda-beda. Perbedaan jumlah sekolah, guru, dan peserta didik dapat menjadi bahan analisis untuk memahami persebaran pendidikan di setiap wilayah. Oleh karena itu, data pendidikan tidak hanya dapat digunakan untuk melihat jumlah secara keseluruhan, tetapi juga dapat diolah lebih lanjut menggunakan metode analisis data.

Salah satu metode yang dapat digunakan untuk melakukan prediksi adalah Random Forest Regression. Metode ini bekerja dengan menggabungkan sejumlah pohon keputusan untuk menghasilkan prediksi. Random Forest dapat digunakan untuk mempelajari hubungan antara beberapa variabel sehingga sesuai untuk dicoba pada data pendidikan yang memiliki fitur numerik dan kategorikal.

Penelitian ini menggunakan data jumlah sekolah, guru, dan murid menurut jenis sekolah di Provinsi DKI Jakarta tahun 2022. Analisis dilakukan untuk melihat gambaran data pendidikan sekaligus menguji kemampuan Random Forest dalam memprediksi jumlah peserta didik berdasarkan jumlah sekolah, jumlah guru, jenjang pendidikan, dan status sekolah.

Penelitian ini dibatasi pada 77 baris data tahun 2022 yang mencakup enam wilayah administratif. Penelitian tidak membahas faktor sosial ekonomi atau faktor lain di luar variabel yang tersedia pada dataset. Rumusan masalah dalam penelitian ini meliputi analisis data pendidikan DKI Jakarta tahun 2022, penerapan Random Forest untuk memprediksi jumlah peserta didik, serta evaluasi performa dan kestabilan model berdasarkan pembagian wilayah.

## 2. TINJAUAN TEORITIS

### 2.1 Big Data dan Analisis Data Pendidikan

Big Data berkaitan dengan pengolahan data dalam jumlah dan bentuk yang beragam untuk memperoleh informasi yang dapat digunakan dalam proses analisis. Dalam bidang pendidikan, data dapat berupa jumlah sekolah, tenaga pengajar, peserta didik, dan informasi lainnya. Pengolahan data pendidikan dapat membantu memberikan gambaran mengenai kondisi pendidikan berdasarkan wilayah maupun jenjang.

Pada penelitian ini, data pendidikan diolah melalui beberapa tahap, mulai dari pemeriksaan data, pembersihan, analisis deskriptif, perhitungan rasio, hingga penerapan metode machine learning.

### 2.2 Random Forest Regression

Random Forest merupakan metode machine learning yang menggunakan kumpulan pohon keputusan untuk menghasilkan prediksi. Setiap pohon membentuk hasil prediksi, kemudian hasil tersebut digabungkan untuk memperoleh prediksi akhir. Menurut Breiman (2001), Random Forest merupakan metode ensemble yang menggabungkan banyak pohon keputusan dan dapat digunakan untuk klasifikasi maupun regresi.

Dalam penelitian ini, Random Forest Regression digunakan untuk memprediksi jumlah peserta didik berdasarkan jumlah sekolah, jumlah guru, jenjang pendidikan, dan status sekolah. Parameter yang digunakan adalah 100 pohon keputusan, kedalaman maksimum 5, dan random state 42.

### 2.3 Evaluasi Model

Evaluasi model dilakukan untuk mengetahui seberapa dekat hasil prediksi dengan nilai aktual. Penelitian ini menggunakan tiga metrik, yaitu:

- **Mean Absolute Error (MAE)** digunakan untuk menghitung rata-rata selisih absolut antara nilai aktual dan prediksi. Semakin kecil nilainya, semakin dekat hasil prediksi dengan nilai aktual.
- **Root Mean Squared Error (RMSE)** digunakan untuk mengukur besarnya kesalahan prediksi dengan memberikan penalti lebih besar pada kesalahan yang tinggi.
- **R-squared (R²)** digunakan untuk melihat kemampuan model dalam menjelaskan variasi pada target. Nilai yang semakin mendekati 1 menunjukkan kemampuan penjelasan model yang lebih baik.

Selain itu, digunakan Dummy Regressor dengan strategi mean sebagai baseline untuk membandingkan hasil Random Forest dengan model sederhana.

### 2.4 Pengujian Kestabilan Model

Pengujian kestabilan dilakukan menggunakan Leave-One-Group-Out. Metode ini membagi data berdasarkan kelompok, kemudian secara bergantian menggunakan satu kelompok sebagai data pengujian dan kelompok lainnya sebagai data pelatihan. Dalam penelitian ini, kelompok yang digunakan adalah wilayah administratif di DKI Jakarta. Metode Leave-One-Group-Out ini mengacu pada dokumentasi Scikit-learn (Scikit-learn Developers, n.d.).

Pengujian tersebut bertujuan untuk melihat apakah performa model tetap baik ketika diuji pada wilayah yang berbeda.

## 3. METODE PENELITIAN

### 3.1 Data Penelitian

Penelitian ini menggunakan data sekunder berjudul *Data Jumlah Sekolah, Guru, dan Murid Menurut Jenis Sekolah di Provinsi DKI Jakarta Tahun 2022*. Sumber data berasal dari Data.go.id dan Satu Data Jakarta (Provinsi DKI Jakarta, 2025; Provinsi DKI Jakarta, n.d.). Data yang digunakan merupakan hasil pengolahan dari tahapan tugas sebelumnya.

Dataset yang digunakan terdiri dari 77 baris dan 8 kolom, dengan cakupan enam wilayah administratif di DKI Jakarta. Variabel di dalamnya mencakup wilayah, jenjang sekolah, status sekolah, jumlah sekolah, jumlah guru, dan jumlah peserta didik.

### 3.2 Tahapan Pengolahan Data

Pengolahan data dilakukan melalui beberapa tahap. Pertama, dilakukan pemeriksaan data untuk melihat jumlah baris, kolom, nilai kosong, dan data duplikat. Selanjutnya, dilakukan pembersihan data dengan merapikan penulisan beberapa kolom kategorikal.

Setelah proses pembersihan, dilakukan analisis deskriptif untuk melihat gambaran jumlah sekolah, guru, dan peserta didik. Analisis juga mencakup perhitungan rasio murid terhadap guru dan rasio murid terhadap sekolah.

Tahap berikutnya adalah feature engineering. Variabel jenjang pendidikan dan status sekolah yang berbentuk kategorikal diubah menggunakan teknik one-hot encoding agar dapat digunakan oleh model machine learning.

### 3.3 Penerapan Model

Metode utama yang digunakan adalah Random Forest Regressor dengan target berupa jumlah peserta didik. Implementasi model dilakukan menggunakan library Scikit-learn yang menyediakan berbagai algoritma machine learning untuk keperluan analisis data (Pedregosa et al., 2011). Fitur yang digunakan meliputi jumlah sekolah, jumlah guru, jenjang sekolah, dan status sekolah.

Pembagian data dilakukan berdasarkan kelompok wilayah menggunakan GroupShuffleSplit. Empat wilayah digunakan sebagai data training, yaitu Kota Jakarta Barat, Kota Jakarta Selatan, Kota Jakarta Timur, dan Kota Jakarta Utara. Kota Jakarta Pusat digunakan sebagai validation, sedangkan Kabupaten Kepulauan Seribu digunakan sebagai testing.

Parameter Random Forest yang digunakan adalah:

- `n_estimators = 100`
- `max_depth = 5`
- `random_state = 42`

Sebagai pembanding, digunakan Dummy Regressor dengan strategi mean. Pengujian ini dilakukan untuk mengetahui apakah Random Forest memberikan hasil yang lebih baik dibandingkan baseline sederhana.

### 3.4 Evaluasi dan Analisis

Evaluasi model dilakukan menggunakan MAE, RMSE, dan R² pada data validation dan testing. Selain itu, dilakukan analisis residual untuk melihat arah kesalahan prediksi dan percentage error untuk mengetahui persentase kesalahan terhadap nilai aktual.

Feature importance digunakan untuk melihat fitur yang paling banyak berkontribusi dalam proses prediksi model. Selanjutnya, pengujian Leave-One-Group-Out dilakukan untuk mengetahui perubahan performa model pada setiap wilayah.

## 4. HASIL DAN PEMBAHASAN

### 4.1 Hasil Pengolahan Data

Hasil pemeriksaan menunjukkan bahwa dataset yang digunakan terdiri dari 77 baris dan 8 kolom. Setelah proses pembersihan, data tidak memiliki nilai kosong maupun data duplikat. Proses feature engineering menghasilkan 77 baris dan 13 kolom yang terdiri dari variabel wilayah, jumlah sekolah, jumlah guru, hasil encoding jenjang dan status sekolah, serta target jumlah peserta didik.

Hasil pengolahan tersebut kemudian digunakan sebagai masukan untuk proses pemodelan Random Forest Regression.

### 4.2 Hasil Evaluasi Model

Hasil evaluasi Random Forest dan Dummy Regressor ditampilkan pada Tabel 1.

**Tabel 1. Hasil Evaluasi Model**

| Tahap | Model | MAE | RMSE | R² |
|---|---|---:|---:|---:|
| Validation | Dummy Regressor | 18.576,21 | 20.118,00 | -1,039 |
| Validation | Random Forest | 2.953,38 | 4.248,36 | 0,909 |
| Testing | Dummy Regressor | 23.151,31 | 23.163,03 | -987,739 |
| Testing | Random Forest | 542,11 | 621,29 | 0,289 |

Berdasarkan Tabel 1, Random Forest menghasilkan nilai evaluasi yang lebih baik dibandingkan Dummy Regressor pada validation maupun testing. Pada validation, model memperoleh MAE sebesar 2.953,38, RMSE sebesar 4.248,36, dan R² sebesar 0,909.

Sementara itu, pada testing, Random Forest memperoleh MAE sebesar 542,11, RMSE sebesar 621,29, dan R² sebesar 0,289. Hasil ini menunjukkan bahwa kemampuan model dalam menjelaskan variasi jumlah peserta didik pada wilayah testing masih terbatas. Perbedaan nilai R² antara validation dan testing juga menunjukkan bahwa performa model belum konsisten pada wilayah yang berbeda.

Data testing hanya terdiri dari tujuh baris yang berasal dari Kabupaten Kepulauan Seribu. Oleh karena itu, hasil pengujian ini belum dapat digunakan untuk menggambarkan performa model pada seluruh wilayah DKI Jakarta.

![Gambar 1. Perbandingan nilai aktual dan hasil prediksi Random Forest](../figures/actual_vs_predicted.png)

*Gambar 1. Perbandingan nilai aktual dan hasil prediksi Random Forest.*

### 4.3 Analisis Kesalahan Prediksi

Analisis kesalahan dilakukan dengan menghitung residual, absolute error, dan percentage error. Hasil pengujian menunjukkan rata-rata absolute error sebesar 542,11 dan rata-rata percentage error sebesar 153,25%.

Seluruh residual pada data testing bernilai negatif. Hal tersebut menunjukkan bahwa nilai prediksi Random Forest lebih tinggi dibandingkan nilai aktual pada ketujuh data pengujian. Dengan demikian, model cenderung melakukan prediksi berlebih pada kelompok data testing yang digunakan.

Nilai percentage error yang cukup tinggi juga menunjukkan bahwa kesalahan prediksi masih perlu diperhatikan. Hal ini menjadi salah satu alasan mengapa model belum dapat dianggap memiliki kemampuan prediksi yang baik untuk semua kondisi wilayah.

![Gambar 2. Residual Plot model Random Forest](../figures/residual_plot.png)

*Gambar 2. Residual Plot model Random Forest.*

### 4.4 Pengujian Kestabilan Model

Pengujian kestabilan dilakukan menggunakan Leave-One-Group-Out pada enam wilayah administratif. Hasilnya ditampilkan pada Tabel 2.

**Tabel 2. Hasil Pengujian Kestabilan Model**

| Wilayah Pengujian | Jumlah Data | MAE | RMSE | R² |
|---|---:|---:|---:|---:|
| Kab. Kepulauan Seribu | 7 | 555,59 | 626,09 | 0,278 |
| Kota Jakarta Barat | 14 | 4.712,81 | 7.433,64 | 0,941 |
| Kota Jakarta Pusat | 14 | 3.118,40 | 4.839,90 | 0,882 |
| Kota Jakarta Selatan | 14 | 5.341,52 | 8.043,27 | 0,922 |
| Kota Jakarta Timur | 14 | 8.670,46 | 20.989,62 | 0,791 |
| Kota Jakarta Utara | 14 | 3.922,15 | 6.260,72 | 0,904 |
| **Rata-rata** | **77** | **4.386,82** | **8.032,21** | **0,786** |

Hasil pengujian menunjukkan adanya perbedaan performa pada setiap wilayah. Nilai MAE dan RMSE paling tinggi ditemukan pada pengujian Kota Jakarta Timur. Sementara itu, nilai R² terendah ditemukan pada Kabupaten Kepulauan Seribu.

Rata-rata R² sebesar 0,786 menunjukkan bahwa model memiliki kemampuan yang cukup baik pada hasil pengujian kelompok secara keseluruhan. Namun, standar deviasi R² sebesar 0,255 menunjukkan adanya variasi performa antarwilayah. Dengan demikian, hasil ini belum cukup untuk menyatakan bahwa model stabil pada semua wilayah.

### 4.5 Analisis Feature Importance

Hasil feature importance menunjukkan bahwa jumlah guru memiliki nilai paling tinggi, yaitu sebesar 0,933274 atau sekitar 93,33%. Jumlah sekolah memiliki nilai sebesar 0,027311 atau sekitar 2,73%. Fitur lainnya memiliki nilai kontribusi yang lebih kecil.

Hasil tersebut menunjukkan bahwa jumlah guru merupakan fitur yang paling banyak digunakan oleh model dalam menghasilkan prediksi. Namun, feature importance hanya menunjukkan tingkat kepentingan fitur dalam model dan tidak dapat diartikan sebagai hubungan sebab-akibat antara jumlah guru dan jumlah peserta didik.

![Gambar 3. Feature Importance Random Forest](../figures/feature_importance.png)

*Gambar 3. Tingkat kepentingan fitur pada model Random Forest.*

### 4.6 Pembahasan

Berdasarkan keseluruhan hasil, Random Forest mampu memberikan hasil yang lebih baik dibandingkan baseline Dummy Regressor pada pembagian data yang digunakan. Akan tetapi, perbedaan performa antara validation dan testing menunjukkan bahwa hasil model masih dipengaruhi oleh karakteristik wilayah pengujian.

Salah satu hal yang perlu diperhatikan adalah jumlah data testing yang hanya terdiri dari tujuh baris dari Kabupaten Kepulauan Seribu. Karakteristik data pada wilayah tersebut berbeda dengan wilayah yang digunakan untuk training. Hal ini dapat menjadi salah satu faktor yang berkaitan dengan perbedaan hasil prediksi.

Pengujian Leave-One-Group-Out juga memperlihatkan bahwa performa model tidak sama pada setiap wilayah. Oleh karena itu, hasil prediksi Random Forest dalam penelitian ini lebih tepat digunakan sebagai analisis awal, bukan sebagai dasar tunggal untuk pengambilan keputusan pendidikan.

Penelitian ini masih memiliki keterbatasan karena hanya menggunakan data satu tahun dengan jumlah 77 baris. Model juga belum mempertimbangkan variabel lain seperti kondisi sosial ekonomi, fasilitas pendidikan, dan akses terhadap sekolah. Penelitian selanjutnya dapat menggunakan data dari beberapa tahun dan menambahkan variabel yang lebih beragam agar hasil analisis menjadi lebih menyeluruh.

## 5. KESIMPULAN

Berdasarkan penelitian yang telah dilakukan, data pendidikan DKI Jakarta tahun 2022 dapat diolah untuk melihat gambaran jumlah sekolah, guru, dan peserta didik serta digunakan sebagai dasar penerapan model prediksi. Random Forest Regression menghasilkan performa yang lebih baik dibandingkan Dummy Regressor pada pengujian yang dilakukan. Pada data testing, model memperoleh MAE sebesar 542,11, RMSE sebesar 621,29, dan R² sebesar 0,289. Jumlah guru juga menjadi fitur dengan tingkat kepentingan tertinggi, yaitu sekitar 93,33%.

Meskipun demikian, hasil pengujian menunjukkan bahwa performa model masih berbeda antarwilayah dan memiliki kesalahan prediksi yang perlu diperhatikan. Keterbatasan jumlah data serta data testing yang hanya berasal dari Kabupaten Kepulauan Seribu membuat hasil penelitian belum dapat mewakili seluruh kondisi pendidikan di DKI Jakarta. Oleh karena itu, penelitian selanjutnya disarankan menggunakan data dari beberapa tahun, menambah jumlah data dan variabel, serta melakukan pengujian pada wilayah yang lebih beragam agar kemampuan model dapat dievaluasi dengan lebih baik.

## PERNYATAAN KETERSEDIAAN DATA DAN KODE

Data dan kode program yang digunakan dalam penelitian ini tersedia pada repository GitHub berikut:

https://github.com/dinitakaini/bigdata-dki-education-2022

## PERNYATAAN KONTRIBUSI PENULIS

Dini Nitakaini berkontribusi dalam pengolahan data, analisis, pemrograman, dan pengujian model. Dwi Endah Saumi berkontribusi dalam penyusunan laporan, dokumentasi, dan penyajian hasil penelitian. Kedua penulis bekerja sama dalam pembahasan hasil dan penyelesaian artikel.

## PERNYATAAN KONFLIK KEPENTINGAN

Penulis menyatakan bahwa tidak terdapat konflik kepentingan dalam pelaksanaan dan penyusunan penelitian ini.

## DAFTAR PUSTAKA

Breiman, L. (2001). Random forests. *Machine Learning, 45*, 5–32. https://doi.org/10.1023/A:1010933404324

Pedregosa, F., Varoquaux, G., Gramfort, A., Michel, V., Thirion, B., Grisel, O., Blondel, M., Prettenhofer, P., Weiss, R., Dubourg, V., Vanderplas, J., Passos, A., Cournapeau, D., Brucher, M., Perrot, M., & Duchesnay, É. (2011). Scikit-learn: Machine learning in Python. *Journal of Machine Learning Research, 12*, 2825–2830.

Provinsi DKI Jakarta. (n.d.). *Jumlah sekolah, guru, dan murid menurut jenis sekolah*. Satu Data Jakarta. https://satudata.jakarta.go.id/open-data/detail?kategori=dataset&page_url=jumlah-sekolah-guru-dan-murid-menurut-jenis-sekolah&data_no=1

Provinsi DKI Jakarta. (2025, 5 Desember). *Jumlah sekolah, guru, dan murid menurut jenis sekolah tahun 2022*. Data.go.id. https://data.go.id/dataset/dataset/jumlah-sekolah-guru-dan-murid-menurut-jenis-sekolah-tahun-2022

Scikit-learn Developers. (n.d.). *LeaveOneGroupOut*. Scikit-learn documentation. https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.LeaveOneGroupOut.html