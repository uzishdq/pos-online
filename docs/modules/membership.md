# MODUL PELANGGAN / MEMBERSHIP

## Status
**Missing** (Disederhanakan untuk MVP, baru diimplementasikan penuh pada Fase 3)

---

## User Stories

* **User Story:** *Sebagai Kasir, saya ingin mencatat data pelanggan saat melakukan transaksi di toko agar pelanggan tersebut dapat mengumpulkan poin loyalitas dan menukarkannya dengan potongan harga di transaksi berikutnya.*

---

## Data Model
Referensi ke tabel di [03-schema.md](../03-schema.md):
* [transactions](../03-schema.md#12-transactions-data-transaksi-penjualan) (kolom `customer_name`, `customer_phone` terenkripsi)

---

## API Endpoints & Routes (Versioned)

### Web (Inertia Routes)
* `GET /membership` -> Halaman daftar member pelanggan (Inertia View)
* `POST /membership` -> Mendaftarkan member baru

### REST API v1 (API-Ready Mobile)
* `GET /api/v1/membership` -> REST API list member
* `POST /api/v1/membership` -> REST API registrasi member

---

## Business Rules

* **M-MBR-001: Isolasi Tenant & Enkripsi**
  * Data pelanggan disaring berdasarkan `store_id` dan dienkripsi saat disimpan di database demi kepatuhan perlindungan data pribadi (AES-256-GCM).
* **M-MBR-002: Loyalty Poin**
  * Poin diberikan kelipatan Rp 10.000 belanja = 1 poin. Poin dapat ditukarkan menjadi potongan harga pada transaksi berikutnya dengan verifikasi PIN manual kasir pada MVP.
* **Hak Akses RBAC (Membership):**
  * Owner (V, C, E), Admin (V, C, E), Kasir (V, C), Gudang (X)

---

## Acceptance Criteria
*(Tidak ada kriteria penerimaan UAT spesifik yang diuji pada MVP)*
