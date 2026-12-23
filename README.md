# TaskFlow 📋

Aplikasi web manajemen tugas harian sederhana berbasis **PHP** dan **MySQL**. TaskFlow dikembangkan untuk membantu pengguna mengelola tugas, memantau deadline, serta melihat progres penyelesaian tugas melalui dashboard yang informatif.

Dibuat sebagai **Proyek Akhir Mata Kuliah Pemrograman dan Desain Web**.

<p align="left">
  <img src="https://img.shields.io/badge/PHP-8.x-777BB4?logo=php&logoColor=white" alt="PHP">
  <img src="https://img.shields.io/badge/MySQL-8.x-4479A1?logo=mysql&logoColor=white" alt="MySQL">
  <img src="https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white" alt="CSS3">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black" alt="JavaScript">
</p>

---

## ✨ Fitur Utama

- **Dashboard Statistik** — menampilkan ringkasan total tugas, tugas selesai, dan tugas pending, dilengkapi progress bar.
- **CRUD Tugas** — menambahkan, melihat, mengubah status, dan menghapus tugas.
- **Pencarian Real-time** — mencari tugas berdasarkan judul atau deskripsi.
- **Filter Status** — menyaring daftar tugas berdasarkan kategori Semua, Pending, atau Selesai.
- **Indikator Deadline** — menampilkan badge peringatan untuk tugas dengan deadline kurang dari atau sama dengan 3 hari, maupun tugas yang sudah terlambat.
- **Validasi Form** — validasi judul tugas di sisi client dan server, dengan ketentuan wajib diisi dan maksimal 255 karakter.
- **Responsive Design** — tampilan yang menyesuaikan berbagai ukuran layar, mulai dari desktop, tablet, hingga perangkat mobile.

---

## 🛠️ Teknologi yang Digunakan

| Lapisan | Teknologi |
|---|---|
| Backend | PHP (Prosedural, MySQLi) |
| Database | MySQL / MariaDB |
| Frontend | HTML5, CSS3 (Custom), JavaScript (Vanilla) |
| Ikon | Font Awesome 6.4 |
| Font | Inter (Google Fonts) |

---

## 📁 Struktur Proyek

```text
taskflow/
├── assets/
│   └── css/
│       └── style.css          # Seluruh styling aplikasi
│
├── config.php                 # Konfigurasi database (jangan di-commit)
├── config.example.php         # Template konfigurasi database
├── db_praktikum.sql           # Struktur dan data awal database
├── index.php                  # Dashboard dan daftar tugas
├── tambah.php                 # Form tambah tugas
├── update_status.php          # Toggle status Pending ↔ Selesai
├── hapus.php                  # Menghapus tugas
├── test_koneksi.php           # Pengujian koneksi database
└── README.md                  # Dokumentasi proyek
```

---

## 🚀 Instalasi dan Cara Menjalankan

Ikuti langkah-langkah berikut untuk menjalankan TaskFlow di lingkungan lokal.

### 1. Prasyarat

Pastikan perangkat Anda sudah memiliki:

- PHP versi 7.4 atau lebih baru (disarankan PHP 8.x).
- MySQL atau MariaDB.
- Web server Apache/Nginx atau PHP Built-in Server.

Periksa versi PHP dan MySQL melalui terminal:

```bash
php -v
mysql --version
```

### 2. Clone Repository

Clone repository TaskFlow dari GitHub:

```bash
git clone https://github.com/<username>/taskflow.git
```

Masuk ke direktori proyek:

```bash
cd taskflow
```

> Ganti `<username>` dengan username GitHub pemilik repository.

### 3. Membuat Database dan Import SQL

Buat database baru melalui MySQL:

```sql
CREATE DATABASE db_praktikum
CHARACTER SET utf8mb4
COLLATE utf8mb4_general_ci;
```

Import file database yang tersedia di repository:

```bash
mysql -u root -p db_praktikum < db_praktikum.sql
```

Untuk memastikan database berhasil dibuat, jalankan:

```sql
USE db_praktikum;

SHOW TABLES;

SELECT * FROM tugas;
```

### 4. Konfigurasi Database

Salin file konfigurasi contoh:

```bash
cp config.example.php config.php
```

Kemudian buka `config.php` dan sesuaikan kredensial database dengan konfigurasi MySQL lokal Anda:

```php
<?php

$host = "localhost";
$user = "root";
$pass = ""; 
$db   = "db_praktikum";
```

> **Catatan:** File `config.php` sudah dimasukkan ke dalam `.gitignore` agar informasi kredensial database tidak ikut terunggah ke repository. Gunakan `config.example.php` sebagai template konfigurasi.

### 5. Pengujian Koneksi Database

Jalankan perintah berikut untuk memastikan aplikasi berhasil terhubung ke database:

```bash
php test_koneksi.php
```

Jika koneksi berhasil, akan muncul pesan:

```text
Koneksi berhasil!
```

### 6. Menjalankan Aplikasi

Terdapat beberapa pilihan untuk menjalankan TaskFlow.

**Opsi A — PHP Built-in Server (Direkomendasikan)**

Jalankan perintah berikut dari direktori proyek:

```bash
php -S localhost:8000
```

Kemudian buka alamat berikut melalui browser:

```text
http://localhost:8000/index.php
```

**Opsi B — XAMPP / Laragon**

1. Salin folder `taskflow` ke direktori `htdocs` (XAMPP) atau `www` (Laragon).
2. Pastikan Apache dan MySQL sudah berjalan.
3. Buka aplikasi melalui browser:

```text
http://localhost/taskflow/index.php
```

**Opsi C — Nginx + PHP-FPM**

Konfigurasikan Nginx dengan mengarahkan root virtual host ke direktori proyek `taskflow` dan meneruskan pemrosesan file PHP ke PHP-FPM.

---

## 🗄️ Skema Database

TaskFlow menggunakan database `db_praktikum` dengan tabel utama bernama `tugas`.

### Struktur Tabel `tugas`

| Kolom | Tipe Data | Keterangan |
|---|---|---|
| `id` | INT (PK, AUTO_INCREMENT) | ID unik setiap tugas |
| `judul` | VARCHAR(255) NOT NULL | Judul tugas |
| `deskripsi` | TEXT | Deskripsi tugas (opsional) |
| `deadline` | DATE | Tanggal deadline (opsional) |
| `status` | ENUM('Pending', 'Selesai') | Status tugas, default `Pending` |

---

## 🔐 Keamanan dan Catatan Pengembangan

Beberapa aspek keamanan dan keterbatasan yang perlu diperhatikan dalam pengembangan TaskFlow:

- **Konfigurasi Database:** Jangan mengunggah `config.php` ke repository. Gunakan `config.example.php` sebagai template konfigurasi.
- **Keamanan Query:** Proses penambahan tugas pada `tambah.php` menggunakan `mysqli_real_escape_string()` untuk menangani input judul dan deskripsi.
- **Validasi ID:** File `update_status.php` dan `hapus.php` menggunakan `intval()` untuk mengonversi parameter ID yang diterima melalui `$_GET`.
- **Proteksi CSRF:** Aplikasi belum memiliki mekanisme perlindungan CSRF. Pengembangan selanjutnya disarankan untuk menambahkan token CSRF pada aksi perubahan status dan penghapusan tugas.
- **Validasi Deadline:** Validasi format tanggal pada `tambah.php` belum dilakukan secara ketat. Disarankan untuk menambahkan validasi format `YYYY-MM-DD` serta pemeriksaan tanggal yang valid.
- **Fitur Sorting:** Fitur pengurutan berdasarkan deadline (`sort-deadline`) dan status (`sort-status`) masih berupa placeholder dan belum memiliki implementasi fungsional.

---

## 🧪 Pengujian Fitur

Setelah aplikasi berhasil dijalankan, lakukan pengujian terhadap fitur-fitur berikut:

- [ ] Dashboard statistik menampilkan jumlah tugas dengan benar.
- [ ] Menambahkan tugas baru melalui `tambah.php`.
- [ ] Mengubah status tugas dari Pending menjadi Selesai dan sebaliknya.
- [ ] Menghapus tugas melalui tombol hapus dengan konfirmasi.
- [ ] Melakukan pencarian tugas berdasarkan judul dan deskripsi.
- [ ] Menggunakan filter status Semua, Pending, dan Selesai.
- [ ] Menampilkan badge peringatan untuk deadline kurang dari atau sama dengan 3 hari.
- [ ] Menampilkan indikator untuk tugas yang sudah melewati deadline.
- [ ] Memastikan tampilan responsif pada desktop, tablet, dan perangkat mobile.

---

## 📝 Lisensi

Proyek ini dibuat untuk keperluan pembelajaran dalam Mata Kuliah Pemrograman dan Desain Web.

Bebas digunakan, dipelajari, dan dimodifikasi untuk keperluan non-komersial maupun pengembangan lebih lanjut.

---

## 👤 Author

**Information Technology Student**

Proyek Akhir Mata Kuliah Pemrograman dan Desain Web

© 2025 TaskFlow. All Rights Reserved.