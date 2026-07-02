# PM2.5 Spatial Estimation & Forecasting WebGIS (DKI Jakarta)

Selamat datang di repositori utama **Proyek Capstone CAPS-26**. Proyek ini dirancang untuk melakukan estimasi spasial dan prediksi time-series konsentrasi **PM2.5** di wilayah DKI Jakarta dengan memanfaatkan data satelit **Aerosol Optical Depth (AOD)** Himawari-9, data cuaca historis, serta data pemantauan stasiun darat (ground stations).

Seluruh kode dan modul dalam proyek ini dikembangkan secara kolaboratif oleh tim **CAPS-26**. Silakan kunjungi profil organisasi kami di GitHub:

👉 **[GitHub Organization CAPS-26](https://github.com/CAPS-26)**

---

## Struktur Folder

Proyek ini dibangun secara modular yang memisahkan bagian penelitian model, pemrosesan backend, dan visualisasi frontend ke dalam **4 folder utama**:

```text
capstone/
├── 📁 backend/                    # REST API & Pipeline Pemrosesan Data (FastAPI)
├── 📁 frontend/                   # Aplikasi Web Interaktif / WebGIS (Next.js)
├── 📁 spatial-pm25-estimator/     # Notebook Riset & Model Estimasi Spasial (Random Forest)
└── 📁 lstm-pm25-forecast/         # Notebook Riset & Model Prediksi Time-Series (LSTM)
```

Setiap folder memiliki dokumentasi (`README.md`) internal masing-masing yang menjelaskan instruksi instalasi dan detail teknis lebih lanjut. Di bawah ini adalah ringkasan untuk setiap modul:

### 1. [backend](./backend)
*   **Deskripsi**: REST API backend yang berfungsi sebagai mesin utama pemrosesan data, manajemen database, dan deployment model machine learning.
*   **Fitur Utama**:
    *   **Data Ingestion Pipeline**: Mengunduh dan memproses file satelit `.nc` (Himawari, VIIRS), melakukan crawling data cuaca (Open-Meteo), serta mengumpulkan data PM2.5 dari stasiun darat secara berkala.
    *   **Estimation & Prediction Service**: Menjalankan model Random Forest (untuk estimasi spasial) dan model LSTM (untuk prediksi tren ke depan).
    *   **Database Management**: Menggunakan PostgreSQL dengan ekstensi spasial **PostGIS** dan migrasi otomatis dengan **Alembic**.
    *   **Containerization**: Dilengkapi konfigurasi Docker & Docker Compose untuk kemudahan deployment.
*   **Teknologi**: Python, FastAPI, Alembic, PostgreSQL/PostGIS, Docker.

### 2. [frontend](./frontend)
*   **Deskripsi**: Aplikasi web interaktif berbasis WebGIS untuk menyajikan hasil analisis, visualisasi spasial, dan grafik prediksi kepada pengguna akhir.
*   **Fitur Utama**:
    *   **Peta Interaktif (WebGIS)**: Menggunakan Leaflet untuk memetakan poligon estimasi PM2.5 (resolusi 1x1 km) di seluruh DKI Jakarta dan menampilkan sebaran stasiun pemantau.
    *   **Visualisasi Tren (Charts & Calendar)**: Menyediakan visualisasi kalender historis dan grafik prediksi time-series PM2.5.
    *   **Secure API Proxy**: Menggunakan Server API Routes internal Next.js untuk berinteraksi dengan backend guna menghindari isu CORS di browser klien.
*   **Teknologi**: React, Next.js (App Router), Tailwind CSS, Leaflet (`react-leaflet`).

### 3. [spatial-pm25-estimator](./spatial-pm25-estimator)
*   **Deskripsi**: Repositori riset dan pengembangan model **Random Forest Regression (RFR)** untuk mengestimasi konsentrasi PM2.5 secara spasial di area Jakarta yang tidak terjangkau stasiun darat.
*   **Fitur & Pipeline Jupyter Notebook**:
    *   `01_Data_Extraction.ipynb`: Ekstraksi nilai piksel AOD dari citra raster satelit Himawari-9 dan penggabungan dengan data cuaca.
    *   `02_Cleaning_and_Imputation.ipynb`: Imputasi data AOD yang hilang akibat tutupan awan menggunakan interpolasi spasial dan temporal.
    *   `03_Feature_Engineering_and_EDA.ipynb`: Rekayasa fitur seperti dekomposisi vektor angin ($u$ dan $v$), *weather lags* (inersia atmosfer), dan siklus waktu.
    *   `04_Modeling_RFR.ipynb`: Pelatihan model RFR menggunakan validasi silang *Leave-One-Station-Out (LOSOCV)* untuk menghindari bias spasial.
    *   `05_Spatial_Prediction_and_Mapping.ipynb`: Pemetaan interpolasi spasial dengan resolusi grid 1km x 1km di seluruh DKI Jakarta.
*   **Output**: Model terserialisasi (`.pkl` / `.joblib`) yang digunakan langsung oleh `backend`.

### 4. [lstm-pm25-forecast](./lstm-pm25-forecast)
*   **Deskripsi**: Repositori riset dan pengembangan model **Long Short-Term Memory (LSTM)** untuk memprediksi konsentrasi PM2.5 beberapa jam/hari ke depan (forecasting) berdasarkan pola historis.
*   **Fitur & Pipeline Jupyter Notebook**:
    *   Pemrosesan data runtun waktu (time-series) dan penanganan data kosong (*data quality checking*).
    *   Optimasi hyperparameter model LSTM menggunakan framework **Optuna** (tuning learning rate, unit LSTM, batch size, dsb).
    *   Riset perbandingan model *univariate* vs *multivariate* (memanfaatkan variabel cuaca, AOD, dan NDVI dari Google Earth Engine).
    *   Kode crawler data historis untuk kebutuhan *retraining*.
*   **Output**: Model prediksi time-series yang diintegrasikan ke sistem backend untuk memproyeksikan kualitas udara DKI Jakarta.

---

## Panduan Memulai Cepat

Untuk mempermudah penelaahan dan pengujian sistem secara menyeluruh, Anda disarankan menjalankan modul backend dan frontend:

1.  **Menjalankan Backend**:
    *   Buka folder [backend/](./backend).
    *   Salin `.env.example` ke `.env` dan isi variabel yang diperlukan.
    *   Jalankan secara lokal menggunakan Python virtual environment atau jalankan `docker compose up --build`.
2.  **Menjalankan Frontend**:
    *   Buka folder [frontend/](./frontend).
    *   Salin `.env.example` ke `.env.local` dan sesuaikan target `API_BASE_URL` ke server backend.
    *   Jalankan menggunakan `npm install && npm run dev` dan buka `http://localhost:3000`.

---

## Tim CAPS-26

Proyek ini dibangun dan dipelihara oleh anggota tim **CAPS-26**. Informasi kontributor selengkapnya serta seluruh repositori terkait dapat diakses di tautan berikut:

🔗 **[https://github.com/CAPS-26](https://github.com/CAPS-26)**
