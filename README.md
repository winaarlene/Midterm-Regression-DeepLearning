# UTS Midterm Regression - Prediksi Tahun Rilis Lagu

## 📋 Deskripsi Proyek

Proyek ini merupakan implementasi model **Deep Learning** untuk menyelesaikan permasalahan **regresi** dalam memprediksi tahun rilis lagu berdasarkan 90 fitur audio. Model ini menggunakan arsitektur **Multi-Layer Perceptron (MLP)** yang dibangun dengan **TensorFlow/Keras**.

Dataset yang digunakan berukuran **422.88 MB** dengan **515,344 baris data** dan **90 fitur numerik**.

---

## 🎯 Tujuan

Membangun model regresi untuk memprediksi **tahun rilis lagu** (target variable) berdasarkan karakteristik audio yang diekstrak dari lagu tersebut.

---

## 🛠️ Teknologi yang Digunakan

- **Python 3.x**
- **TensorFlow/Keras** - Framework Deep Learning
- **Scikit-learn** - Preprocessing dan evaluasi model
- **Pandas** - Manipulasi data
- **NumPy** - Komputasi numerik
- **gdown** - Download dataset dari Google Drive

---

## 📊 Dataset

### Karakteristik Dataset:

- **Jumlah Baris**: 515,344 data
- **Jumlah Fitur**: 90 fitur numerik (feature_1 hingga feature_90)
- **Target Variable**: Tahun rilis lagu (contoh: 2001, 2005, dll.)
- **Ukuran File**: 422.88 MB
- **Format**: CSV tanpa header

### Sumber Dataset:

Dataset diunduh dari Google Drive menggunakan library `gdown`.

---

## 🏗️ Arsitektur Model

Model menggunakan arsitektur **Multi-Layer Perceptron (MLP)** dengan struktur sebagai berikut:

```
Input Layer (90 fitur)
    ↓
Dense Layer (128 neurons, ReLU) + Dropout (0.2)
    ↓
Dense Layer (64 neurons, ReLU)
    ↓
Dense Layer (32 neurons, ReLU)
    ↓
Output Layer (1 neuron, Linear Activation)
```

### Hyperparameter:

- **Optimizer**: Adam (learning rate = 0.001)
- **Loss Function**: Mean Squared Error (MSE)
- **Batch Size**: 64
- **Maximum Epochs**: 100
- **Early Stopping**: Patience = 5 epochs
- **Validation Split**: 10% dari data training

---

## 🔄 Pipeline Preprocessing

1. **Data Loading**: Membaca dataset CSV dan memberikan nama kolom
2. **Sampling**: Dapat menggunakan sampel data atau full dataset (SAMPLE_FRACTION)
3. **Target Standardization**: Menormalisasi target variable (tahun) untuk membantu konvergensi model
4. **Train-Test Split**: 80% training, 20% testing (random_state=42)
5. **Feature Preprocessing**:
   - Imputation: Mengisi missing values dengan median
   - Scaling: Standardisasi fitur menggunakan StandardScaler
6. **Denormalization**: Mengembalikan prediksi ke skala tahun asli

---

## 📈 Metrik Evaluasi

Model dievaluasi menggunakan metrik berikut (pada skala tahun asli):

- **MSE (Mean Squared Error)**: Rata-rata kuadrat error
- **RMSE (Root Mean Squared Error)**: Akar kuadrat dari MSE
- **MAE (Mean Absolute Error)**: Rata-rata absolute error dalam tahun
- **R² (R-squared)**: Proporsi varians yang dijelaskan model

---

## 🚀 Cara Menjalankan

### 1. Install Dependencies

```bash
pip install gdown pandas numpy tensorflow scikit-learn
```

### 2. Download Dataset

Dataset akan otomatis diunduh saat menjalankan cell kedua di notebook:

```python
import gdown
gdown.download("https://drive.google.com/uc?id=1f8eaAZY-7YgFxLcrL3OkvSRa3onNNLb9")
```

### 3. Jalankan Notebook

Buka file `uts-midterm-regression.ipynb` di Jupyter Notebook atau Google Colab, lalu jalankan semua cell secara berurutan.

### 4. Konfigurasi Sampling (Opsional)

Untuk menggunakan sampel data (lebih cepat untuk testing):

```python
SAMPLE_FRACTION = 0.1  # Gunakan 10% data
```

Untuk menggunakan full dataset:

```python
SAMPLE_FRACTION = 1.0  # Gunakan 100% data
```

---

## 📝 Struktur Kode

### Cell 1-2: Setup dan Download Dataset

- Install library `gdown`
- Download dataset dari Google Drive

### Cell 3-5: Eksplorasi Data Awal

- Load dataset
- Cek dimensi data (shape)
- Cek ukuran file

### Cell 6-7: Import Libraries

- Import semua library yang dibutuhkan
- Setup TensorFlow environment

### Cell 8: Data Loading

- Load CSV dengan nama kolom custom
- Validasi file

### Cell 9: Data Sampling dan Target Standardization

- Sampling data (jika diperlukan)
- Normalisasi target variable
- Train-test split

### Cell 10: Preprocessing Pipeline

- Imputation dan scaling fitur
- Transformasi data untuk training

### Cell 11: Model Definition

- Definisi arsitektur MLP
- Compile model

### Cell 12: Model Training

- Training dengan early stopping
- Tracking training duration

### Cell 13: Model Evaluation

- Prediksi pada test set
- Denormalisasi hasil prediksi
- Perhitungan metrik evaluasi

### Cell 14: Interpretasi Hasil

- Analisis performa model
- Kesimpulan

---

## 🎓 Hasil dan Interpretasi

### Interpretasi Metrik:

- **MAE**: Menunjukkan rata-rata error prediksi dalam **tahun**. Semakin kecil, semakin akurat.
- **RMSE**: Lebih sensitif terhadap outlier dibanding MAE.
- **R²**:
  - R² > 0.5: Model cukup baik menjelaskan varians data
  - R² < 0.5: Model perlu improvement (arsitektur, hyperparameter tuning)

---

## 🔧 Potential Improvements

1. **Hyperparameter Tuning**:

   - Eksperimen dengan jumlah layer dan neurons
   - Optimasi learning rate
   - Coba berbagai dropout rates

2. **Advanced Architectures**:

   - Batch Normalization
   - Residual Connections
   - Ensemble methods

3. **Feature Engineering**:

   - Feature selection
   - Dimensionality reduction (PCA)
   - Feature importance analysis

4. **Regularization**:
   - L1/L2 regularization
   - Increase dropout
   - Data augmentation
