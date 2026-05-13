# Kontainerisasi Proyek (Laravel)

Proyek ini menggunakan Docker untuk deployment. Konfigurasi `docker-compose` ditambahkan label `traefik` supaya dapat berjalan dengan Traefik sebagai Reverse Proxy. Namun, konfigurasi disini tidak terbatas hanya digunakan pada Traefik.

## Struktur Folder Docker
- **`Dockerfile`**: Instruksi untuk membangun image aplikasi (PHP-FPM) yang sudah dioptimasi untuk kebutuhan produksi.
- **`docker/production/`**:
  - **`nginx/default.conf`**: Konfigurasi Nginx untuk menangani trafik web dan FastCGI.
  - **`db/init.sql`**: Script database yang dijalankan saat inisialisasi awal.
  - **`app/entrypoint.sh`**: Script yang dijalankan saat kontainer aplikasi dimulai.

## Penjelasan docker-compose.yml

File ini mengelola tiga layanan standar. Dalam arsitektur ini, **Nginx tetap dibutuhkan** karena Traefik (sebagai entry point utama) tidak dapat berkomunikasi langsung dengan PHP-FPM yang menggunakan protokol FastCGI. Nginx bertugas sebagai jembatan yang menerima trafik HTTP dari Traefik dan meneruskannya ke kontainer aplikasi melalui FastCGI.

### 1. Nginx (Web Server)
- **Fungsi**: Bertugas melayani file statis dan meneruskan permintaan PHP ke kontainer `app`.
- **Routing**: Konfigurasi routing (seperti domain dan SSL) didefinisikan melalui label metadata yang dapat dibaca oleh Reverse Proxy (seperti Traefik).
- **Network**: Terhubung ke network eksternal untuk akses publik dan network internal untuk komunikasi ke aplikasi.

### 2. App (PHP-FPM)
- **Image**: Menggunakan image aplikasi yang sudah di-build (lewat variabel `${DOCKER_IMAGE}`).
- **Healthcheck**: Mekanisme untuk memastikan layanan aplikasi sudah benar-benar siap menerima permintaan.

### 3. DB (MySQL)
- **Penyimpanan**: Menggunakan MySQL 8.0 dengan volume permanen agar data tetap aman meskipun kontainer dihentikan.


## Jaringan (Networks)
1. **`internal`**: Jaringan privat untuk komunikasi antar kontainer di dalam proyek ini.
2. **`traefik-public`**: Jaringan eksternal yang digunakan oleh Traefik untuk mengakses kontainer Nginx.

## Deployment
Aplikasi ini menggunakan alur CI/CD otomatis melalui **GitHub Actions** (lihat `.github/workflows/deploy.yml`).

### Alur Kerja GitHub Actions:
1. **Build**: GitHub Actions membangun Docker Image aplikasi dan mengunggahnya ke GitHub Container Registry (GHCR).
2. **Sync**: Mengirim file `docker-compose.yml` dan konfigurasi produksi lainnya ke server via SCP.
3. **Deploy**: Menjalankan perintah via SSH untuk:
   - Membuat file `.env` berdasarkan variabel rahasia (*Secrets*) GitHub.
   - Menarik (*pull*) image terbaru dari GHCR.
   - Menjalankan ulang layanan dengan `docker compose up -d`.
   - Melakukan pengecekan kesehatan (*health check*) kontainer sebelum selesai.

> [!NOTE]
> Konfigurasi deployment ini **tidak mengirimkan kode program** ke server. Kode aplikasi dibungkus dalam image Docker dan di push ke registry GitHub Container Registry (GHCR). Server hanya menarik image tersebut dari registry (GHCR).
> Anda dapat menggunakan pendekatan lain yang sesuai dengan kebiasaan dan kebutuhan.

### Deployment Manual
Jika ingin menjalankan secara manual di server, pastikan variabel di `.env` sudah sesuai, lalu jalankan:
```bash
docker compose up -d
```
