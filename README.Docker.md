# 🐳 Sodakoh Pohon — Docker Setup

Panduan menjalankan proyek Sodakoh Pohon dengan Docker.
Dengan Docker, semua anggota tim bisa menjalankan proyek yang **identik** — tidak peduli pakai macOS, Windows, atau Linux.

---

## Prerequisites

1. Install **[Docker Desktop](https://www.docker.com/products/docker-desktop/)**
   - macOS: Download & install dari website
   - Windows: Download & install, pastikan WSL 2 aktif

2. Pastikan Docker Desktop sudah **running** (ikon Docker di taskbar/menubar)

---

## 🚀 Quick Start

```bash
# 1. Buka terminal, masuk ke folder project
cd /path/to/sodakohpohon

# 2. Jalankan semua container (pertama kali akan download image & build)
docker compose up -d

# 3. Tunggu ~30 detik, lalu buka browser:
```

| Service     | URL                          | Keterangan              |
|-------------|------------------------------|-------------------------|
| Web App     | http://localhost:8080         | Halaman utama           |
| phpMyAdmin  | http://localhost:8888         | Kelola database         |

**Login phpMyAdmin:** user `root`, password `sodakoh123`

---

## 📋 Perintah Umum

```bash
# Jalankan containers (background)
docker compose up -d

# Lihat status containers
docker compose ps

# Lihat log real-time
docker compose logs -f app

# Stop semua containers
docker compose down

# Stop & hapus semua data (reset database)
docker compose down -v

# Rebuild setelah ubah Dockerfile
docker compose up -d --build
```

---

## 📁 Struktur Docker

```
sodakohpohon/
├── Dockerfile              # Konfigurasi PHP + Apache
├── docker-compose.yml      # Definisi semua services
├── .dockerignore           # File yang di-exclude dari build
├── docker/
│   └── init.sql            # SQL auto-import saat pertama kali
└── ... (source code)
```

---

## ⚙️ Konfigurasi

Konfigurasi database & URL otomatis dibaca dari environment variable Docker.
**Tidak perlu ubah `koneksi.php`** — file tersebut sudah support kedua mode:

| Setting    | Docker (auto)         | XAMPP (fallback)            |
|------------|-----------------------|-----------------------------|
| DB_HOST    | `db`                  | `localhost`                 |
| DB_USER    | `root`                | `root`                     |
| DB_PASS    | `sodakoh123`          | *(kosong)*                  |
| DB_NAME    | `sodakoh_pohon`       | `sodakoh_pohon`             |
| BASE_URL   | `http://localhost:8080` | `http://localhost/sodakohpohon` |

---

## 🔧 Troubleshooting

### Port sudah dipakai
Jika port 8080 atau 8888 sudah dipakai, ubah di `docker-compose.yml`:
```yaml
ports:
  - "9090:80"   # ganti 8080 ke 9090
```

### Database tidak ter-import
Database hanya auto-import **saat pertama kali**. Untuk reset:
```bash
docker compose down -v
docker compose up -d
```

### Permission error pada uploads
```bash
docker compose exec app chown -R www-data:www-data /var/www/html/uploads
docker compose exec app chmod -R 775 /var/www/html/uploads
```

### Container tidak mau start
```bash
docker compose logs app   # cek error PHP/Apache
docker compose logs db    # cek error MySQL
```
