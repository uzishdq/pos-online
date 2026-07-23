# OVERVIEW PROYEK

## 1. Ringkasan Eksekutif

### 1.1 Masalah yang Diselesaikan
Banyak toko retail, minimarket, dan koperasi dengan skala kecil hingga menengah (1-3 cabang) menghadapi masalah-masalah berikut:
* **Selisih Kas:** Pencatatan transaksi manual atau semi-digital yang rentan manipulasi, menyebabkan ketidakcocokan uang fisik dengan data penjualan di akhir shift kasir.
* **Kebocoran Inventori:** Tidak adanya pencatatan stok real-time yang terintegrasi langsung dengan penjualan, mempersulit pelacakan penyusutan barang (shrinkage) dan stock opname.
* **Keterlambatan Pelaporan:** Owner kesulitan memantau performa penjualan antar cabang secara konsolidasi tanpa harus mengunjungi lokasi fisik atau meminta laporan manual lewat chat.
* **Kompleksitas Aplikasi & Keterbatasan Pengguna:** Aplikasi kasir modern sering kali terlalu rumit bagi kasir/petugas toko senior (usia 30+ tahun) karena UI yang berjejal, font kecil, alur transaksi panjang, dan pesan error teknis yang membingungkan.

### 1.2 Tujuan Bisnis
* Menyediakan platform Point of Sale (POS) berbasis monolith Laravel + React (Inertia.js) yang responsif, berkinerja tinggi, aman, dan sangat mudah digunakan.
* Mengurangi waktu rekonsiliasi kasir harian dari rata-rata 30 menit menjadi **kurang dari 5 menit**.
* Memberikan laporan analitik penjualan real-time untuk mempermudah pengambilan keputusan inventori dan promo.
* Mendukung pengelolaan multi-tenant/toko yang dinamis, di mana logo dan palet warna (Hex CSS) dapat diubah langsung dari dashboard admin.
* Meluncurkan produk versi MVP (Minimum Viable Product) yang siap pakai dan aman dalam waktu **2 minggu**.

### 1.3 Target Pengguna
1. **Owner (Pemilik Bisnis):** Memantau profitabilitas, arus kas, audit trail, laporan konsolidasi seluruh cabang, serta mengelola konfigurasi global sistem.
2. **Admin Toko:** Mengelola data master produk, kategori, harga jual, promo, serta melakukan otorisasi khusus (seperti void transaksi atau diskon manual).
3. **Staf Kasir (Target Khusus: Usia 30+ Tahun):** 
   * Melakukan pencatatan transaksi penjualan secara cepat, memindai produk, memproses pembayaran tunai/QRIS, membuka dan menutup shift.
   * **Pedoman UI/UX:** Desain interface harus sangat sederhana, tombol berukuran besar, alur kerja dengan langkah minimal, pesan error/feedback jelas dan mudah dipahami tanpa menggunakan jargon teknis.
4. **Staf Gudang / Inventory:** Mengelola stok masuk (purchasing), stok keluar, transfer barang antar cabang, dan melakukan stock opname (penyesuaian stok).

---

## 2. Latar Belakang & Tujuan

### 2.1 Kondisi Saat Ini vs Kondisi yang Diinginkan

| Aspek | Kondisi Saat Ini (As-Is) | Kondisi yang Diinginkan (To-Be) |
| --- | --- | --- |
| **Pencatatan Penjualan** | Ditulis tangan atau menggunakan aplikasi offline lokal terpisah di tiap toko. Rawan data hilang akibat kerusakan hardware lokal. | Tersentralisasi di database PostgreSQL cloud dengan monolith Laravel + React (Inertia.js) yang cepat dan andal. |
| **Manajemen Stok** | Stok dihitung manual akhir bulan. Sering terjadi barang kosong di rak sementara di catatan masih ada. | Stok terpotong otomatis secara real-time setiap kali transaksi kasir berhasil (dengan validasi race condition di DB). |
| **Pembayaran QRIS** | Menggunakan QRIS statis cetak. Kasir harus memverifikasi pembayaran secara visual lewat mutasi rekening owner. Lambat dan rawan fraud bukti transfer palsu. | QRIS dinamis di-generate langsung di layar kasir/tablet. Status pembayaran diverifikasi otomatis oleh backend via webhook payment gateway. |
| **Konsolidasi Laporan** | Laporan cabang dikirim via Excel setiap akhir minggu. Data lambat dianalisis. | Laporan konsolidasi otomatis lintas cabang, dapat diekspor ke Excel (PhpSpreadsheet) atau PDF (dompdf) secara real-time. |
| **Multi-Toko (Tenant)** | Setiap toko harus dideploy secara terpisah jika ingin branding sendiri. | Multi-tenant dinamis: warna primer/sekunder/aksen dan logo toko dimuat dinamis dari database dan di-inject sebagai CSS variables. |

### 2.2 Metrik Keberhasilan (KPI)
* **Response Time API Transaksi:** `< 300ms` untuk endpoint checkout kasir pada beban normal.
* **Uptime Sistem:** `> 99.9%` untuk kelancaran transaksi operasional.
* **Keamanan Transaksi:** `0%` tingkat keberhasilan double-payment atau double-charge melalui penerapan idempotency token.
* **Kecepatan Adopsi:** Kasir senior (30+ tahun) dapat mempelajari sistem dan melakukan transaksi pertamanya dalam waktu `< 15 menit` pelatihan.
* **Akurasi Stok:** Selisih stok fisik vs sistem mendekati `0%` berkat pencatatan log kartu stok yang komprehensif.

---

## 3. Target Pengguna & Peran (Roles)

Sistem menggunakan **Dynamic Role-Based Access Control (RBAC)** di mana *roles*, *modules*, dan *permissions* disimpan di database. Hak akses dibaca secara dinamis via middleware dengan format `permission:slug,can_action`.

### 3.1 Matriks Permission RBAC (Dinamis di DB)

Keterangan Aksi: 
* **create** = Membuat data baru
* **read** = Melihat data
* **update** = Mengubah data
* **delete** = Menghapus data
* **approve/special** = Otorisasi khusus / menyetujui transaksi (void/diskon manual)

| Modul / Fitur (Slug) | Owner | Admin | Kasir | Gudang |
| --- | :---: | :---: | :---: | :---: |
| **auth-user** | read, create, update, delete | read, create, update | X | X |
| **shift** | read | read | read, create, update | X |
| **transaction**| read, create, update | read, create, update | read, create | X |
| **void-transaction** | read, update | read, update (PIN) | approve (PIN supervisor) | X |
| **manual-discount**| read, update | read, update (PIN) | approve (PIN supervisor) | X |
| **product** | read, create, update, delete | read, create, update | read | read, create, update |
| **price-tax** | read, create, update | read, create, update | read | X |
| **stock-opname** | read, create, update | read, create, update | X | read, create, update |
| **stock-transfer** | read, create, update | read, create, update | X | read, create, update |
| **branch-report** | read | read (Cabang Sendiri) | read (Hanya Shift Sendiri) | X |
| **consolidated-report** | read, create | X | X | X |
| **activity-log** | read | X | X | X |
| **settings**| read, update | read, update | X | X |

---

## 7. Arsitektur Sistem (High-Level Monolith)

Berikut adalah diagram arsitektur monolith dari aplikasi **POS_ONLINE**:

```mermaid
graph TD
    %% Client & Monolith Integration
    subgraph Browser_Client [Browser Client - Kasir/Owner]
        ReactInertia[React + Inertia.js Frontend]
        CSSVars[Dinamis CSS variables: Logo & Palette Toko]
        Scanner[Scanner Barcode HID]
    end

    %% Gateway / Server
    HTTPS[HTTPS TLS 1.3 / Nginx]

    %% Monolith Backend
    subgraph Laravel_Monolith [Laravel Application Core]
        Sanctum[Laravel Sanctum Session/Token Auth]
        InertiaAdapter[Inertia.js Controller Responses]
        FormRequests[Form Requests Validation & Sanitization]
        RBACMiddleware[RBAC Middleware: permission:slug,can_action]
        ActivityLogListener[Global Event Listener: Activity Log]
        HorizonQueue[Laravel Horizon Queue]
    end

    %% Caching & Queue State
    subgraph In_Memory_Store [Redis Server]
        RedisCache[Product & Session Cache]
        RedisQueue[Job Queues]
    end

    %% Database Layer
    subgraph Database_Server [PostgreSQL Database]
        Postgres[(PostgreSQL 16)]
    end

    %% External Services
    subgraph External_Services [Layanan Eksternal]
        PayGateway[Payment Gateway: Midtrans/Xendit]
        S3Backup[AWS S3 Secure Backup]
    end

    %% Hardware Connections
    subgraph POS_Hardware [Perangkat POS di Toko]
        Printer[Printer Thermal ESC/POS via Web USB/Bluetooth]
    end

    %% Connections
    Scanner -->|Input HID Emulasi| ReactInertia
    ReactInertia -->|Cetak Struk WebBluetooth/USB| Printer
    
    ReactInertia <==>|Inertia Bridge / HTTP| HTTPS
    HTTPS <==> Laravel_Monolith
    
    Laravel_Monolith <==>|Cek Idempotency, Session & Cache| RedisCache
    Laravel_Monolith <==>|Push Job Laporan/Export/Notifikasi| RedisQueue
    RedisQueue <==> HorizonQueue
    
    Laravel_Monolith <==>|Read/Write Multi-Tenant & Activity Log| Postgres
    
    Laravel_Monolith <==>|Request Dynamic QRIS| PayGateway
    PayGateway -->|Webhook Status Bayar| Laravel_Monolith
    
    Postgres -.->|Backup pg_dump| S3Backup
```

---

## 13. Roadmap & Fase Pengembangan

### 13.1 Fase 1: MVP (Fase Sekarang - Estimasi 2 Minggu)
* Autentikasi RBAC Dinamis (tabel `modules`, `roles`, pivot `role_module_permissions`) dan session Sanctum.
* Multi-tenant per toko (`stores`/`tenants`) dengan CSS variables warna dan logo dinamis.
* Dashboard analitik dasar kasir dan owner.
* Transaksi Kasir ramah usia 30+ tahun (Tunai & QRIS Dinamis Midtrans).
* Manajemen Produk & Stok per Cabang (2 Cabang Fisik).
* Audit Trail otomatis (`activity_logs` dengan before/after diff) tersimpan di DB.
* Ekspor laporan dasar PDF (dompdf) dan Excel (PhpSpreadsheet).
* API-Ready: Versi endpoint REST API (`/api/v1/...`) dengan response `ApiResponse` trait.

### 13.2 Fase 2: Peningkatan Stabilitas & Offline-First (Bulan ke-2)
* Implementasi Service Worker (PWA) dan sinkronisasi offline-first otomatis menggunakan IndexedDB.
* Integrasi multi-printer thermal (Bluetooth & LAN auto-discovery).
* Fitur transfer stok antar cabang yang lebih teratur (dengan approval manifest pengiriman).
* Pengaturan 2FA wajib untuk role Owner dan Admin.

### 13.3 Fase 3: Skalabilitas & Loyalitas Pelanggan (Bulan ke-3+)
* Program loyalitas (Membership poin, kupon redeem, diskon berjenjang).
* Integrasi dengan sistem akuntansi eksternal (seperti Accurate atau Jurnal.id) via REST API webhook.
* Analitik cerdas (Forecasting stok barang terlaris menggunakan data historis transaksi bulanan).

---

## 14. Lampiran

### 14.1 Glossary Istilah
* **POS (Point of Sale):** Sistem kasir digital tempat dilakukannya transaksi pembayaran ritel.
* **Inertia.js:** Jembatan penghubung yang memungkinkan Anda membangun aplikasi React modern (Single Page App) menggunakan routing dan controller sisi server Laravel tradisional tanpa memisahkan codebase frontend & backend.
* **RBAC (Role-Based Access Control):** Metode pembatasan akses sistem berdasarkan peran/role pengguna.
* **QRIS (Quick Response Code Indonesian Standard):** Standar QR Code pembayaran nasional Indonesia yang dikeluarkan oleh Bank Indonesia.
* **Idempotency:** Karakteristik sistem API di mana eksekusi berulang dari request yang sama tidak akan mengubah status sistem lebih dari sekali.
* **Void:** Pembatalan transaksi yang sudah diselesaikan atau sedang berjalan di kasir.
* **Stock Opname:** Proses penghitungan fisik stok barang di toko/gudang untuk dicocokkan dengan catatan sistem.
* **ESC/POS:** Standar set instruksi command printer thermal yang dikembangkan oleh Epson.
* **Multi-Tenancy:** Arsitektur perangkat lunak di mana satu instance aplikasi melayani beberapa penyewa/toko independen secara terisolasi.
