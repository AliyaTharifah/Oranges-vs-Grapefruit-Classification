# Oranges vs Grapefruit Classification

Dataset diambil melalui URL https://www.kaggle.com/datasets/joshmcadams/oranges-vs-grapefruit
- Fitur: diameter, weight, red (R), green (G), blue (B).
- Target: name (Orange atau Grapefruit).

## Decision Tree
### data prepocessing 
- Loading Data: Mengakses dataset menggunakan pandas.
- Label Encoding: Mengonversi label kategorikal (orange & grapefruit) menjadi nilai numerik agar dapat diproses oleh model.
- Exploratory Data Analysis (EDA): Membuat heatmap korelasi untuk melihat hubungan antar fitur fisik dan warna terhadap jenis buah.

### modeling
- Splitting: Membagi data menjadi 80% Training dan 20% Testing.
- Algoritma: Menggunakan DecisionTreeClassifier dengan kriteria Entropy.
- Pruning: Mengatur max_depth=3 untuk mencegah overfitting dan agar pohon keputusan lebih mudah diinterpretasikan.

### evaluasi model
- Accuracy Score: Mengukur persentase prediksi yang benar.
- Confusion Matrix: Visualisasi untuk melihat detail kesalahan prediksi

### hasil analisis 
Akurasi: Model mencapai akurasi yang sangat tinggi (umumnya >90%) karena perbedaan fisik yang kontras antara kedua buah.

## Naive Bayes
### data preparation 
- Data Loading: Mengimpor dataset citrus.csv.
- Label Encoding: Mengubah label target (teks) menjadi nilai biner (0 untuk Orange, 1 untuk Grapefruit).
- Feature Scaling: Melakukan standardisasi fitur menggunakan StandardScaler agar distribusi data memiliki mean 0 dan standar deviasi 1, yang membantu performa model Naive Bayes.

### modeling
- Data Splitting: Membagi dataset dengan rasio 80% Training dan 20% Testing.
- Algorithm: Menggunakan Gaussian Naive Bayes, yang mengasumsikan bahwa fitur-fitur numerik mengikuti distribusi normal (Gaussian).

### evaluation
- Classification Report: Menghitung Precision, Recall, dan F1-Score.
- Confusion Matrix: Menganalisis jumlah prediksi benar vs salah untuk tiap kategori buah.
- ROC Curve: Mengukur kemampuan model dalam membedakan kedua kelas melalui nilai Area Under Curve (AUC).

### hasil analisis
- Akurasi: Model memberikan hasil akurasi yang sangat tinggi (di atas 90%), menunjukkan bahwa perbedaan diameter dan berat antara jeruk dan jeruk bali sangat signifikan.

## Support Vector Machine
### data preparation
- Feature Scaling: Melakukan standardisasi menggunakan StandardScaler. Tahap ini sangat krusial untuk SVM agar fitur dengan angka besar (seperti berat) tidak mendominasi fitur kecil (seperti diameter) saat menghitung margin.

### modeling
- Splitting: Membagi data menjadi 80% pelatihan dan 20% pengujian.
- Algorithm: Menggunakan SVC (Support Vector Classification) dengan kernel linear. SVM bekerja dengan mencari hyperplane yang memberikan jarak (margin) paling lebar antar kelas.

### evaluasi
- Metrics: Mengukur performa dengan Akurasi, Precision, Recall, dan F1-Score.
- Confusion Matrix: Digunakan untuk melihat sebaran kesalahan prediksi model.

### hasil analisis
SVM efektif dalam memetakan batas keputusan antara jeruk dan jeruk bali, terutama setelah dilakukan feature scaling

## Kesimpulan
Ketiga model ini sama-sama bagus buat membedakan, tapi SVM cenderung lebih teliti dalam melihat batas perbedaan ukuran, sementara Decision Tree lebih enak buat dilihat alur logikanya, dan Naive Bayes itu yang paling efisien diantara yang lainya.