# Tulis Menfess

Tulis Menfess adalah aplikasi "Confession Wall" sederhana yang memungkinkan pengguna untuk mengirim pesan anonim (menfess) yang kemudian ditampilkan di halaman utama.

## 🚀 Fitur

- **Kirim Menfess**: Pengguna dapat mengirim pesan dengan nama pengirim (opsional/samaran) dan isi pesan.
- **Pilihan Warna**: Menfess memiliki variasi warna background (disimpan di database).
- **Interaksi**: Mendukung fitur *likes* dan *dislikes* (berdasarkan skema database).
- **Desain Responsif**: Menggunakan EJS untuk templating dan CSS untuk styling.
- **Containerized**: Siap dijalankan menggunakan Docker dan Docker Compose dengan Nginx sebagai reverse proxy.

## 🛠️ Teknologi yang Digunakan

- **Backend**: Node.js, Express.js
- **Frontend**: EJS (Embedded JavaScript)
- **Database**: MySQL
- **Proxy**: Nginx
- **Containerization**: Docker, Docker Compose

## 📂 Struktur Project

```
├── app/                 # Application source code
│   ├── config/          # Database configuration
│   ├── routes/          # Express routes
│   ├── views/           # EJS templates
│   ├── app.js           # Entry point
│   ├── Dockerfile       # Docker configuration for Node.js app
│   └── package.json     # Node.js dependencies
├── database/            # Database initialization
│   └── init.sql         # SQL script to create table & dummy data
├── nginx/               # Nginx configuration
├── docker-compose.yml   # Docker Compose configuration
└── .env.example         # Example environment variables
```

## ⚙️ Cara Menjalankan

Ikuti langkah-langkah berikut untuk menjalankan aplikasi di komputer lokal Anda menggunakan Docker.

### Prasyarat

- [Docker](https://www.docker.com/products/docker-desktop) & Docker Compose terinstall.

### Langkah Instalasi

1. **Clone repository ini**
   ```bash
   git clone <repository-url>
   cd tulis-menfess-A3
   ```

2. **Konfigurasi Environment Variable**
   Salin file `.env.example` ke `.env` dan sesuaikan nilainya (jika perlu).
   ```bash
   cp .env.example .env
   ```
   Pastikan variabel di `.env` sesuai dengan konfigurasi yang diinginkan. Contoh isi `.env`:
   ```ini
   DB_HOST=db_service
   DB_USER=user
   DB_PASS=password
   DB_NAME=menfess_db
   APP_PORT=3000
   GROUP_NAME=kelompok_a3
   ```

3. **Jalankan Aplikasi dengan Docker Compose**
   ```bash
   docker-compose up -d --build
   ```
   Perintah ini akan:
   - Membangun image untuk aplikasi Node.js.
   - Menarik image MySQL dan Nginx.
   - Menjalankan container untuk Database, App, dan Nginx.

4. **Akses Aplikasi**
   Buka browser dan kunjungi:
   ```
   http://localhost:3000
   ```
   *(Port tergantung konfigurasi di docker-compose dan .env, defaultnya server app expose di 3000 dan nginx mapping ke port tersebut)*.

## 🗄️ Skema Database

Tabel `menfess` dibuat secara otomatis saat inisialisasi dengan struktur:
- `id`: Primary Key
- `sender`: Nama pengirim
- `content`: Isi pesan
- `color`: Warna background card
- `created_at`: Waktu pembuatan
- `likes` & `dislikes`: Counter interaksi

## 📝 Lisensi

Project ini dilisensikan di bawah [MIT License](LICENSE).
