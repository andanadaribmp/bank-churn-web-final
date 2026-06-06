# Bank Churn Analisis

Bank Churn Analisis adalah aplikasi web berbasis Machine Learning yang digunakan untuk memprediksi risiko churn nasabah bank. Aplikasi ini membantu pihak internal bank, khususnya tim CRM, dalam mengidentifikasi nasabah yang berpotensi berhenti menggunakan layanan bank sehingga strategi retensi dapat dilakukan secara lebih cepat, tepat, dan berbasis data.

## Alasan Memilih Implementasi Web

Kami memilih implementasi berbasis web karena aplikasi web lebih mudah diakses, digunakan, dan diuji oleh pengguna tanpa perlu instalasi aplikasi tambahan. Melalui sistem web, proses prediksi risiko churn nasabah dapat dilakukan dalam satu platform, mulai dari pengisian data nasabah, pemrosesan melalui model Machine Learning, penampilan hasil prediksi, tingkat risiko, probabilitas churn, rekomendasi tindakan, dashboard analitik, hingga riwayat prediksi.

Implementasi web juga sesuai dengan kebutuhan internal bank karena dapat membantu tim CRM dan manajemen dalam memantau nasabah berisiko secara lebih praktis dan terstruktur.

## Fitur Aplikasi

### 1. Login Demo

Aplikasi memiliki halaman login sebagai simulasi akses internal bank. Login pada versi ini menggunakan akun demo.

### 2. Beranda / Ringkasan Utama

Halaman Beranda menampilkan ringkasan hasil prediksi sistem, seperti:

* Total prediksi sistem
* Jumlah nasabah risiko tinggi
* Jumlah nasabah risiko sedang
* Jumlah nasabah risiko rendah
* Distribusi hasil prediksi
* Daftar nasabah yang perlu ditindaklanjuti

### 3. Dashboard Analitik

Dashboard menampilkan analisis agregat dari hasil prediksi, seperti:

* Distribusi risiko prediksi
* Ringkasan prediksi sistem
* Demografi risiko berdasarkan usia dan kategori pendapatan
* Analisis transaksi nasabah
* Referensi dataset awal

### 4. Prediksi Risiko Churn

Pengguna dapat mengisi data nasabah melalui form prediksi. Setelah data dikirim, sistem akan memproses data tersebut melalui backend dan model Machine Learning untuk menghasilkan prediksi risiko churn.

### 5. Rekomendasi Tindakan

Setelah prediksi dilakukan, sistem memberikan rekomendasi tindakan yang dapat digunakan oleh tim CRM, seperti:

* Loyalty reward
* Cross-selling produk bank
* Follow-up personal
* Edukasi manfaat layanan atau kartu

### 6. Riwayat Prediksi

Halaman Riwayat Prediksi menampilkan data hasil prediksi yang sudah dilakukan. Fitur pada halaman ini meliputi:

* Menampilkan 20 riwayat prediksi terbaru
* Pencarian data berdasarkan nama nasabah
* Membersihkan tampilan histori tanpa menghapus data dari sistem

### 7. Tentang Proyek

Halaman ini berisi penjelasan mengenai tujuan proyek, fitur aplikasi, serta informasi kelompok pengembang.

## Teknologi yang Digunakan

### Frontend

* Vite
* JavaScript
* HTML
* CSS
* Tailwind CSS
* Axios

### Backend

* Python
* Flask
* Flask-CORS
* RESTful API

### Machine Learning

* TensorFlow / Keras
* Scikit-learn
* Pandas
* NumPy

### Penyimpanan Data

* Data riwayat prediksi disimpan menggunakan file JSON, yaitu `predictions.json`.
* Pada versi ini, aplikasi belum menggunakan database SQL.
* Penyimpanan JSON digunakan karena RESTful API pada requirement memperbolehkan penyimpanan data dengan atau tanpa database.

## Struktur Folder Project

```text
bank-churn-app/
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── services/
│   │   │   └── api.js
│   │   ├── styles/
│   │   ├── main.js
│   │   └── style.css
│   ├── index.html
│   ├── package.json
│   ├── package-lock.json
│   └── vite.config.js
│
└── backend/
    ├── app.py
    ├── custom_layers.py
    ├── predictions.json
    ├── requirements.txt
    ├── model/
    │   └── best_churn_model.keras
    └── preprocessor/
        ├── feature_cols.pkl
        └── scaler.pkl
```

## Akun Demo

Gunakan akun berikut untuk masuk ke aplikasi:

```text
Email: admin@bankchurn.com
Password: admin123
```

Login pada aplikasi ini masih menggunakan akun demo statis karena fokus utama proyek adalah integrasi frontend, backend RESTful API, model AI, dashboard, prediksi churn, dan riwayat prediksi. Jika dikembangkan lebih lanjut untuk kebutuhan production, sistem login dapat dihubungkan dengan backend authentication dan database user.

## Cara Menjalankan Project

Untuk menjalankan aplikasi ini, backend dan frontend perlu dijalankan secara terpisah.

---

## 1. Menjalankan Backend

Masuk ke folder backend:

```bash
cd backend
```

Buat virtual environment:

```bash
py -3.12 -m venv venv
```

Aktifkan virtual environment:

```bash
venv\Scripts\Activate.ps1
```

Install dependency backend:

```bash
pip install -r requirements.txt
```

Jika instalasi TensorFlow mengalami timeout karena ukuran file cukup besar, gunakan perintah berikut:

```bash
python -m pip install --timeout 1000 --retries 10 tensorflow==2.21.0
```

Setelah dependency berhasil di-install, jalankan backend:

```bash
python app.py
```

Backend akan berjalan pada:

```text
http://127.0.0.1:5000
```

Untuk mengecek apakah backend sudah berjalan, buka endpoint berikut di browser:

```text
http://127.0.0.1:5000/api/health
```

---

## 2. Menjalankan Frontend

Buka terminal baru, lalu masuk ke folder frontend:

```bash
cd frontend
```

Install dependency frontend:

```bash
npm install
```

Jalankan frontend:

```bash
npm run dev
```

Frontend akan berjalan pada:

```text
http://localhost:5173
```

---

## 3. Alur Pengujian Aplikasi

Setelah backend dan frontend berjalan, lakukan pengujian dengan langkah berikut:

1. Buka aplikasi pada `http://localhost:5173`.
2. Login menggunakan akun demo.
3. Buka halaman Beranda untuk melihat ringkasan hasil prediksi.
4. Buka halaman Dashboard untuk melihat analisis agregat.
5. Masuk ke halaman Prediksi Risiko.
6. Isi seluruh form data nasabah.
7. Klik tombol Prediksi Risiko Churn.
8. Lihat hasil prediksi, tingkat risiko, probabilitas churn, dan rekomendasi tindakan.
9. Buka halaman Histori untuk melihat riwayat prediksi.
10. Gunakan fitur pencarian untuk mencari nama nasabah.
11. Gunakan tombol Bersihkan Tampilan untuk mengosongkan tampilan histori tanpa menghapus data backend.

## Endpoint API

### 1. Health Check

```text
GET /api/health
```

Digunakan untuk mengecek apakah backend berjalan.

### 2. Prediksi Churn

```text
POST /api/predict
```

Digunakan untuk mengirim data nasabah ke backend dan mendapatkan hasil prediksi churn.

### 3. Riwayat Prediksi

```text
GET /api/predictions
```

Digunakan untuk mengambil data riwayat prediksi yang tersimpan pada `predictions.json`.

## Status Requirement

Requirement yang sudah diterapkan:

* Menggunakan networking calls untuk berinteraksi dengan API.
* Menggunakan module bundler Vite.
* Menggunakan Axios untuk komunikasi frontend dan backend.
* Menggunakan Tailwind CSS sebagai styling utility tambahan.
* Membangun RESTful API untuk mendukung frontend.
* RESTful API memiliki URL standar.
* RESTful API dapat menyimpan data tanpa database menggunakan file JSON.
* Mengintegrasikan model AI/Machine Learning sebagai fitur utama aplikasi.
* Fitur utama aplikasi berjalan tanpa crash pada pengujian lokal.
* Membuat representasi visual UI.
* Layout aplikasi dibuat responsif.

Requirement yang belum diterapkan:

* RESTful API belum menggunakan Express karena backend menggunakan Flask. Flask dipilih karena model AI menggunakan Python, TensorFlow, dan Keras.
* Aplikasi belum menggunakan database SQL karena data sementara disimpan dalam file JSON.
* Deployment ke server belum dilakukan pada versi ini.

## Catatan Penting

* Folder `node_modules` tidak disertakan karena dapat dibuat ulang dengan `npm install`.
* Folder `venv` tidak disertakan karena dapat dibuat ulang dengan `py -3.12 -m venv venv`.
* Data histori prediksi tersimpan pada file `backend/predictions.json`.
* Model Machine Learning tersimpan pada folder `backend/model/`.
* File preprocessing tersimpan pada folder `backend/preprocessor/`.
* Untuk menjalankan aplikasi, backend dan frontend harus sama-sama aktif.

## Pengembangan Lanjutan

Aplikasi ini masih berupa prototype/demo untuk kebutuhan proyek. Pengembangan lanjutan yang dapat dilakukan antara lain:

* Menambahkan autentikasi user berbasis backend.
* Menambahkan database untuk penyimpanan data.
* Melakukan deployment frontend dan backend ke server.
* Menambahkan role user seperti admin, CRM, dan manajemen.
* Menambahkan visualisasi dashboard yang lebih lengkap berdasarkan dataset asli.
