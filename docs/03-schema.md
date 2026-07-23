# DATABASE SCHEMA (SINGLE SOURCE OF TRUTH)

## 8. Skema Data Utama (Database Schema)

Database PostgreSQL menggunakan relasi foreign key yang ketat untuk menjaga integritas referensial data. Seluruh data transaksi, produk, dan pengguna dipisahkan secara logis per toko dengan mereferensikan kolom `store_id`.

### 8.1 Detail Tabel Utama

#### 1. `stores` / `tenants` (Data Penyewa/Toko)
* `id` : UUID (Primary Key)
* `name` : VARCHAR(100) (Nama toko)
* `logo_path` : VARCHAR(255) (Nullable, lokasi penyimpanan logo di storage)
* `color_primary` : VARCHAR(7) (Hex code warna primer, default: `#3B82F6`)
* `color_secondary` : VARCHAR(7) (Hex code warna sekunder, default: `#1F2937`)
* `color_accent` : VARCHAR(7) (Hex code warna aksen, default: `#10B981`)
* `created_at` / `updated_at` : TIMESTAMP

#### 2. `branches` (Data Cabang Toko)
* `id` : UUID (Primary Key)
* `store_id` : UUID (Foreign Key to `stores.id` ON DELETE CASCADE)
* `name` : VARCHAR(100) (Nama Cabang, e.g., "Cabang Sudirman", "Cabang Dago")
* `address` : TEXT
* `phone` : VARCHAR(20)
* `is_active` : BOOLEAN (Default: TRUE)
* `created_at` / `updated_at` : TIMESTAMP

#### 3. `users` (Data Akun Pengguna)
* `id` : UUID (Primary Key)
* `store_id` : UUID (Foreign Key to `stores.id` ON DELETE CASCADE)
* `name` : VARCHAR(100)
* `email` : VARCHAR(100)
* `password` : VARCHAR(255) (Hashed bcrypt/argon2id)
* `pin_code` : VARCHAR(6) (Hashed, untuk otorisasi cepat kasir/void)
* `is_active` : BOOLEAN (Default: TRUE)
* `created_at` / `updated_at` : TIMESTAMP
* *Constraint:* Unique index pada (`store_id`, `email`)

#### 4. `modules` (Modul Dinamis Sistem)
* `id` : BIGINT (Primary Key, Auto-increment)
* `name` : VARCHAR(100) (Nama modul di UI)
* `slug` : VARCHAR(100) (Unique, slug untuk filter middleware, e.g., "auth-user", "transaction")
* `created_at` / `updated_at` : TIMESTAMP

#### 5. `roles` (Role Dinamis Toko)
* `id` : BIGINT (Primary Key, Auto-increment)
* `store_id` : UUID (Foreign Key to `stores.id` ON DELETE CASCADE)
* `name` : VARCHAR(100) (Nama role, e.g., "Kasir", "Admin Toko")
* `slug` : VARCHAR(100) (Slug untuk mapping permission, e.g., "kasir", "admin-toko")
* `created_at` / `updated_at` : TIMESTAMP
* *Constraint:* Unique index pada (`store_id`, `slug`)

#### 6. `role_module_permissions` (Pivot mapping role ke modul + action)
* `id` : BIGINT (Primary Key, Auto-increment)
* `role_id` : BIGINT (Foreign Key to `roles.id` ON DELETE CASCADE)
* `module_id` : BIGINT (Foreign Key to `modules.id` ON DELETE CASCADE)
* `can_create` : BOOLEAN (Default: FALSE)
* `can_read` : BOOLEAN (Default: FALSE)
* `can_update` : BOOLEAN (Default: FALSE)
* `can_delete` : BOOLEAN (Default: FALSE)
* `can_approve` : BOOLEAN (Default: FALSE) (Otorisasi khusus seperti void/diskon manual)
* `created_at` / `updated_at` : TIMESTAMP

#### 7. `user_branches` (Penugasan Multi-Cabang untuk User)
* `id` : BIGINT (Primary Key, Auto-increment)
* `user_id` : UUID (Foreign Key to `users.id` ON DELETE CASCADE)
* `branch_id` : UUID (Foreign Key to `branches.id` ON DELETE CASCADE)
* `created_at` : TIMESTAMP

#### 8. `products` (Master Data Produk)
* `id` : UUID (Primary Key)
* `store_id` : UUID (Foreign Key to `stores.id` ON DELETE CASCADE)
* `sku` : VARCHAR(50) (Stock Keeping Unit, e.g., "PROD-100293")
* `barcode` : VARCHAR(50) (Barcode EAN/UPC jika ada, nullable)
* `name` : VARCHAR(150)
* `description` : TEXT (Nullable)
* `category` : VARCHAR(50) (Kategori produk)
* `buy_price` : NUMERIC(15, 2) (Harga modal, dienkripsi jika perlu/dibatas hak baca)
* `sell_price` : NUMERIC(15, 2) (Harga jual standar)
* `is_active` : BOOLEAN (Default: TRUE)
* `created_at` / `updated_at` : TIMESTAMP
* *Constraint:* Unique index pada (`store_id`, `sku`), (`store_id`, `barcode`)

#### 9. `inventories` (Stok Riil per Cabang)
* `id` : UUID (Primary Key)
* `branch_id` : UUID (Foreign Key to `branches.id` ON DELETE CASCADE)
* `product_id` : UUID (Foreign Key to `products.id` ON DELETE CASCADE)
* `stock` : INTEGER (Jumlah stok saat ini, default: 0)
* `safety_stock` : INTEGER (Batas minimum stok aman, default: 5)
* `created_at` / `updated_at` : TIMESTAMP
* *Constraint:* Unique index pada (`branch_id`, `product_id`)

#### 10. `stock_ledgers` (Kartu Riwayat Stok / Audit Inventori)
* `id` : UUID (Primary Key)
* `inventory_id` : UUID (Foreign Key to `inventories.id` ON DELETE CASCADE)
* `user_id` : UUID (Foreign Key to `users.id` ON DELETE SET NULL)
* `type` : VARCHAR(20) (Enum: 'IN', 'OUT', 'ADJUSTMENT', 'TRANSFER')
* `quantity` : INTEGER (Jumlah mutasi barang)
* `previous_stock` : INTEGER (Stok sebelum mutasi)
* `current_stock` : INTEGER (Stok setelah mutasi)
* `notes` : TEXT (Keterangan, misal: "Penjualan TRX-1002", "Stock Opname Rusak")
* `created_at` : TIMESTAMP

#### 11. `shift_logs` (Pencatatan Buka/Tutup Kasir)
* `id` : UUID (Primary Key)
* `branch_id` : UUID (Foreign Key to `branches.id` ON DELETE CASCADE)
* `user_id` : UUID (Foreign Key to `users.id` ON DELETE CASCADE)
* `start_time` : TIMESTAMP
* `end_time` : TIMESTAMP (Nullable jika shift aktif)
* `starting_cash` : NUMERIC(15, 2) (Uang modal awal)
* `expected_ending_cash` : NUMERIC(15, 2) (Hitungan sistem: modal + total tunai)
* `actual_ending_cash` : NUMERIC(15, 2) (Hitungan fisik kasir)
* `difference` : NUMERIC(15, 2) (Selisih uang, expected - actual)
* `status` : VARCHAR(20) (Enum: 'OPEN', 'CLOSED')
* `created_at` / `updated_at` : TIMESTAMP

#### 12. `transactions` (Data Transaksi Penjualan)
* `id` : UUID (Primary Key)
* `store_id` : UUID (Foreign Key to `stores.id` ON DELETE CASCADE)
* `branch_id` : UUID (Foreign Key to `branches.id` ON DELETE CASCADE)
* `user_id` : UUID (Foreign Key to `users.id` ON DELETE CASCADE) (Kasir yang melayani)
* `shift_log_id` : UUID (Foreign Key to `shift_logs.id` ON DELETE CASCADE)
* `transaction_number` : VARCHAR(50) (e.g., "TRX/SUDIRMAN/20260722/0001")
* `customer_name` : VARCHAR(100) (Nullable, dienkripsi jika diperlukan)
* `customer_phone` : VARCHAR(20) (Nullable, dienkripsi jika diperlukan)
* `subtotal` : NUMERIC(15, 2)
* `discount_amount` : NUMERIC(15, 2) (Default: 0)
* `tax_amount` : NUMERIC(15, 2) (PPN 11%, default: 0)
* `grand_total` : NUMERIC(15, 2)
* `payment_method` : VARCHAR(20) (Enum: 'CASH', 'QRIS')
* `payment_status` : VARCHAR(20) (Enum: 'PENDING', 'PAID', 'EXPIRED', 'FAILED')
* `idempotency_key` : UUID (Unique, untuk pencegahan double checkout)
* `created_at` / `updated_at` : TIMESTAMP
* *Constraint:* Unique index pada (`store_id`, `transaction_number`)

#### 13. `transaction_items` (Detail Item Belanja)
* `id` : UUID (Primary Key)
* `transaction_id` : UUID (Foreign Key to `transactions.id` ON DELETE CASCADE)
* `product_id` : UUID (Foreign Key to `products.id` ON DELETE CASCADE)
* `product_name` : VARCHAR(150) (Denormalisasi: menyimpan nama produk saat transaksi terjadi)
* `buy_price` : NUMERIC(15, 2) (Denormalisasi: menyimpan harga modal saat transaksi)
* `sell_price` : NUMERIC(15, 2) (Harga jual satuan saat transaksi)
* `quantity` : INTEGER
* `discount_item` : NUMERIC(15, 2) (Diskon per item, jika ada)
* `total_price` : NUMERIC(15, 2) (Grand total item setelah diskon)
* `created_at` : TIMESTAMP

#### 14. `activity_logs` (Access & Activity Logs)
* `id` : BIGINT (Primary Key, Auto-increment)
* `store_id` : UUID (Foreign Key to `stores.id` ON DELETE CASCADE)
* `user_id` : UUID (Foreign Key to `users.id` ON DELETE SET NULL)
* `module` : VARCHAR(100) (Slug modul yang diakses)
* `action` : VARCHAR(100) (Aksi, e.g., "create", "read", "update", "delete", "approve")
* `before_payload` : JSONB (Payload record database sebelum perubahan, nullable)
* `after_payload` : JSONB (Payload record database setelah perubahan, nullable)
* `ip_address` : VARCHAR(45)
* `user_agent` : TEXT
* `created_at` : TIMESTAMP
