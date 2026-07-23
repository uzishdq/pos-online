# AGENTS.md — POS Online

## PROJECT CONTEXT

Aplikasi web POS (Point of Sale) untuk toko, arsitektur monolith
Laravel + React (Inertia.js). Target pengguna: petugas/kasir toko
usia 30+ tahun — UI harus sederhana, tombol besar, alur minim
langkah, pesan error/feedback jelas tanpa jargon teknis.

## TECH STACK

- Backend: Laravel 12, PostgreSQL
- Frontend: React + TypeScript + Inertia.js (monolith, bukan SPA terpisah)
- Auth: Laravel Sanctum (session untuk web, token untuk API mobile nanti)
- Cache/Session/Queue: Redis (extension phpredis, bukan predis)
- RBAC middleware: format `permission:slug,can_action`

## CORE PRINCIPLES

### Security

- Semua input divalidasi via Form Request
- Rate limiting di endpoint sensitif (login, transaksi)
- CSRF untuk web, Sanctum token untuk API
- Password hashing bcrypt/argon2

### Performance

- Redis untuk cache query berat & session
- Queue (Horizon) untuk proses berat (laporan, export)
- Index database di semua foreign key & kolom yang sering difilter
- Selalu eager load, hindari N+1 query
- Pagination di semua list

### Dynamic Role & Module

- Tabel `modules`, `roles`, pivot `role_module_permissions` — bukan hardcode
- Admin bisa tambah modul/role baru dari UI tanpa deploy ulang
- Middleware baca permission dari database

### Multi-Tenant (per toko)

- Tabel `stores`: nama, logo, color palette (hex)
- Frontend apply palette & logo toko yang login secara dinamis

### Access Log

- Semua aksi tercatat: user, module, action, IP, timestamp, before/after diff
- Tabel terpisah `activity_logs`, bisa difilter per toko/user/modul

### API-Ready

- Semua endpoint utama juga tersedia versioned (`/api/v1/...`)
- Response format konsisten pakai `ApiResponse` trait/helper
- Auth API pakai Sanctum token, terpisah dari session web

## DOCUMENTATION STRUCTURE

Dokumentasi lengkap ada di `docs/prd/`:

- `00-index.md` — peta semua modul + status (Done/Partial/Missing)
- `01-overview.md` — problem statement, goals
- `02-setup.md` — stack, env vars, cara run
- `03-schema.md` — ERD & definisi tabel (single source of truth skema)
- `04-rules.md` — business rules & konvensi lintas modul (detail dari
  Core Principles di atas)
- `modules/<nama>.md` — satu file per modul (Status, User Stories,
  Data Model, API Endpoints, Business Rules, Acceptance Criteria)

## WAJIB DIIKUTI SETIAP SAAT — navigasi dokumentasi

Lakukan ini SECARA OTOMATIS tanpa saya minta ulang:

1. Kalau saya minta cek progres/status apapun ("mana yang belum",
   "sudah sejauh mana") → baca `docs/prd/00-index.md` dulu, jawab
   dari status di situ, jangan menebak dari ingatan percakapan.

2. Kalau saya minta kerjakan/lanjutkan modul tertentu → urutan baca
   WAJIB: `docs/prd/00-index.md` → `docs/prd/04-rules.md` →
   `docs/prd/modules/<nama-modul>.md`. Saya tidak akan sebutkan
   urutan ini lagi, kamu yang ingat dan jalankan sendiri.

3. Setiap selesai mengerjakan sesuatu → update status di
   `00-index.md` dan `modules/<nama-modul>.md` yang relevan.

4. Kalau ada aturan di modul yang bertentangan dengan `04-rules.md`,
   tanyakan dulu ke saya sebelum lanjut — jangan asumsi mana yang benar.
