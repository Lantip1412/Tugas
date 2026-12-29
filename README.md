# Aplikasi Desktop Manajemen Pelanggan (Python Kivy & MySQL)

Aplikasi desktop GUI lintas platform berbasis **Python**, **Kivy**, dan **MySQL** untuk autentikasi pengguna multi-peran (*Admin* & *Customer*) serta pencatatan dan penayangan data pelanggan.

## Fitur Utama

- **Registrasi Akun (`Register`):** Pendaftaran akun baru dengan pemilihan peran (`Admin` atau `Customer`) yang disimpan ke tabel `users`.
- **Login Multi-Role (`Login`):** Verifikasi kredensial terhadap database MySQL dengan navigasi layar berdasarkan peran.
- **Menu Utama (`MenuScreen`):** Pusat navigasi untuk melihat daftar pelanggan, mendaftarkan pelanggan baru, atau kembali ke halaman login.
- **Tampilan Tabel Pelanggan (`ViewDataScreen`):** Menampilkan data seluruh pelanggan (No, Nama, Username, Tanggal Lahir, Email, Gender) secara dinamis dari tabel `customers` dalam `GridLayout`.
- **Formulir Pendaftaran Pelanggan (`DaftarCustomerScreen`):** Input biodata pelanggan lengkap dengan validasi field kosong dan notifikasi `Popup`.

## Struktur Repositori

```text
.
├── main.py                                    # Entry point utama aplikasi Kivy
├── Tugas.py                                   # Salinan kode aplikasi (identik dengan main.py)
├── requirements.txt                           # Daftar dependensi Python
├── README.md                                  # Ringkasan proyek dan panduan instalasi
├── .gitignore                                 # Pengecualian file cache/venv Python
└── docs/
    └── DOKUMENTASI_APLIKASI_DAN_DATABASE.md   # Diagram alur layar, skema SQL MySQL, & catatan teknis
```

## Prasyarat

- **Python 3.9+**
- **MySQL / MariaDB Server** (misalnya melalui XAMPP, Laragon, atau MySQL Community Server)

## Cara Instalasi & Menjalankan

1. **Kloning repositori & buat *virtual environment*:**
   ```bash
   git clone https://github.com/Lantip1412/aplikasi-manajemen-pelanggan-kivy.git
   cd aplikasi-manajemen-pelanggan-kivy
   python -m venv .venv
   # Windows PowerShell:
   .venv\Scripts\Activate.ps1
   # Linux/macOS:
   # source .venv/bin/activate
   ```
2. **Pasang dependensi:**
   ```bash
   pip install -r requirements.txt
   ```
3. **Siapkan database MySQL:**
   - Buat database bernama `tugas` beserta tabel `users` dan `customers` menggunakan skema SQL yang tersedia di [`docs/DOKUMENTASI_APLIKASI_DAN_DATABASE.md`](docs/DOKUMENTASI_APLIKASI_DAN_DATABASE.md).
   - Sesuaikan kredensial koneksi (`host`, `user`, `password`, `database`) pada kode lokal Anda (disarankan memindahkannya ke variabel lingkungan / `.env`).
4. **Jalankan aplikasi:**
   ```bash
   python main.py
   ```

## Dokumentasi Lengkap

Detail skema database MySQL (`CREATE DATABASE` & `CREATE TABLE`), alur navigasi `ScreenManager`, serta catatan perbaikan teknis tersedia di [`docs/DOKUMENTASI_APLIKASI_DAN_DATABASE.md`](docs/DOKUMENTASI_APLIKASI_DAN_DATABASE.md).
