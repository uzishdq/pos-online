# MODUL PENGATURAN / KONFIGURASI

## Status
**Done** (MVP Ready)

---

## User Stories

* **User Story (Pengaturan Toko & Branding):** *Sebagai Owner, saya ingin mengubah nama, mengunggah logo toko, dan mengatur palet warna (Hex) toko saya dari UI agar tampilan web kasir berubah secara dinamis sesuai dengan branding toko saya tanpa perlu deploy ulang.*
* **User Story (Manajemen Hak Akses Dinamis):** *Sebagai Admin/Owner, saya ingin menambahkan modul sistem baru, membuat role baru, dan mengatur hak akses (create/read/update/delete/approve) per role melalui antarmuka web yang dinamis agar perubahan hak akses kasir langsung aktif di database tanpa deploy ulang.*

---

## Data Model
Referensi ke tabel di [03-schema.md](../03-schema.md):
* [stores](../03-schema.md#1-stores--tenants-data-penyewatoko) (Data Penyewa/Toko - untuk logo & color palette hex)
* [modules](../03-schema.md#4-modules-modul-dinamis-sistem) (Modul Dinamis Sistem)
* [roles](../03-schema.md#5-roles-role-dinamis-toko) (Role Dinamis Toko)
* [role_module_permissions](../03-schema.md#6-role_module_permissions-pivot-mapping-role-ke-modul--action) (Pivot mapping role ke modul + action)

---

## API Endpoints & Routes (Versioned)

### Web (Inertia Routes)
* `GET /settings` -> Halaman pengaturan toko & konfigurasi sistem (Inertia View)
* `POST /settings/store` -> Memperbarui identitas toko, logo, dan Hex color palette
* `POST /settings/modules` -> Menambahkan modul sistem baru
* `POST /settings/roles` -> Menambahkan role baru
* `POST /settings/permissions` -> Menyimpan mapping permissions role ke modul

### REST API v1 (API-Ready Mobile)
* `GET /api/v1/settings/theme` -> Mengambil logo dan warna hex toko yang aktif
* `GET /api/v1/settings/permissions` -> Mengambil hak akses user aktif

---

## Business Rules

* **M-SET-001: Dynamic Theme Rendering**
  * Frontend React (Inertia) membaca property `color_primary`, `color_secondary`, dan `color_accent` dari data toko user yang login, lalu menerapkan nilai tersebut sebagai CSS variables `:root` secara dinamis di browser kasir.
  * Perubahan warna hex di simpan langsung di tabel `stores`.
* **M-SET-002: Dynamic RBAC Administration**
  * Admin dapat menambahkan modul baru ke tabel `modules` dan role baru ke tabel `roles`.
  * Mapping perizinan disimpan di tabel pivot `role_module_permissions`. Middleware membaca perizinan langsung dari database agar perubahan langsung aktif.
* **M-SET-003: Pengaturan Pajak & Promo**
  * Pengaturan persentase PPN dinamis (default: 11%) disimpan di config toko.
  * Diskon otomatis diatur berdasarkan minimal pembelian (misal: diskon 5% untuk minimal pembelian Rp 150.000).
* **M-SET-004: Logging Aktivitas (Audit Trail)**
  * Setiap perubahan konfigurasi toko, penambahan modul, role, dan mapping permissions wajib mencatat log sebelum/sesudah perubahan (before/after payload) di tabel `activity_logs`.
* **Hak Akses RBAC (Settings):**
  * Owner (V, E), Admin (V, E), Kasir (X), Gudang (X)

---

## Acceptance Criteria
*(Tidak ada kriteria penerimaan UAT spesifik yang diuji pada MVP)*
