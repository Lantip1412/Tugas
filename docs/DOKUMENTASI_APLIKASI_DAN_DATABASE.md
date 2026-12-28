# Dokumentasi Aplikasi & Database — Aplikasi Kivy Manajemen Pelanggan

Dokumen ini menyediakan skema database MySQL yang dibutuhkan aplikasi, peta navigasi layar Kivy, serta catatan perbaikan teknis untuk pengembangan lanjutan.

## 1. Skema Database MySQL (`tugas`)

Jalankan kueri SQL berikut pada server MySQL/MariaDB lokal Anda sebelum menjalankan `main.py`:

```sql
CREATE DATABASE IF NOT EXISTS tugas
  CHARACTER SET utf8mb4
  COLLATE utf8mb4_unicode_ci;

USE tugas;

CREATE TABLE IF NOT EXISTS users (
  id INT AUTO_INCREMENT PRIMARY KEY,
  username VARCHAR(100) NOT NULL UNIQUE,
  password VARCHAR(255) NOT NULL,
  role ENUM('Admin', 'Customer') NOT NULL DEFAULT 'Customer',
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE IF NOT EXISTS customers (
  id INT AUTO_INCREMENT PRIMARY KEY,
  Nama VARCHAR(150) NOT NULL,
  Username VARCHAR(100) NOT NULL,
  Tgl_Lahir DATE NOT NULL,
  Email VARCHAR(150) NOT NULL,
  Gender ENUM('Laki-laki', 'Perempuan') NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

## 2. Arsitektur Layar (`ScreenManager`)

Aplikasi `MyApp` mengelola 5 kelas `Screen`:

| Nama Layar (`name`) | Kelas Python | Fungsi |
| :--- | :--- | :--- |
| `login` | `Login` | Halaman awal autentikasi pengguna (`users`). |
| `register` | `Register` | Pendaftaran akun baru dengan pilihan peran `Admin` / `Customer`. |
| `menu` | `MenuScreen` | Dashboard navigasi utama untuk peran `Admin`. |
| `view_data` | `ViewDataScreen` | Menampilkan isi tabel `customers` secara otomatis pada `on_pre_enter`. |
| `daftar_customer` | `DaftarCustomerScreen` | Formulir input data pelanggan baru ke tabel `customers`. |

### Alur Navigasi

```text
Login ──(Daftar)──► Register ──(Sukses / Kembali)──► Login
  │
  └──(Login Admin)──► MenuScreen ──┬──► ViewDataScreen (tabel customers)
                                   └──► DaftarCustomerScreen (form input)
```

## 3. Catatan Teknis & Rekomendasi Pengembangan

1. **Duplikasi File:** `main.py` dan `Tugas.py` saat ini memiliki isi yang identik. Ke depannya, disarankan menetapkan `main.py` sebagai satu-satunya *entry point* dan memisahkan layar serta konfigurasi database ke modul tersendiri (`db.py`, `screens/`).
2. **Keamanan Password:** Saat ini password disimpan dan dibandingkan dalam bentuk teks biasa (*plaintext*). Untuk penggunaan nyata, gunakan *password hashing* seperti `bcrypt` atau `argon2`.
3. **Layar Role `Customer`:** Pada `Login.login_user()`, pengguna non-Admin diarahkan ke layar `'view_customer'`, namun registrasi layar tersebut di `MyApp.build()` masih dikomentari (`# sm.add_widget(ViewDataScreen(name='view_customer'))`). Aktifkan atau tambahkan layar khusus customer jika peran tersebut akan digunakan.
4. **Konfigurasi Kredensial Database:** Pindahkan `host`, `user`, `password`, dan `database` ke variabel lingkungan (`.env`) dan gunakan `try...finally` saat menutup koneksi database.
