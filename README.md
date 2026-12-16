# End-to-End Machine Learning: Clustering & Classification

Repositori ini berisi proyek *end-to-end* Machine Learning yang menggabungkan pendekatan **Unsupervised Learning (Clustering)** untuk segmentasi data dan **Supervised Learning (Classification)** untuk memprediksi label *cluster* secara otomatis. Proyek ini disusun sebagai bagian dari submission kelas *Belajar Machine Learning untuk Pemula* (Dicoding).

---

## Ringkasan Alur Kerja

1. **Exploratory Data Analysis (EDA) & Preprocessing**
   - Pembersihan data (*handling missing values* & duplikat), seleksi fitur, serta transformasi/skalasi fitur numerik dan kategorikal.
   - Reduksi dimensi menggunakan **PCA (Principal Component Analysis)** untuk membantu pemisahan fitur dan visualisasi distribusi *cluster*.
2. **Clustering (Unsupervised Learning)**
   - Segmentasi data untuk menemukan kelompok alami pada dataset dan mengevaluasi kualitas pemisahan *cluster*.
   - Melakukan *inverse transform* (`data_clustering_inverse.csv`) agar hasil segmentasi kembali ke skala asli untuk kebutuhan interpretasi bisnis dan input tahap klasifikasi.
3. **Classification (Supervised Learning) & Hyperparameter Tuning**
   - Melatih model klasifikasi menggunakan label hasil *clustering* sebagai target prediksi.
   - Membandingkan performa **Decision Tree Classifier** dan **Random Forest Classifier**, kemudian mengoptimalkan parameter menggunakan **GridSearchCV**.

---

## Struktur Repositori

```text
├── [Clustering]_Submission_Akhir_BMLP_M_Wahyu_Rusdiyansah.ipynb   # Notebook EDA, PCA, Clustering & Analisis Cluster
├── [Klasifikasi]_Submission_Akhir_BMLP_MWahyuRusdiyansah.ipynb     # Notebook Klasifikasi, Evaluasi & Hyperparameter Tuning
├── data_clustering.csv                                             # Dataset hasil clustering (scaled/encoded)
├── data_clustering_inverse.csv                                     # Dataset hasil clustering dalam skala asli
└── README.md                                                       # Dokumentasi proyek
