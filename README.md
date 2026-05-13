# VPS Ops Template
Repository ini merupakan template untuk deployment multi-aplikasi menggunakan Docker dan Traefik di VPS. Deployment aplikasi dapat dilakukan menggunakan tools seperti GitHub Actions untuk otomatisasi atau secara manual. Semua aplikasi tersimpan di folder `projects`, sehingga untuk menambah aplikasi baru cukup menambahkan folder baru di `projects` dan mengikuti struktur yang sudah ada.

## Struktur Folder
```text
traefik-ops/
├── admin/
│   ├── .env.example
│   └── docker-compose.yml
├── projects/
│   ├── another-app.com/
│   └── my-app.com/
├── traefik/
│   ├── .env.example
│   ├── certs/
│   ├── docker-compose.yml
│   ├── dynamic.yml
│   └── traefik.yml
└── README.md
```

### (1) Traefik
Folder ini berisi konfigurasi utama Traefik sebagai Reverse Proxy:
- **`traefik.yml`**: Konfigurasi statis (Entrypoints port 80/443, Providers, dan Certificate Resolvers).
- **`dynamic.yml`**: Konfigurasi dinamis untuk mendefinisikan Middleware
- **`docker-compose.yml`**: File deployment Traefik. Dashboard Traefik dikonfigurasi melalui `labels` di sini agar dapat menggunakan variabel dari `.env`.
- **`certs/`**: Folder tempat penyimpanan sertifikat SSL (ACME) yang di-generate otomatis.

#### SSL Provider
Template ini mendukung dua jenis penyedia SSL otomatis:
1. **Cloudflare (DNS-01 Challenge)**: Digunakan jika domain menggunakan Nameserver Cloudflare. Memerlukan `CF_DNS_API_TOKEN` dan mendukung pembuatan sertifikat **Wildcard SSL** (`*.domain.com`).
2. **Let's Encrypt (HTTP-01 Challenge)**: Digunakan jika domain tidak menggunakan Nameserver Cloudflare. Tidak mendukung wildcard SSL (hanya domain atau sub domain spesifik).

#### Penjelasan .env Traefik
Variabel berikut diperlukan agar Traefik dapat berjalan dengan fitur SSL otomatis:
- **`CF_DNS_API_TOKEN`**: API Token Cloudflare dengan izin *DNS Edit* untuk verifikasi domain.
- **`ACME_EMAIL`**: Email untuk notifikasi dan pendaftaran sertifikat SSL (Let's Encrypt).
- **`TRAEFIK_DASHBOARD_HOST`**: Hostname untuk mengakses dashboard Traefik.

### (2) Admin App
Folder ini berisi aplikasi manajemen infrastruktur dan database yang bersifat internal:
- **Uptime Kuma**: Monitoring status dan uptime server/aplikasi.
- **pgAdmin & phpMyAdmin**: Alat manajemen database PostgreSQL dan MySQL.
- **MinIO**: Object storage (S3 Compatible) untuk penyimpanan file.

#### PgAdmin dan PHPMyAdmin
Service-service tersebut terisolasi dan tidak terhubung ke network aplikasi. Supaya PgAdmin/PHPMyAdmin dapat mengakses (mengelola) database aplikasi, tambahkan network `[allowed-app-networks]` ke `docker-compose.yml` pada service PgAdmin dan PHPMyAdmin.

### (3) Projects
Folder ini digunakan untuk menampung semua aplikasi (proyek) yang akan di-deploy. Setiap aplikasi harus memiliki sub-folder sendiri agar tetap rapi dan terisolasi.

**Struktur Proyek:**
- **`docker-compose.yml`**: Berisi definisi layanan (misal: Web Server, App Service, Database).
- **`.env`**: Variabel lingkungan (Host/Domain, Nama Image, Database, dll).
- **`docker/`**: (Opsional) Tempat menyimpan file konfigurasi khusus seperti `nginx.conf` atau init database.

#### Variabel Wajib
Pastikan file `.env` berisi variabel-variabel berikut agar aplikasi dapat berjalan dengan benar:
- **`DOCKER_IMAGE`**: Tag image Docker aplikasi yang akan digunakan.
- **`APP_DOMAIN`**: Nama domain yang digunakan Traefik untuk routing ke aplikasi (misal: `myapp.com`).

#### Deployment Aplikasi
Deployment aplikasi dapat dilakukan dengan berbagai cara, template ini tidak mengatur deployment aplikasi. Letak folder aplikasi pun tidak harus di `projects`.
- **Manual**: Masuk ke server via SSH, lalu jalankan `docker-compose up -d` di dalam folder proyek.
- **CI/CD**: Menggunakan GitHub Actions, GitLab CI, atau Jenkins untuk otomatisasi deployment setiap kali ada perubahan kode.
- **Script Otomasi**: Menggunakan shell script atau tools seperti Ansible.

**Hal Terpenting:**
Apapun metode deployment yang digunakan, pastikan file `docker-compose.yml` aplikasi:
1. Memiliki **labels** Traefik yang benar (terutama `rule=Host(...)`, `entrypoints`, dan `certresolver`).
2. Terhubung ke network **`traefik-public`** agar Traefik dapat mengenali dan mengarahkan trafik ke aplikasi tersebut.

## Umum

### Firewall
Sangat disarankan untuk hanya membuka port 80/443 (HTTP/HTTPS) pada firewall VPS. Traefik akan menangkap semua trafik yang masuk melalui port tersebut, kemudian secara otomatis melakukan routing ke aplikasi yang sesuai berdasarkan hostname yang didefinisikan pada labels `docker-compose.yml` masing-masing aplikasi.

### SSL Certificate Resolver
Setiap aplikasi dapat memilih metode pembuatan sertifikat SSL otomatis dengan mengaktifkan label `certresolver` yang sesuai pada file `docker-compose.yml`:

- **`certresolver=cloudflare`**: Gunakan ini jika domain menggunakan Nameserver Cloudflare. Pastikan `CF_DNS_API_TOKEN` sudah terisi di `.env` Traefik.
- **`certresolver=letsencrypt`**: Gunakan ini jika domain tidak menggunakan Cloudflare.

**Cara Mengaktifkan:**
Buka file `docker-compose.yml` aplikasi Anda, cari bagian `labels`, lalu hapus tanda pagar (`#`) pada baris resolver yang ingin digunakan. Pastikan hanya ada satu resolver yang aktif untuk satu router.

### Network
Template ini menggunakan konsep "internal network" untuk komunikasi antar service aplikasi (misal: Web Server ke Database). Semua service yang terhubung ke network ini akan terisolasi dari luar dan tidak dapat diakses langsung via internet.

Supaya tools monitoring dan database (PgAdmin, phpMyAdmin, Uptime Kuma, dll) dapat mengakses database aplikasi, tambahkan network `[allowed-app-networks]` ke dalam konfigurasi `networks` pada file `docker-compose.yml` masing-masing aplikasi. Contoh:
```yaml
networks:
  internal:
    name: [app-name]-internal
  [allowed-app-networks]:
    external: true
```

## Contoh Aplikasi
Buka branch `example-laravel-10` untuk melihat contoh konfigurasi aplikasi yang sudah terintegrasi dengan template ini. Baca README.md di branch tersebut untuk detail selengkapnya.