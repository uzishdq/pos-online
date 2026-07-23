# MODUL LAPORAN & ANALITIK

## Status
**Done** (MVP Ready)

---

## User Stories

* **User Story:** *Sebagai Owner, saya ingin melihat dan mengunduh laporan penjualan dan stok konsolidasi seluruh cabang pada toko saya secara real-time untuk memantau performa bisnis.*

---

## Data Model
Referensi ke tabel di [03-schema.md](../03-schema.md):
* [transactions](../03-schema.md#12-transactions-data-transaksi-penjualan) (Data Transaksi Penjualan)
* [transaction_items](../03-schema.md#13-transaction_items-detail-item-belanja) (Detail Item Belanja)
* [shift_logs](../03-schema.md#11-shift_logs-pencatatan-bukatutup-kasir) (Pencatatan Buka/Tutup Kasir)
* [inventories](../03-schema.md#9-inventories-stok-riil-per-cabang) (Stok Riil per Cabang)

---

## API Endpoints & Routes (Versioned)

### Web (Inertia Routes)
* `GET /reports` -> Halaman dashboard laporan analitik (Inertia View)
* `GET /reports/export/excel` -> Ekspor laporan ke format Excel (PhpSpreadsheet via Queue)
* `GET /reports/export/pdf` -> Ekspor laporan ke format PDF (dompdf)

### REST API v1 (API-Ready Mobile)
* `GET /api/v1/reports/summary` -> REST API ringkasan penjualan harian
* `GET /api/v1/reports/top-products` -> REST API produk terlaris

---

## Business Rules

* **M-REP-001: Isolasi Tenant**
  * Seluruh data laporan disaring ketat berdasarkan `store_id` user yang login. Owner hanya bisa melihat laporan toko mereka sendiri.
* **M-REP-002: Dashboard Analitik & Tabulator.js**
  * Dashboard memuat metrik utama: Omzet Harian, Jumlah Transaksi, Margin Keuntungan, dan Top 5 Produk Terlaris.
  * Gunakan **Tabulator.js** di React frontend untuk menyajikan data tabel transaksi besar agar user dapat mem-filter, meng-urutkan, dan mengelompokkan data secara instan di browser kasir tanpa membebani query database berulang kali.
* **M-REP-003: Laravel Horizon Queue untuk Ekspor**
  * Pembuatan file Excel laporan bulanan (yang melebihi 100 baris data) wajib dijalankan secara asinkron di latar belakang menggunakan **Laravel Horizon Queue** untuk mencegah timeout browser web.
  * Struk kasir/pdf dicetak menggunakan pustaka **dompdf** teroptimasi layout A4.
* **Hak Akses RBAC (Laporan):**
  * **Laporan Penjualan Cabang:** Owner (V), Admin (V, C - Cabang Sendiri), Kasir (V - Hanya Shift Sendiri)
  * **Laporan Konsolidasi (Semua Cabang):** Owner (V, C), Admin (X), Kasir (X)

---

## Acceptance Criteria

* **AC-006:** Eksport laporan Excel (1.000 baris transaksi) berhasil diunduh tanpa menyebabkan server timeout (HTTP 504 Gateway Timeout) berkat optimasi Laravel Queue.
