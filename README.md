# lab.fintech - Bank Customer Churn Prediction

Dashboard prediksi churn nasabah bank, dibuat dari data `Churn_Modelling.csv` (10.000 nasabah).

## Isi repo

| Berkas | Keterangan |
| --- | --- |
| `Churn_Modelling.csv` | Data asli (10.000 nasabah) |
| `felicia_fintech_dashboard.ipynb` | Notebook versi revisi - bisa dijalankan di Colab/Jupyter, CSV otomatis diunduh dari repo ini |
| `index.html` + `data.js` (branch `gh-pages`) | Dashboard web statis - tidak butuh server |

## Cara mengaktifkan GitHub Pages (gratis, permanen)

1. Buka **Settings > Pages** di repo ini.
2. Source: **Deploy from a branch**, pilih branch **`gh-pages`**, folder **`/ (root)`**, klik Save.
3. 1-2 menit kemudian dashboard bisa diakses di `https://affelgato.github.io/lab.fintech/`.

Dashboard versi web berjalan sepenuhnya di browser: model Gradient Boosting (ROC-AUC 0.868)
sudah "dikunci" ke dalam `data.js`, jadi slider prediksi dan unggah CSV tetap berfungsi
tanpa server Python - tidak seperti link Colab/Gradio yang mati dalam seminggu.

## Ringkasan model (diuji pada 2.000 data uji)

| Model | Akurasi | Presisi | Recall | F1 | ROC-AUC |
| --- | --- | --- | --- | --- | --- |
| Logistic Regression | 0.714 | 0.387 | 0.700 | 0.499 | 0.777 |
| KNN | 0.843 | 0.774 | 0.319 | 0.452 | 0.817 |
| **Gradient Boosting** | **0.869** | 0.805 | 0.467 | 0.591 | **0.868** |

Model utama: **Gradient Boosting** - menggantikan Random Forest karena ROC-AUC lebih tinggi.
