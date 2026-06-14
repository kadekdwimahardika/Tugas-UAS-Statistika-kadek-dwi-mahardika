# 📊 Analisis Tren Kependudukan PNS menggunakan Regresi Linear & Sliding Window
### Provinsi Sulawesi Tengah (2018–2028)

Dokumentasi ini disusun untuk memodelkan historis jumlah Pegawai Negeri Sipil (PNS) di Provinsi Sulawesi Tengah berdasarkan tingkat pendidikan dan jenis kelamin, serta memproyeksikan tren kependudukan tersebut hingga tahun 2028 menggunakan pendekatan *Machine Learning* dasar.

---

## 📋 1. Identitas Peneliti
* **Nama** : Kadek Dwi Mahardika
* **NIM** : F5512520049
* **Kelas** : TI.B
* **Mata Kuliah** : Statistika & Probabilitas

---

## 🗃️ 2. Spesifikasi & Sumber Dataset

Dataset yang digunakan dalam program ini disesuaikan berdasarkan data publikasi riil yang dirilis oleh **Badan Pusat Statistik (BPS) Provinsi Sulawesi Tengah**.

* **Nama Berkas Lokal**: `Tahun,Tingkat_Pendidikan,Jenis_Kelamin.csv`
* **Sumber Data Resmi**: [BPS Provinsi Sulawesi Tengah](https://sulteng.bps.go.id/id/statistics-table/3/WWpaV01rbDBibGxqUTFWSE5rRjBkbmxYV0d0a2R6MDkjMw==/jumlah-pegawai-negeri-sipil-menurut-tingkat-pendidikan-dan-jenis-kelamin-di-provinsi-sulawesi-tengah--desember-2019.html)
* **Judul Tabel Publikasi**: *Jumlah Pegawai Negeri Sipil Menurut Tingkat Pendidikan dan Jenis Kelamin di Provinsi Sulawesi Tengah*
* **Rentang Data Historis**: Tahun 2018 hingga 2023 (6 Tahun data aktual dari BPS).
* **Rentang Proyeksi**: Tahun 2024 hingga 2028 (5 Tahun estimasi model).

### Struktur Kolom Dataset:
| Nama Kolom | Tipe Data | Peran dalam Model | Keterangan |
| :--- | :--- | :--- | :--- |
| `Tahun` | Integer | Variabel Independen ($X$) | Basis runtun waktu |
| `Tingkat_Pendidikan` | String / Object | Variabel Kategorikal | 7 Tingkat pendidikan (SD s.d. S2/S3) |
| `Jenis_Kelamin` | String / Object | Variabel Kategorikal | Laki-laki & Perempuan |
| `Jumlah_PNS_Jiwa` | Integer | Variabel Dependen ($Y$) | Angka populasi target prediksi |

---

## 🖥️ 3. Deskripsi & Arsitektur Program

Program ini menerapkan algoritma **Regresi Linear Sederhana (*Simple Linear Regression*)** dengan kombinasi teknik **Sliding Window** untuk memprediksi jumlah PNS secara spesifik pada tiap kombinasi tingkat pendidikan dan jenis kelamin (total 14 kategori isolated).

### ⚙️ Alur Kerja Sistem:

1. **Data Preprocessing (Pandas)**:
   Membaca berkas CSV dan melakukan pengurutan data kronologis menggunakan fungsi `.sort_values()` berdasarkan kategori pendidikan, gender, dan tahun agar visualisasi runtun waktu mengalir dengan benar.
2. **Penerapan Sliding Window (NumPy & Scikit-Learn)**:
   Dibandingkan menggunakan seluruh data masa lalu yang polanya mungkin sudah tidak relevan, program ini menerapkan *sliding window* berukuran **3 tahun terakhir (2021–2023)**. Model hanya mempelajari tren perubahan paling mutakhir ini melalui metode *Ordinary Least Squares*:
   $$Y = m \cdot X + c$$
3. **Continuous Forecasting**:
   Mengeksekusi fungsi `model.predict()` untuk tahun 2024–2028. Program menggabungkan titik data aktual akhir (2023) dengan awal prediksi menggunakan `np.vstack()` dan `.flatten()` agar visualisasi garis pada grafik tersambung secara kontinu tanpa terputus.

---

## 🚀 4. Panduan Menjalankan Program (Petunjuk Pengguna)

### Langkah 1: Persiapan Folder Kerja
Pastikan struktur penyimpanan berkas di komputer Anda tersusun rapi di dalam satu folder yang sama seperti berikut:
```text
📁 Tugas statistika/
│
├── 📄 prediksi_pns.py                       (Skrip Utama Python)
├── 📊 Tahun,Tingkat_Pendidikan,Jenis_Kelamin.csv  (Berkas Dataset Mentah BPS)
└── 📄 README.md                             (Dokumentasi Repositori Ini)
```

### Langkah 2: Instalasi Pustaka (Dependency Libraries)
Buka Terminal atau Command Prompt, lalu jalankan perintah instalasi berikut untuk memasang pustaka data science yang dibutuhkan:

### Bash
pip install numpy pandas matplotlib scikit-learn

### Langkah 3: Eksekusi Program
Jalankan skrip Python langsung dari terminal Anda dengan perintah berikut:

### Bash
python -u "prediksi_pns.py"