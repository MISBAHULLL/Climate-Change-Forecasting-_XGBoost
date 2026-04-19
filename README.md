<div align="center">
  <h1> Simulasi Peramalan Kenaikan Suhu Bumi & Perubahan Iklim</h1>
  <p><i>Analisis Runtun Waktu (Time Series) dengan Pendekatan Machine Learning menggunakan XGBoost</i></p>
</div>

---

##  Deskripsi Proyek
Proyek sains data ini bertujuan untuk memodelkan dan meramalkan **Kenaikan Suhu Bumi Rata-rata (Land Average Temperature)** sebagai indikator utama pemanasan global. Melalui serangkaian *end-to-end Machine Learning Pipeline*, dari prapemrosesan deret waktu, uji stasioneritas, analisis ACF/PACF, penciptaan fitur (feature engineering), hingga interpretasi SHAP dan pembuatan simulator masa depan terintegrasi, proyek ini mendemonstrasikan bagaimana Machine Learning (khususnya algoritma XGBoost) dapat digunakan secara efektif untuk memecahkan masalah prediktif pada skenario perubahan iklim.

##  Modul & Teknologi Utama
- **Bahasa**: Python 3
- **Data Prep & Analysis**: Pandas, NumPy
- **Visualisasi**: Matplotlib, Seaborn
- **Time Series Analysis**: Statsmodels (ADF Test, Rolling Statistics, ACF & PACF)
- **Machine Learning**: Scikit-Learn (TimeSeriesSplit, GridSearchCV), XGBoost Regressor
- **Explainable AI (XAI)**: SHAP (SHapley Additive exPlanations)

---

##  Metodologi & Visualisasi Pipeline

### 1. Ingesti Data & Pembersihan Temporal (Data Cleaning)
Tahapan awal memastikan indeks tanggal berkesinambungan menggunakan teknik *Resample* dan komputasi nilai yang hilang dengan interpolasi secara sistemis. Noise data historis ditangani sembari mengevaluasi tren suhu dari serangkaian periode pemantauan yang komprehensif.

<div align="center">
  <img src="After_Cleaning.png" alt="Data Setelah Cleaning" width="80%">
</div>

### 2. Uji Stasioneritas & Transformasi Deret Waktu
Agar algoritma bekerja secara optimal, data diuji stasioneritasnya melalui **Augmented Dickey-Fuller (ADF) Test**. Data yang *non-stasioner* (ditunjukkan fluktuasi statistik *rolling*) lalu dibuat *stasioner* dengan teknik *Differencing*.

**Statistik Tinjauan Awal (Rolling Statistics):**
<div align="center">
  <img src="Rolling Statistic_Non-Stasioneritas.png" alt="Rolling Statistic" width="80%">
</div>

**Kondisi Deret Waktu Setelah Differencing:**
<div align="center">
  <img src="Data_after_Differencing.png" alt="Setelah Differencing" width="80%">
</div>

### 3. Ekstraksi Fitur (ACF & PACF) 
Plot Autocorrelation Function (ACF) dan Partial Autocorrelation Function (PACF) dimanfaatkan guna menganalisis batas lag berkesinambungan yang penting untuk direkayasa kembali ke dalam format fitur deret berkala, memungkinkan *supervised learning* efektif.

<div align="center">
  <img src="ACF_PACF.png" alt="ACF dan PACF" width="80%">
</div>

### 4. Evaluasi Model & Feature Importance
Model **XGBoost** secara komprehensif ditautkan dengan fitur waktu (seperti fitur *season*, tren agregat, dll). Kontribusi setiap atribut dalam mereduksi ketidakpastian dipetakan melalui *Native XGBoost Feature Importance* bersama evaluasi akurasi global (MAPE, RMSE).

<div align="center">
  <img src="Feature_Importance.png" alt="Feature Importance" width="80%">
</div>

### 5. Interpretabilitas Model GRC dengan SHAP
Untuk menjamin Machine Learning mematuhi parameter realitas iklim sains murni, penerapan kalkulus **SHAP** mendistraksi prediksi final, memperlihatkan nilai eksak kontribusi dan kelekatan tiap variabel input ke kenaikan suhu yang tervalidasi skenario logis iklim lokal.

<div align="center">
  <img src="Shap_Importance_Features.png" alt="SHAP Interpretability" width="80%">
</div>

### 6. Peramalan Berkelanjutan & Simulasi "What-If"
Kapabilitas proyek diuji sepenuhnya untuk melampaui ramalan masa depan statis, membentik ekstensi prakiraan hingga siklus 24 Bulan berikutnya serta menyiapkan model komparasi dinamika *Simulasi Risiko Keputusan "What-If"* bagi pemangku kepentingan.

**Forecasting Skala Penuh 24 Bulan:**
<div align="center">
  <img src="24_bulan.png" alt="Forecast 24 Bulan" width="80%">
</div>

**Simulasi Interaktif Pemanasan Kritis:**
<div align="center">
  <img src="Simulator.png" alt="Simulator Dashboard" width="45%">
  <img src="What-if_Simulation.png" alt="Laporan What-If" width="45%">
</div>

---

##  Instalasi & Menjalankan Proyek
Bagi periset atau pengembang lain yang ingin membedah fungsionalitas dalam penelitian di repositori ini, pastikan spesifikasi terpenuhi:
1. Pindahkan modul Anda (Terminal/CMD) ke repositori folder terkait:
   ```bash
   git clone <GANTI_YANG_SESUAI_ATAU_DOWNLOAD_ZIP>
   ```
2. Jalankan dependensi melalui `pip install -r requirements.txt` bila diperlukan, atau pastikan pustaka-pustaka di atas telah terpasang.
3. Buka Notebook:
   ```bash
   jupyter notebook Time-Series-Climate-Change-XGBoost.ipynb
   ```
   **Catatan Visualisasi:** Seluruh artefak `.png` yang tersedia digenerasi langsung dan siap untuk divisualisasikan dalam laporan proyek komersil.
