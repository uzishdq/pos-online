# SETUP & LINGKUP MVP

## 0. Asumsi Proyek & Lingkup MVP

Sebelum melangkah ke detail persyaratan, berikut adalah asumsi-asumsi proyek yang didefinisikan berdasarkan skala operasi dan target rilis MVP dalam **2 minggu**:

1. **Multi-Tenant (Per Toko):** Aplikasi mendukung banyak toko (multi-tenant) di dalam satu database (Single Database, Shared Schema). Data dipisahkan berdasarkan ID Toko (`store_id` / `tenant_id`). Setiap toko memiliki logo dan palet warna Hex sendiri yang dimuat secara dinamis di frontend tanpa rebuild bundle.
2. **Monolith Laravel + React (Inertia.js):** Frontend terintegrasi langsung dengan backend dalam bentuk monolith, menyederhanakan hosting, deployment, dan routing. Sesi web dikelola menggunakan stateful cookie/session Laravel.
3. **Konektivitas Internet:** Pada fase MVP kasir diasumsikan memiliki internet stabil. Alur sinkronisasi offline (PWA) disiapkan untuk Fase 2.
4. **Metode Pemindaian Produk:** Menggunakan scanner QR/barcode eksternal yang dihubungkan ke komputer/tablet kasir (HID emulation) atau pemindaian kamera webcam bawaan perangkat.
5. **Metode Pembayaran Non-Tunai:** QRIS Dinamis terintegrasi via Midtrans/Xendit Core API, divalidasi otomatis via webhook.
6. **Printer Kasir:** Printer thermal ESC/POS (58mm/80mm) via Bluetooth or USB Web API.

---

## Detail Teknologi & Lingkup Pengembangan

* **Backend Framework:** Laravel (terbaru)
* **Frontend Integration:** React + Inertia.js (monolith, server-side routing & rendering)
* **Database:** PostgreSQL (dengan indexing pada kolom pencarian dan foreign key)
* **Cache/Session/Queue Driver:** Redis Server
* **Queue Monitor:** Laravel Horizon (asinkronisasi pembuatan laporan, ekspor, dan email)
* **Authentication:** Laravel Sanctum (Stateful Session untuk web, bearer token untuk API mobile di masa depan)
* **CSS & Theme Engine:** Dynamic CSS Variables (membaca Hex color palette primary/secondary/accent per toko dari DB)

---

## Panduan Setup Proyek

### 1. Prasyarat Sistem
* PHP >= 8.2 & Composer
* Node.js >= 18 & npm/yarn/pnpm
* PostgreSQL 16
* Redis Server

### 2. Konfigurasi Environment Variables (`.env`)
```env
APP_NAME="POS Online Monolith"
APP_ENV=local
APP_KEY=base64:xxxx
APP_DEBUG=true
APP_URL=http://localhost:8000

# Database
DB_CONNECTION=pgsql
DB_HOST=127.0.0.1
DB_PORT=5432
DB_DATABASE=pos_online_monolith
DB_USERNAME=postgres
DB_PASSWORD=secret

# Redis Caching & Queue
REDIS_HOST=127.0.0.1
REDIS_PASSWORD=null
REDIS_PORT=6379

CACHE_DRIVER=redis
SESSION_DRIVER=redis
QUEUE_CONNECTION=redis

# Laravel Sanctum Auth
SANCTUM_STATEFUL_DOMAINS=localhost:8000

# Payment Gateway (Midtrans / Xendit)
MIDTRANS_MERCHANT_ID=your_midtrans_merchant_id
MIDTRANS_CLIENT_KEY=your_midtrans_client_key
MIDTRANS_SERVER_KEY=your_midtrans_server_key
MIDTRANS_IS_PRODUCTION=false
```

### 3. Cara Menjalankan Aplikasi Monolith (Development)

#### Sisi Backend & Database:
```bash
# 1. Install dependencies PHP
composer install

# 2. Copy file environment
cp .env.example .env

# 3. Generate secure key
php artisan key:generate

# 4. Buat database PostgreSQL di server lokal, lalu jalankan migrasi & seeder
php artisan migrate --seed

# 5. Jalankan local PHP development server
php artisan serve

# 6. Jalankan Horizon Queue worker (di tab terminal terpisah)
php artisan horizon
```

#### Sisi Frontend (Inertia / Vite):
```bash
# 1. Install dependencies Node.js
npm install

# 2. Jalankan Vite development server (untuk asset compile & hot reloading)
npm run dev
```

Aplikasi dapat diakses di browser melalui alamat: `http://localhost:8000` (atau port yang diberikan Laravel serve).
