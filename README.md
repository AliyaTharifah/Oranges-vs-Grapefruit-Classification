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

<img width="252" height="143" alt="{A4B94294-CAC7-4E4A-8FC0-496B2B9570F6}" src="https://github.com/user-attachments/assets/8690e5a5-e9bb-4933-8494-b4add1646c6f" />
<img width="353" height="153" alt="{E126C803-316F-4F3F-8CCD-B805ADCEBCFA}" src="https://github.com/user-attachments/assets/ee05a172-813b-49dd-96e5-fb6099d35389" />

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

<img width="246" height="142" alt="{DF68813D-F447-4B78-9BA6-F58317604264}" src="https://github.com/user-attachments/assets/5029ea15-9535-4c9b-a9cd-95ae794b6ca0" />
<img width="291" height="292" alt="{891F8AD7-2C2E-42DE-8222-35D553398E9D}" src="https://github.com/user-attachments/assets/6db0b579-2a34-43d7-8a53-653480af3217" />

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

<img width="255" height="140" alt="{0E11D0E9-2154-4E05-8205-7B2BA80EB6FC}" src="https://github.com/user-attachments/assets/ecf9cd7e-0ee7-4bfd-b8e4-9890683899d5" />
<img width="239" height="131" alt="{9539A7DF-E2F2-4741-AA92-E9D7C790FD4E}" src="https://github.com/user-attachments/assets/76741b8c-6ac0-48a0-9c22-d48802eaedd5" />

### hasil analisis
SVM efektif dalam memetakan batas keputusan antara jeruk dan jeruk bali, terutama setelah dilakukan feature scaling

## Kesimpulan
Ketiga model ini sama-sama bagus buat membedakan, tapi SVM cenderung lebih teliti dalam melihat batas perbedaan ukuran, sementara Decision Tree lebih enak buat dilihat alur logikanya, dan Naive Bayes itu yang paling efisien diantara yang lainya.
