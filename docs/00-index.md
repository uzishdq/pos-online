# INDEX DOKUMENTASI PRD - POS_ONLINE

Selamat datang di repositori dokumentasi modular **POS_ONLINE (Point of Sale Online System)** berbasis arsitektur Monolith Laravel + React (Inertia.js). Halaman ini adalah indeks utama yang memetakan modul-modul sistem, file dokumentasi yang terkait, serta status pengembangan fitur untuk rilis MVP.

---

## Daftar Modul & Status Pengembangan

| Nama Modul / Dokumen | File Path | Status | Deskripsi Ringkas |
| --- | --- | --- | --- |
| **Indeks Modul** | [00-index.md](00-index.md) | - | Indeks utama pemetaan dokumen PRD |
| **Overview Proyek** | [01-overview.md](01-overview.md) | - | Latar belakang, tujuan, roles (RBAC), arsitektur monolith, roadmap, glossary |
| **Setup & Stack** | [02-setup.md](02-setup.md) | - | Asumsi proyek, monolith tech stack (Inertia), panduan instalasi & run |
| **Database Schema** | [03-schema.md](03-schema.md) | - | Single Source of Truth untuk skema database multi-tenant (14 tabel) |
| **Rules & Conventions** | [04-rules.md](04-rules.md) | - | Kebijakan security, performance, format RBAC middleware, logging, CSS variables theme, UI/UX kasir 30+ |
| **Auth & User Management** | [modules/auth.md](modules/auth.md) | `Partial` | Autentikasi Laravel Session (web) & Sanctum (API mobile), dynamic RBAC middleware |
| **Cashier / POS & Shift** | [modules/pos.md](modules/pos.md) | `Partial` | Transaksi kasir, scan barcode, payment gateway QRIS, shift logs, printer ESC/POS, void |
| **Products & Inventory** | [modules/inventory.md](modules/inventory.md) | `Done` | Manajemen produk, stock opname, safety stock, concurrency locking |
| **Membership** | [modules/membership.md](modules/membership.md) | `Missing` | Data pelanggan, loyalitas poin, promo penukaran poin |
| **Reports & Analytics** | [modules/reports.md](modules/reports.md) | `Done` | Dashboard analitik, data grid Tabulator.js, ekspor Excel/PDF via Horizon queue |
| **Settings & Config** | [modules/settings.md](modules/settings.md) | `Done` | Pengaturan PPN dinamis, promo diskon, logo & warna hex toko dinamis, manajemen modul & role UI |
