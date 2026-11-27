# BitcoinPricePredictionLSTM

# Bitcoin Price Prediction Using Long Short-Term Memory (LSTM)

## 1. Introduction

Bitcoin adalah salah satu aset cryptocurrency yang memiliki tingkat volatilitas tinggi. Data historis harga Bitcoin termasuk dalam jenis sequential data atau time series data karena setiap observasi harga dicatat berdasarkan urutan waktu. Salah satu metode deep learning yang dapat digunakan untuk memproses jenis data tersebut adalah Long Short-Term Memory (LSTM).

Project ini bertujuan untuk mengimplementasikan LSTM dalam memprediksi harga penutupan Bitcoin berdasarkan data historis serta mengevaluasi performa model melalui perbandingan antara harga aktual, harga prediksi, dan metode baseline.

## 2. Case Description

Permasalahan yang diangkat dalam project ini adalah bagaimana memprediksi harga penutupan Bitcoin pada hari berikutnya berdasarkan pola pergerakan harga historis.
Model LSTM menggunakan data harga penutupan Bitcoin selama 60 hari sebelumnya sebagai input untuk menghasilkan prediksi harga penutupan satu hari berikutnya.

Sebagai contoh:

- Harga hari ke-1 hingga ke-60 digunakan untuk memprediksi harga hari ke-61.
- Harga hari ke-2 hingga ke-61 digunakan untuk memprediksi harga hari ke-62.
- Harga hari ke-3 hingga ke-62 digunakan untuk memprediksi harga hari ke-63.

Proses tersebut dilakukan secara berulang menggunakan metode sliding window.

Selain menggunakan LSTM, project ini juga menggunakan metode baseline sebagai pembanding. Baseline bekerja dengan mengasumsikan bahwa harga penutupan Bitcoin pada hari berikutnya sama dengan harga penutupan pada hari sebelumnya.

Tujuan dari project ini adalah:

- Mengimplementasikan LSTM pada permasalahan time series forecasting.
- Mempelajari pola pergerakan harga historis Bitcoin.
- Memprediksi harga penutupan Bitcoin pada hari berikutnya.
- Mengukur tingkat kesalahan prediksi model.
- Membandingkan performa LSTM dengan metode baseline.

## 3. Data Description

Dataset yang digunakan merupakan data historis perdagangan Bitcoin dengan pasangan BTC/USDT dan interval harian (1D).

### Dataset Information

| Attribute | Description |
|---|---|
| Dataset | Bitcoin Historical Data |
| Source | Kaggle – Binance Historical Data |
| File Name | btc_1d_data_2018_to_2025.csv |
| Trading Pair | BTC/USDT |
| Time Interval | Daily (1D) |
| Start Date | 1 January 2018 |
| End Date | 16 June 2026 |
| Total Records | 3,089 |
| Data Type | Time Series |
| Input Feature | Close Price |
| Sequence Length | 60 days |
| Prediction Target | Next Day Close Price |

Dataset source:

https://www.kaggle.com/datasets/novandraanugrah/bitcoin-historical-datasets-2018-2024

Meskipun nama file dataset menunjukkan periode 2018–2025, berdasarkan isi dataset yang digunakan, data aktual tersedia hingga 16 Juni 2026.

### Data Features

| Feature | Description |
|---|---|
| Open time | Waktu pencatatan data |
| Open | Harga pembukaan Bitcoin |
| High | Harga tertinggi Bitcoin |
| Low | Harga terendah Bitcoin |
| Close | Harga penutupan Bitcoin |
| Volume | Volume perdagangan Bitcoin |

Pada project ini, kolom Open time digunakan sebagai informasi waktu, sedangkan kolom Close digunakan sebagai input utama model LSTM.

### Data Preprocessing

Sebelum digunakan dalam proses training, dataset melalui beberapa tahapan preprocessing:

1. Membaca dataset dalam format CSV.
2. Mengubah kolom Open time menjadi format datetime.
3. Mengurutkan data berdasarkan tanggal.
4. Memeriksa dan menangani data yang tidak valid.
5. Memilih kolom Close sebagai input model.
6. Melakukan normalisasi menggunakan MinMaxScaler berdasarkan training data.
7. Membentuk sequential data menggunakan sliding window selama 60 hari.
8. Membagi sequence menjadi training, validation, dan testing data berdasarkan urutan waktu.

### Data Splitting

| Dataset | Percentage |
|---|---:|
| Training Data | 70% |
| Validation Data | 10% |
| Testing Data | 20% |

Training data digunakan untuk melatih model, validation data digunakan untuk memantau performa model selama training, sedangkan testing data digunakan untuk mengevaluasi kemampuan model dalam memprediksi data yang belum digunakan dalam proses training.

Pembagian dilakukan berdasarkan urutan waktu dan bukan secara acak untuk menghindari penggunaan informasi dari masa depan.

## 4. Performance Analysis

Model LSTM dilatih menggunakan data historis Bitcoin selama 20 epochs. Setelah proses training selesai, model digunakan untuk menghasilkan prediksi pada testing data.

### 4.1 Training and Validation Loss

Training loss dan validation loss digunakan untuk mengamati perkembangan model selama proses training. Grafik tersebut dapat membantu mengidentifikasi apakah model mengalami underfitting atau overfitting berdasarkan perbedaan antara kedua nilai loss.

*[Insert Training and Validation Loss Graph]*

### 4.2 Actual vs Predicted Price

Hasil prediksi model LSTM dibandingkan dengan harga aktual Bitcoin pada periode testing. Perbandingan tersebut divisualisasikan dalam bentuk grafik untuk mengetahui seberapa baik model mengikuti pergerakan harga Bitcoin.

*[Insert Actual vs Predicted Price Graph]*

### 4.3 Evaluation Metrics

Performa model dievaluasi menggunakan tiga metrik berikut:

- **Mean Absolute Error (MAE):** Mengukur rata-rata selisih absolut antara harga aktual dan harga prediksi.
- **Root Mean Squared Error (RMSE):** Mengukur tingkat kesalahan prediksi dengan memberikan penalti lebih besar terhadap kesalahan yang besar.
- **Mean Absolute Percentage Error (MAPE):** Mengukur rata-rata persentase kesalahan antara harga aktual dan harga prediksi.

### LSTM Evaluation Results

| Evaluation Metric | Result |
|---|---:|
| MAE | 7,823.25 USDT |
| RMSE | 8,711.13 USDT |
| MAPE | 8.10% |

Berdasarkan hasil evaluasi, model LSTM memiliki rata-rata kesalahan absolut prediksi sebesar 7,823.25 USDT dan rata-rata persentase kesalahan sebesar 8.10%.

### 4.4 Baseline Comparison

Untuk mengetahui efektivitas model LSTM, hasil prediksi dibandingkan dengan metode baseline yang menggunakan harga penutupan hari sebelumnya sebagai prediksi harga penutupan hari berikutnya.

| Model | MAE (USDT) | RMSE (USDT) |
|---|---:|---:|
| LSTM | 7,823.25 | 8,711.13 |
| Baseline | 1,484.16 | 2,075.22 |

Berdasarkan hasil perbandingan tersebut, metode baseline menghasilkan nilai MAE dan RMSE yang lebih rendah dibandingkan model LSTM. Hal ini menunjukkan bahwa pada periode pengujian yang digunakan, metode baseline memiliki performa prediksi yang lebih baik.

### 4.5 Performance Discussion

Meskipun LSTM memiliki kemampuan untuk mempelajari pola sequential data, hasil eksperimen menunjukkan bahwa penggunaan model deep learning yang lebih kompleks tidak selalu menghasilkan prediksi yang lebih akurat dibandingkan metode sederhana.

Beberapa kemungkinan faktor yang memengaruhi performa model adalah:

- Tingginya volatilitas harga Bitcoin.
- Model hanya menggunakan harga penutupan sebagai input.
- Perubahan pola harga antara periode training dan testing.
- Konfigurasi hyperparameter yang belum dioptimalkan.
- Tidak adanya informasi mengenai sentimen pasar, berita, maupun kondisi ekonomi global.

Untuk pengembangan selanjutnya, performa model dapat diuji kembali dengan menambahkan fitur seperti trading volume, moving average, dan indikator teknikal lainnya, serta melakukan hyperparameter tuning.

## 5. Coding

Implementasi project dilakukan menggunakan bahasa pemrograman Python melalui Google Colab dengan framework TensorFlow dan Keras.

### Technologies and Libraries

| Technology | Function |
|---|---|
| Python | Programming language |
| Google Colab | Development environment |
| Pandas | Data processing |
| NumPy | Numerical computation |
| Matplotlib | Data visualization |
| Scikit-learn | Data normalization and model evaluation |
| TensorFlow/Keras | LSTM model development |

### Implementation Workflow

1. Import libraries.
2. Upload Bitcoin historical dataset.
3. Data cleaning and preprocessing.
4. Historical price visualization.
5. Data normalization.
6. Sequence preparation using a 60-day sliding window.
7. Training, validation, and testing data splitting.
8. LSTM model development.
9. Model training for 20 epochs.
10. Bitcoin price prediction.
11. Actual and predicted price visualization.
12. Model evaluation using MAE, RMSE, and MAPE.
13. Baseline comparison.

### Google Colab Notebook

The complete source code and implementation are available through the following Google Colab notebook:

[Bitcoin Price Prediction Using LSTM – Google Colab](https://colab.research.google.com/drive/1NjZlB_bcGSoYp8looC3WlHIljYW-QBtj)

### How to Run

1. Open the Google Colab notebook.
2. Download the Bitcoin historical dataset.
3. Upload the CSV dataset when requested by the program.
4. Select Runtime and Run All.
5. Observe the training process, prediction results, visualization, and model evaluation.

## Conclusion

Pada project ini, model Long Short-Term Memory (LSTM) berhasil diimplementasikan untuk melakukan prediksi harga penutupan Bitcoin berdasarkan data historis selama 60 hari sebelumnya.

Hasil pengujian menunjukkan bahwa model LSTM menghasilkan MAE sebesar 7,823.25 USDT, RMSE sebesar 8,711.13 USDT, dan MAPE sebesar 8.10%. Namun, metode baseline menghasilkan tingkat kesalahan yang lebih rendah dibandingkan LSTM.

Melalui project ini, dapat dipahami bahwa LSTM dapat digunakan untuk menyelesaikan permasalahan time series forecasting, tetapi efektivitasnya dipengaruhi oleh karakteristik dataset, pemilihan fitur, dan konfigurasi model. Oleh karena itu, evaluasi dan perbandingan dengan metode baseline merupakan bagian penting dalam mengukur performa suatu model machine learning.
