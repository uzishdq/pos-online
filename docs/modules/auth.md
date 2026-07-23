# MODUL AUTENTIKASI & MANAJEMEN USER

## Status
**Partial** (Dynamic role management dan session Sanctum siap di MVP, OTP login Fase 2)

---

## User Stories

* **User Story:** *Sebagai Kasir, saya ingin masuk ke dalam sistem monolith dengan aman dan membuka shift kerja saya dengan memasukkan modal awal, agar transaksi saya tercatat secara terpisah dari kasir lain.*
* **Alur Utama:**
  1. Kasir membuka halaman login web POS (Inertia.js), memasukkan email/username dan password.
  2. Sistem memverifikasi kredensial via controller Laravel menggunakan stateful cookie session. Jika login via API mobile, sistem memverifikasi kredensial dan mengembalikan bearer token Sanctum.
  3. Setelah sukses, sistem mengarahkan kasir ke halaman **"Buka Shift"** via router server Inertia jika shift sebelumnya sudah ditutup.
  4. Kasir memasukkan jumlah uang tunai modal awal (laci kasir) dengan input besar yang sederhana.
  5. Sistem mencatat log buka shift (`shift_logs`) dengan timestamp, branch_id, user_id, dan modal awal, lalu mengaktifkan layar transaksi POS.

---

## Data Model
Referensi ke tabel di [03-schema.md](../03-schema.md):
* [stores](../03-schema.md#1-stores--tenants-data-penyewatoko) (Data Penyewa/Toko)
* [users](../03-schema.md#3-users-data-akun-pengguna) (Data Akun Pengguna)
* [roles](../03-schema.md#5-roles-role-dinamis-toko) (Role Dinamis Toko)
* [role_module_permissions](../03-schema.md#6-role_module_permissions-pivot-mapping-role-ke-modul--action) (Pivot mapping role ke modul + action)
* [shift_logs](../03-schema.md#11-shift_logs-pencatatan-bukatutup-kasir) (Pencatatan Buka/Tutup Kasir)

---

## API Endpoints & Routes (Versioned)

### Web (Inertia Routes)
* `GET /login` -> Inertia view login page
* `POST /login` -> Controller process login (Laravel Session-based)
* `POST /logout` -> Controller process logout

### REST API v1 (API-Ready Mobile)
* `POST /api/v1/login` -> Controller credentials verification, returns Sanctum token
* `POST /api/v1/logout` -> Revoke current Sanctum token

---

## Business Rules

* **M-AUTH-001:** Sistem monolith menggunakan **Laravel Sanctum cookie-based session** untuk autentikasi browser web.
* **M-AUTH-002: Rate Limiting Login**
  * Maksimal 5 kali percobaan gagal per 5 menit per email/IP. Jika terlampaui, kembalikan feedback bersahabat: *"Anda telah salah memasukkan password sebanyak 5 kali. Demi keamanan, silakan tunggu 5 menit sebelum mencoba kembali."*
* **M-AUTH-003: Dynamic RBAC Middleware**
  * Pengecekan hak akses di routing menggunakan middleware format `permission:slug,can_action` (e.g., `permission:auth-user,can_create`).
  * Middleware memproses record dinamis dari tabel `role_module_permissions` di database.
* **M-AUTH-004:** User Management: Admin/Owner dapat membuat, mengaktifkan/nonaktifkan user, serta mengatur cabang penugasan user per toko (`store_id`).
* **UI/UX Login (Kasir 30+):** Halaman login memiliki input field yang besar, teks label berukuran besar, kontras tinggi, dan tombol login berukuran besar.

---

## Acceptance Criteria

* **AC-001:** User kasir tidak dapat login ke dashboard Owner. Halaman dashboard memblokir total akses kasir dan mengembalikan HTTP 403 Forbidden dengan pesan ramah non-teknis.
