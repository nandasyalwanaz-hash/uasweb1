# Sistem Informasi Puskesmas

Aplikasi web berbasis PHP untuk manajemen data puskesmas dengan fitur CRUD lengkap untuk master data, transaksi, dan laporan terintegrasi.

## 📋 Fitur

### Master Data
- ✅ Data Pasien (Nama, NIK, No. RM, JK, Tanggal Lahir)
- ✅ Tenaga Medis (Nama, Profesi)
- ✅ Poli
- ✅ Tindakan
- ✅ Obat (Nama, Bentuk)
- ✅ ICD-X (Kode, Diagnosa)
- ✅ Asuransi

### Transaksi
- ✅ Kunjungan Pasien (dengan relasi ke Pasien, Poli, Tenaga Medis, Asuransi)
- ✅ Pemeriksaan (TD, Nadi, Suhu, BB, TB, IMT otomatis)
- ✅ Diagnosa (ICD-X, Jenis Kasus)
- ✅ Resep Obat (Jumlah, Aturan Pakai)

### Laporan Terintegrasi
- 📊 Laporan Kunjungan (dengan data pemeriksaan)
- 📊 Laporan Pemeriksaan (dengan statistik)
- 📊 Laporan Resep Obat (dengan diagnosa dan top obat)
- 🖨️ Semua laporan bisa dicetak

## 🚀 Instalasi

1. **Ekstrak file ke folder web server**
   ```
   - Untuk XAMPP: C:/xampp/htdocs/puskes_fix/
   - Untuk WAMP: C:/wamp64/www/puskes_fix/
   ```

2. **Import database**
   - Buka phpMyAdmin
   - Buat database baru: `puskes`
   - Import file database yang Anda lampirkan

3. **Konfigurasi database**
   - Buka `config/database.php`
   - Sesuaikan:
     ```php
     define('DB_HOST', 'localhost');
     define('DB_USER', 'root');
     define('DB_PASS', '');
     define('DB_NAME', 'puskes');
     ```

4. **Akses aplikasi**
   - Buka browser: `http://localhost/puskes_fix/`
   - Login dengan:
     - Username: snz.iie
     - Password: (sesuai database Anda)

## 🎨 Tampilan

- **Desain Minimal & Modern**: Menggunakan gradient warna, shadows, dan animasi halus
- **Responsive**: Bisa diakses dari desktop dan mobile
- **Clean Interface**: Fokus pada fungsi, mudah digunakan

## 📁 Struktur Folder

```
puskes_fix/
├── config/
│   └── database.php          # Konfigurasi database
├── pages/
│   ├── auth_check.php        # Cek autentikasi
│   ├── login.php             # Halaman login
│   ├── logout.php            # Logout
│   ├── dashboard.php         # Dashboard dengan statistik
│   │
│   ├── pasien.php            # Master Data Pasien
│   ├── tenaga_medis.php      # Master Data Tenaga Medis
│   ├── poli.php              # Master Data Poli
│   ├── tindakan.php          # Master Data Tindakan
│   ├── obat.php              # Master Data Obat
│   ├── icdx.php              # Master Data ICD-X
│   ├── asuransi.php          # Master Data Asuransi
│   │
│   ├── kunjungan.php         # Transaksi Kunjungan
│   ├── pemeriksaan.php       # Transaksi Pemeriksaan
│   ├── diagnosa.php          # Transaksi Diagnosa
│   ├── resep.php             # Transaksi Resep Obat
│   │
│   ├── lap_kunjungan.php     # Laporan Kunjungan
│   ├── lap_pemeriksaan.php   # Laporan Pemeriksaan
│   └── lap_resep.php         # Laporan Resep
│
├── index.php                 # Halaman utama
├── database.sql              # File SQL database
└── README.md                 # Dokumentasi
```

## 💡 Cara Penggunaan

### 1. Master Data
- Klik menu di sidebar kiri
- Klik tombol "+ Tambah"
- Isi form dan klik "Simpan"
- Untuk edit: klik tombol "Edit" pada data yang ingin diubah
- Untuk hapus: klik tombol "Hapus"

### 2. Transaksi
- Pastikan master data sudah diisi terlebih dahulu
- Pilih kunjungan pada dropdown
- Isi data transaksi
- Simpan

### 3. Laporan
- Pilih range tanggal
- Klik "Filter"
- Untuk cetak: klik tombol "🖨️ Cetak"

## 🔐 Keamanan

- Password di-hash menggunakan PHP `password_hash()`
- Session management untuk autentikasi
- SQL injection protection dengan `mysqli_real_escape_string()`

## 🛠️ Teknologi

- **Backend**: PHP (native, tanpa framework)
- **Database**: MySQL/MariaDB
- **Frontend**: HTML5, CSS3, JavaScript (Vanilla)
- **Design**: Gradient modern, shadows, animations

## 📝 Catatan

- IMT dihitung otomatis dari BB dan TB
- Semua relasi antar tabel sudah terintegrasi
- Laporan menampilkan data dari multiple tabel
- Fitur search tersedia di halaman Pasien
- Semua form memiliki validasi

## 🤝 Support

Jika ada pertanyaan atau masalah, silakan hubungi administrator sistem.

---
**Sistem Informasi Puskesmas** - Versi 2.0
