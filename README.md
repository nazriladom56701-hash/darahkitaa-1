<div align="center">

# 🩸 DarahKitaa

**Sistem Informasi Manajemen Donor Darah berbasis Web — panel admin untuk PMI dan lembaga donor darah.**

**Bahasa Indonesia** · [English](README.en.md)

[![Laravel](https://img.shields.io/badge/Laravel-12-FF2D20?style=for-the-badge&logo=laravel&logoColor=white)](https://laravel.com)
[![Vue.js](https://img.shields.io/badge/Vue-3-42b883?style=for-the-badge&logo=vue.js&logoColor=white)](https://vuejs.org)
[![License: MIT](https://img.shields.io/badge/license-MIT-e8603c?style=for-the-badge)](LICENSE)

![PHP](https://img.shields.io/badge/PHP-8.3+-777BB4?logo=php&logoColor=white)
![Inertia.js](https://img.shields.io/badge/Inertia.js-v3-9553E9?logo=inertia&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind-v4-06B6D4?logo=tailwindcss&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-6-646CFF?logo=vite&logoColor=white)
![SQLite](https://img.shields.io/badge/database-SQLite-003B57?logo=sqlite&logoColor=white)
![Tests](https://img.shields.io/badge/tests-47%20passed-brightgreen?logo=checkmarx&logoColor=white)

</div>

## Gambaran Umum

DarahKitaa adalah panel admin berbasis web untuk mengelola seluruh alur donor darah — mulai dari pendaftaran donor, jadwal kegiatan, stok darah per golongan, hingga permintaan darah dari rumah sakit. Aplikasi ini dirancang sebagai **back-office only** untuk petugas PMI dan admin, sementara aplikasi mobile untuk pendonor umum sedang dalam pengembangan.

| | |
|---|---|
| **Data Donor** | Profil lengkap, riwayat donasi, dan verifikasi akun donor |
| **Jadwal Donor** | Manajemen event, kuota peserta, dan absensi kehadiran |
| **Stok Darah** | Pantauan stok per golongan (A/B/AB/O × ±) dan komponen (WB/PRC/TC/FFP) |
| **Permintaan RS** | Permintaan darah dari rumah sakit dengan persetujuan / penolakan admin |
| **Laporan & Notifikasi** | Ekspor CSV, cetak laporan resmi, dan broadcast pengingat WhatsApp |
| **Dashboard** | Ringkasan stok, alert darurat, dan flowchart alur sistem |

## Alur Sistem

```
Login admin
    │
    ▼
Dashboard (Ringkasan stok & aktivitas)
    │
    ├── Data Donor ──────▶ Verifikasi
    │   (Profil, riwayat)
    │
    ├── Jadwal Donor ─────▶ Absensi donor
    │   (Event, kuota)
    │
    ├── Stok Darah ───────▶ Update stok
    │   (Per golongan)
    │
    └── Permintaan RS ────▶ Setujui / Tolak
        (Rumah sakit)
            │
            ▼
    Laporan dan Notifikasi
    (Ekspor data, kirim pengingat)
```

## Fitur Utama

### 🏠 Dashboard

- Ringkasan stok darah untuk 8 golongan darah secara real-time
- Alert darurat otomatis jika stok di bawah batas minimum
- Diagram flowchart alur sistem interaktif

### 👤 Manajemen Data Donor

- CRUD profil donor lengkap (nama, NIK, golongan darah, kontak)
- Riwayat donasi per donor dengan timeline
- **Verifikasi** status donor oleh admin (pending → verified)

### 📅 Jadwal Donor (Event)

- Buat dan kelola event donor darah dengan kuota peserta
- Daftar peserta per event
- **Absensi** kehadiran donor — stok otomatis bertambah saat diproses

### 🩸 Stok Darah

- Pantauan stok per golongan: A+, A−, B+, B−, AB+, AB−, O+, O−
- Per komponen: Whole Blood, Packed Red Cells, Thrombocyte Concentrate, Fresh Frozen Plasma
- Riwayat mutasi stok (masuk / keluar / penyesuaian)
- **Update stok** manual oleh admin

### 🏥 Permintaan Rumah Sakit

- Formulir permintaan darah dari rumah sakit
- Review dan **Setujui / Tolak** permintaan
- Stok otomatis berkurang saat permintaan disetujui

### 📊 Laporan & Notifikasi

- Ekspor data ke **CSV**
- Cetak **laporan resmi** dalam format siap tanda tangan
- Broadcast **notifikasi WhatsApp** pengingat donor ke daftar kontak

## Tech Stack

| Area | Teknologi |
|---|---|
| Back-end | [Laravel 12](https://laravel.com), PHP 8.3+, Laravel Fortify (auth) |
| Front-end | [Vue 3](https://vuejs.org) (Composition API), [Inertia.js v3](https://inertiajs.com), TypeScript |
| Styling | [Tailwind CSS v4](https://tailwindcss.com), [Reka UI](https://reka-ui.com), [Lucide Icons](https://lucide.dev) |
| Build | [Vite Plus 1.4](https://github.com/vitejs/vite), Wayfinder (type-safe routing) |
| Database | SQLite (lokal), siap migrasi ke [Aiven](https://aiven.io) (cloud) |
| Testing | [PestPHP 4](https://pestphp.com) — 47 test, semua passed ✅ |

## Instalasi & Menjalankan Lokal

**Prasyarat:** PHP 8.3+, Composer, Node.js 18+, NPM

```bash
# 1. Clone repositori
git clone https://github.com/[username]/darahkitaa.git
cd darahkitaa

# 2. Install dependensi PHP & JS
composer install
npm install

# 3. Salin file environment
cp .env.example .env
php artisan key:generate

# 4. Jalankan migrasi & seeder (data demo)
php artisan migrate --seed

# 5. Build aset frontend
npm run build

# 6. Jalankan server lokal
php artisan serve
```

Buka di browser: **http://localhost:8000**

| Perintah | Fungsi |
|---|---|
| `php artisan serve` | Jalankan server development |
| `npm run dev` | Hot-reload Vite untuk pengembangan frontend |
| `npm run build` | Build aset untuk produksi |
| `php artisan migrate --seed` | Jalankan migrasi & isi data demo |
| `php artisan test` | Jalankan seluruh test suite |

## Akun Demo

Setelah menjalankan `php artisan migrate --seed`, akun berikut tersedia:

| Role | Email | Password |
|---|---|---|
| Admin | `admin@darahkita.id` | `password` |
| Petugas | `petugas@darahkita.id` | `password` |

## Struktur Proyek

```
app/
  Http/Controllers/     DashboardController, DonorController, DonorEventController,
                        BloodStockController, HospitalRequestController, ReportNotificationController
  Models/               Donor, DonorHistory, DonorEvent, EventAttendance,
                        BloodStock, BloodBag, BloodStockMutation,
                        HospitalRequest, ReminderNotification
database/
  migrations/           Semua tabel sistem donor darah
  seeders/              Data demo realistik (8 donor, stok, event, permintaan)
resources/js/
  pages/
    Dashboard.vue       Halaman dashboard utama
    donors/Index.vue    Manajemen data donor
    events/Index.vue    Jadwal & event donor
    events/Show.vue     Detail event & absensi
    stocks/Index.vue    Manajemen stok darah
    requests/Index.vue  Permintaan rumah sakit
    reports/Index.vue   Laporan & notifikasi
    Welcome.vue         Landing page
    auth/Login.vue      Halaman login
  components/
    AppSidebar.vue      Navigasi sidebar utama
routes/
  web.php               69 route dalam 6 grup modul
tests/Feature/
  DarahKitaaFlowTest.php  47 test pengujian alur sistem
```

## Rencana Pengembangan

- [ ] **Aplikasi Mobile (Android Studio)** — aplikasi untuk pendonor umum, terhubung langsung ke database
- [ ] **Migrasi Database ke Aiven** — cloud database untuk deployment produksi
- [ ] **Notifikasi Push** — integrasi Firebase Cloud Messaging untuk mobile app
- [ ] **Autentikasi JWT** — API untuk komunikasi antara web admin dan mobile app
- [ ] **Dashboard Analytics** — grafik tren donasi bulanan dan tahunan
- [ ] **Multi-cabang** — dukungan untuk beberapa cabang PMI dalam satu sistem

## Lisensi

Dirilis di bawah [MIT License](LICENSE).

## Pembuat

Dibuat sebagai proyek akhir mata kuliah Pemrograman Web.

| | |
|---|---|
| **Nama** | M. Nazril A'dom Hasan |
| **NIM** | 2321400080 |
| **Program Studi** | Teknik Informatika |
| **Universitas** | Universitas Nurul Jadid |
| **Tahun** | 2026 |
