# Aplikasi Absensi dan Kegiatan Harian Mahasiswa Magang

Aplikasi web berbasis **PHP Native** dan **MySQL** untuk mencatat absensi kehadiran dan kegiatan harian mahasiswa magang. Aplikasi ini dibuat untuk **Badan Pengelola Pajak Daerah (BPPD) Kota Palembang**, sebagai pengganti pencatatan manual agar rekap kehadiran dan kegiatan magang lebih rapi, cepat, dan mudah dicetak.

## Gambaran Umum

Aplikasi memiliki dua level pengguna:

| Level | Peran |
|---|---|
| **Admin** | Mengelola data mahasiswa, data admin, absensi, kegiatan, dan pengaturan instansi |
| **Mahasiswa (User)** | Melakukan absensi, melihat riwayat absensi dan kegiatan harian, serta mengelola profil |

## Use Case

### Mahasiswa

| Use Case | Keterangan |
|---|---|
| Login dan logout | Masuk dengan username dan password |
| Absensi | Menekan tombol absensi. Hanya berhasil pada jam absensi, dan tombol dinonaktifkan setelah mahasiswa sudah absen |
| Melihat riwayat absensi | Tabel absensi pribadi, bisa dicari per tanggal dan dicetak |
| Melihat kegiatan harian | Tabel kegiatan pribadi, bisa dicari per tanggal dan dicetak |
| Melihat profil | Menampilkan data profil dan mengubah password |

### Admin

| Use Case | Keterangan |
|---|---|
| Login dan logout | Masuk dengan username dan password |
| Kelola data mahasiswa | Tambah, ubah, hapus, lihat detail, dan cari data mahasiswa, termasuk pengaturan akun pengguna |
| Kelola data admin | Tambah, ubah, dan hapus data admin, termasuk pengaturan akun |
| Kelola data absensi | Lihat, tambah, ubah, cetak, dan cari absensi per nama dan tanggal |
| Kelola data kegiatan | Lihat, tambah, ubah, hapus, cetak, dan cari kegiatan per nama dan tanggal |
| Pengaturan | Mengubah profil instansi dan waktu absensi |

```mermaid
flowchart LR
    M([Mahasiswa]) --> A1[Login]
    M --> A2[Absensi]
    M --> A3[Riwayat Absensi]
    M --> A4[Kegiatan Harian]
    M --> A5[Profil dan Ubah Password]

    AD([Admin]) --> B1[Login]
    AD --> B2[Data Mahasiswa]
    AD --> B3[Data Admin]
    AD --> B4[Data Absensi]
    AD --> B5[Data Kegiatan]
    AD --> B6[Pengaturan Instansi dan Waktu Absensi]
```

## Fitur Utama

- Login dengan dua level akses (admin dan mahasiswa). Menu navbar menyesuaikan level pengguna.
- Absensi dibatasi oleh jam absensi yang diatur admin.
- Pencarian data berdasarkan tanggal (mahasiswa) serta nama dan tanggal (admin).
- Cetak laporan absensi dan kegiatan harian.
- Pengaturan profil instansi dan waktu absensi.

## Teknologi

- PHP Native
- MySQL (database `db_magang`, 8 tabel)
- Bootstrap, jQuery, Font Awesome, Bootstrap Datepicker, dan Chart.js (di folder `template/`)
- [FPDF](http://www.fpdf.org/) untuk cetak laporan ke PDF (di folder `source/plugin/fpdf/`)
- Web server lokal seperti XAMPP atau Laragon

## Struktur Folder

```
├── apps/                  # halaman aplikasi, dikelompokkan per modul
│   ├── admin/             # kelola data admin
│   ├── beranda/           # halaman beranda
│   ├── cetak/             # cetak absensi dan kegiatan ke PDF (hasil di cetak/files/)
│   ├── data_absensi/      # data absensi (admin) dan riwayat absensi
│   ├── data_kegiatan/     # data kegiatan harian
│   ├── mahasiswa/         # kelola data mahasiswa (foto di mahasiswa/foto/)
│   ├── pengaturan/        # profil instansi, logo, dan waktu absensi
│   └── pengguna/          # fitur mahasiswa: absen, kegiatan, profil, ubah password
├── config/
│   ├── database.php       # koneksi database
│   └── function.php       # fungsi bantu
├── database/
│   └── db_magang.sql      # struktur dan data awal database
├── source/                # aset pendukung: font, gambar, dan plugin FPDF
├── template/              # aset tampilan: CSS, JS, font, dan template login
├── index.php              # halaman utama (setelah login)
├── login.php
└── logout.php
```

## Instalasi

1. Pasang XAMPP atau Laragon, lalu jalankan **Apache** dan **MySQL**.
2. Salin folder proyek ke `htdocs` (XAMPP) atau `www` (Laragon).
3. Buka phpMyAdmin dan buat database baru bernama `db_magang`.
4. Impor file `database/db_magang.sql` ke database tersebut.
5. Sesuaikan pengaturan koneksi database (host, username, password) di file `config/database.php`.
6. Buka `http://localhost/<nama-folder-proyek>/` di browser.

## Akun Demo

| Level | Username | Password |
|---|---|---|
| Admin | `pradana` | `123456` |
| Mahasiswa | `062030701635` | `123456` |

> Akun di atas hanya untuk demo. Ganti password-nya jika aplikasi dipakai di luar uji coba.

## Pengujian

Aplikasi diuji dengan metode **Black Box** pada seluruh halaman, mulai dari login, beranda, absensi, riwayat, kegiatan, profil, data mahasiswa, data admin, data absensi, data kegiatan, pengaturan, sampai logout. Semua skenario uji dinyatakan berhasil.

## Rencana Pengembangan

- Absensi berbasis **GPS** atau **QR Code** agar lokasi dan waktu kehadiran lebih akurat.
- Tampilan yang **mobile friendly**.
- Penggunaan aplikasi di instansi atau kantor lain tempat mahasiswa magang.
