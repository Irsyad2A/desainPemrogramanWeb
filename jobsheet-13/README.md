# Jobsheet 13 — Deployment & Dokumentasi (SIMPUS-Mini)

Sub-CPMK: Mendeploy dan mendokumentasikan aplikasi.

Ini adalah **snapshot akhir** proyek SIMPUS-Mini setelah rangkaian Jobsheet 1–12.

## Deskripsi Aplikasi

SIMPUS-Mini adalah aplikasi web sederhana untuk mengelola perpustakaan: data buku, anggota, serta transaksi peminjaman dan pengembalian, dengan autentikasi petugas.

**Stack:** HTML5, CSS3, JavaScript, PHP native, PostgreSQL (`PDO_PGSQL`).

## ERD Final

```mermaid
erDiagram
    buku ||--o{ peminjaman : "dipinjam dalam"
    anggota ||--o{ peminjaman : "melakukan"

    buku {
        int id PK
        varchar judul
        varchar pengarang
        int tahun
        varchar isbn
        int stok
        varchar kategori
    }

    anggota {
        int id PK
        varchar nama
        varchar no_anggota UK
        text alamat
        varchar no_hp
    }

    peminjaman {
        int id PK
        int buku_id FK
        int anggota_id FK
        date tanggal_pinjam
        date tanggal_kembali
        varchar status
    }

    users {
        int id PK
        varchar nama
        varchar username UK
        varchar password
        varchar role
    }
```

## Fitur per Role

| Fitur | Tamu (tanpa login) | Petugas (login) |
|---|---|---|
| Lihat Beranda & statistik | Ya | Ya |
| Lihat Daftar Buku | Ya | Ya |
| Tambah/Edit/Hapus Buku | Tidak | Ya |
| Kelola Anggota (CRUD) | Tidak | Ya |
| Peminjaman Baru | Tidak | Ya |
| Pengembalian | Tidak | Ya |
| Riwayat Peminjaman | Tidak | Ya |

## Instalasi & Menjalankan

1. **Clone/salin folder ini** ke server (lokal Laragon atau hosting yang mendukung PHP + PostgreSQL).
2. **Buat database & impor skema secara berurutan** (penting karena `peminjaman` mereferensikan `buku` dan `anggota`):
   ```bash
   createdb simpus_mini
   psql -d simpus_mini -f sql/01_buku_anggota.sql
   psql -d simpus_mini -f sql/02_users.sql
   psql -d simpus_mini -f sql/03_peminjaman.sql
   ```
3. **Konfigurasi koneksi:** kredensial database dibaca dari `includes/config.php` melalui environment variable (`DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, `DB_PASS`, `DB_SSLMODE`) — lihat contoh di `.env.example`. Jangan meng-commit kredensial produksi ke repository publik.
4. **Jalankan** melalui Laragon (`http://localhost/desainPemrogramanWeb/jobsheet-13/`) atau PHP built-in server (`php -S localhost:8000`).
5. Buka `index.php`, lalu daftarkan akun petugas pertama di `auth/register.php`.

## Struktur Folder

```text
jobsheet-13/
├── index.php                  Beranda (statistik real-time dari DB)
├── .env.example               Template environment variable koneksi DB
├── includes/                  config.php, koneksi.php, header.php, footer.php, auth.php, csrf.php, helpers.php
├── assets/css, assets/js      Styling & interaktivitas
├── buku/                      CRUD Buku
├── anggota/                   CRUD Anggota
├── auth/                      Register, Login, Logout
├── peminjaman/                Peminjaman, Pengembalian, Riwayat
├── sql/                       Skema database (01–03, jalankan berurutan)
└── docs/                      manual-pengguna.md
```

## Dokumen Pendukung
- [`docs/manual-pengguna.md`](docs/manual-pengguna.md) — panduan penggunaan aplikasi SIMPUS-Mini.