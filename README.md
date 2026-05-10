# 📊 Customer Churn Prediction — Telco

[![Python](https://img.shields.io/badge/Python-3.9+-blue.svg)](https://python.org)
[![Scikit-learn](https://img.shields.io/badge/Scikit--learn-1.4-orange.svg)](https://scikit-learn.org)
[![XGBoost](https://img.shields.io/badge/XGBoost-2.0-green.svg)](https://xgboost.readthedocs.io)

> Proyek portofolio data science — membangun model prediksi churn pelanggan telekomunikasi dengan pendekatan end-to-end dari EDA hingga insight bisnis.

---

## 🎯 Problem Statement

Perusahaan telekomunikasi menghadapi masalah **customer churn** — pelanggan yang berhenti berlangganan. Biaya mendapatkan pelanggan baru rata-rata **5–7× lebih mahal** dibanding mempertahankan yang ada. Proyek ini bertujuan:

- Memprediksi pelanggan yang berisiko tinggi untuk churn
- Mengidentifikasi faktor-faktor utama penyebab churn
- Memberikan rekomendasi bisnis berbasis data untuk tim retention

---

## 📁 Struktur Proyek

```
churn-prediction/
│
├── data/
│   ├── WA_Fn-UseC_-Telco-Customer-Churn.csv   # Raw dataset (dari Kaggle)
│   └── plot_*.png                              # Visualisasi hasil EDA
│
├── notebooks/
│   ├── 01_EDA_Churn_Prediction.ipynb           # Exploratory Data Analysis
│   ├── 02_Feature_Engineering.ipynb            # Feature Engineering & Preprocessing
│   └── 03_Modeling_Evaluation.ipynb            # Modeling, Tuning & Evaluasi
│
├── requirements.txt
└── README.md
```

---

## 📊 Dataset

- **Sumber:** [Kaggle — Telco Customer Churn](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)
- **Ukuran:** 7.043 baris × 21 kolom
- **Target:** `Churn` (Yes/No)
- **Fitur utama:** tenure, MonthlyCharges, Contract, InternetService, TechSupport, dll.

---

## 🔍 Temuan EDA (Key Insights)

| Temuan | Detail |
|--------|--------|
| 📉 **Imbalanced dataset** | Hanya 26.5% pelanggan yang churn |
| 📆 **Kontrak berpengaruh besar** | Churn rate Month-to-Month: ~43%, Two-year: ~3% |
| ⏳ **Pelanggan baru paling berisiko** | Median tenure pelanggan churn hanya 10 bulan |
| 💰 **Tagihan tinggi = churn lebih tinggi** | Rata-rata MonthlyCharges churn: $74 vs $61 |
| 🔒 **Tanpa fitur keamanan = churn lebih tinggi** | Pelanggan tanpa OnlineSecurity churns 2× lebih sering |

---

## 🤖 Model & Hasil

| Model | F1-Score | AUC-ROC |
|-------|----------|---------|
| Logistic Regression (baseline) | *TBD* | *TBD* |
| Random Forest | *TBD* | *TBD* |
| XGBoost (tuned) | *TBD* | *TBD* |

*Diperbarui setelah notebook 03 selesai.*

---

## 💡 Rekomendasi Bisnis

1. **Prioritaskan pelanggan Month-to-Month** yang ada di bulan 1–12 untuk program retention
2. **Tawarkan insentif upgrade kontrak** ke pelanggan baru (diskon tahun pertama untuk kontrak 1 tahun)
3. **Bundle paket keamanan** (OnlineSecurity + TechSupport) untuk mengurangi churn di segmen internet

---

## 🛠️ Cara Menjalankan

```bash
# 1. Clone repo
git clone https://github.com/username/churn-prediction.git
cd churn-prediction

# 2. Install dependencies
pip install -r requirements.txt

# 3. Download dataset dari Kaggle, simpan di folder data/

# 4. Jalankan notebook secara berurutan
jupyter notebook notebooks/01_EDA_Churn_Prediction.ipynb
```

---

## 👤 Tentang Proyek

**Stack:** Python · Pandas · Scikit-learn · XGBoost · SHAP · Matplotlib · Seaborn
