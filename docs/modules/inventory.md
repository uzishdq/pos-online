# MODUL PRODUK & INVENTORI / GUDANG

## Status
**Done** (MVP Ready)

---

## User Stories

* **User Story:** *Sebagai Staf Gudang / Admin, saya ingin melakukan penyesuaian jumlah stok sistem dengan stok fisik (stock opname) secara berkala pada toko bersangkutan agar pencatatan inventory selalu akurat.*
* **Alur Utama:**
  1. Staf Gudang membuka halaman "Penyesuaian Stok" (Stock Opname) di dashboard web Inertia.
  2. Sistem otomatis mem-filter data produk berdasarkan `store_id` toko yang sedang aktif.
  3. Staf Gudang memindai SKU produk atau mencari secara manual menggunakan kolom autocomplete.
  4. Staf Gudang memasukkan jumlah fisik barang yang dihitung nyata di gudang/toko.
  5. Staf Gudang memasukkan alasan penyesuaian (misal: "Barang rusak", "Penyusutan", "Salah input").
  6. Staf Gudang menyimpan data. Sistem memperbarui data tabel `inventories` real-time (menggunakan concurrency lock), membuat log riwayat stok (`stock_ledgers`), dan menulis riwayat ke tabel `activity_logs`.

---

## Data Model
Referensi ke tabel di [03-schema.md](../03-schema.md):
* [products](../03-schema.md#8-products-master-data-produk) (Master Data Produk)
* [inventories](../03-schema.md#9-inventories-stok-riil-per-cabang) (Stok Riil per Cabang)
* [stock_ledgers](../03-schema.md#10-stock_ledgers-kartu-riwayat-stok--audit-inventori) (Kartu Riwayat Stok / Audit Inventori)
* [branches](../03-schema.md#2-branches-data-cabang-toko) (Data Cabang Toko)

---

## API Endpoints & Routes (Versioned)

### Web (Inertia Routes)
* `GET /inventory` -> Halaman daftar stok produk per cabang (Inertia View)
* `POST /inventory/adjust` -> Melakukan penyesuaian stok (Stock Opname)
* `POST /inventory/transfer` -> Mengirimkan transfer barang antar cabang

### REST API v1 (API-Ready Mobile)
* `GET /api/v1/inventory` -> REST API list stok produk
* `POST /api/v1/inventory/adjust` -> REST API penyesuaian stok
* `POST /api/v1/inventory/transfer` -> REST API transfer barang antar cabang

---

## Business Rules

* **M-INV-001: Isolasi Data Tenant**
  * Seluruh data produk dan inventori disaring berdasarkan `store_id` user yang login. Dilarang menampilkan produk milik toko/tenant lain.
* **M-INV-002: Kartu Riwayat Stok**
  * Setiap mutasi stok (penjualan, retur, stock opname, transfer cabang) wajib mencatat riwayat ke tabel log kartu stok (`stock_ledgers`).
* **M-INV-003: Safety Stock Alert**
  * Sistem harus memiliki indikator batas minimum stok (safety stock). Jika stok di bawah batas minimum, tampilkan baris tabel berwarna merah kontras sebagai peringatan visual kasir/staf gudang.
* **M-INV-004:** Transfer Stok mendukung status: `PENDING` (dalam perjalanan) dan `RECEIVED` (telah diterima oleh cabang tujuan).
* **Mitigasi Race Condition (Concurrency Locking):**
  * Backend Laravel wajib menggunakan mekanisme database locking PostgreSQL `lockForUpdate()` saat memperbarui stok di tabel `inventories` untuk memastikan antrean sequential yang aman saat checkout kasir terjadi secara bersamaan.
* **Performa List Data:**
  * Endpoint list produk wajib menggunakan pagination Laravel dan eager load data branch untuk menghindari query N+1.
* **Hak Akses RBAC (Inventory):**
  * **Manajemen Produk:** Owner (V, C, E, D), Admin (V, C, E), Kasir (V), Gudang (V, C, E)
  * **Stock Opname (Penyesuaian):** Owner (V, C, E), Admin (V, C, E), Kasir (X), Gudang (V, C, E)

---

## Acceptance Criteria

* **AC-003:** Setiap checkout transaksi berhasil wajib memotong stok pada cabang bersangkutan. Jika stok tidak mencukupi, sistem memberikan peringatan (kecuali diatur stok minus diizinkan).
