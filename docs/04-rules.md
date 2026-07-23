# BUSINESS RULES & KONVENSI LINTAS MODUL

Dokumen ini mendefinisikan aturan arsitektural dan konvensi implementasi global yang wajib dipatuhi oleh setiap modul dalam sistem **POS_ONLINE**.

---

## 1. Security (Keamanan Aplikasi)

* **R-SEC-001: Validasi Input & Sanitasi Output**
  * Setiap request yang memodifikasi database wajib divalidasi menggunakan **Laravel Form Request**.
  * Input berupa teks wajib disanitasi dari tag HTML jahat sebelum diproses (XSS prevention).
* **R-SEC-002: Rate Limiting**
  * Batasi request pada endpoint sensitif untuk mencegah brute-force dan spam:
    * Endpoint Login: Maksimum 5 kali percobaan gagal per 5 menit per username/IP.
    * Endpoint Checkout/Transaksi: Maksimum 10 request per menit per kasir.
* **R-SEC-003: Enkripsi Data Sensitif**
  * Field sensitif seperti data pelanggan pribadi (`customer_name`, `customer_phone`) dan harga modal (`buy_price`) wajib dienkripsi di tingkat database menggunakan enkripsi bawaan Laravel (`Crypt::encryptString`) jika diperlukan regulasi kepatuhan data.
* **R-SEC-004: Proteksi Sesi & Token**
  * Aplikasi Web (Inertia monolith): Menggunakan **Laravel cookie-based session** dengan proteksi CSRF aktif.
  * Aplikasi Mobile API: Menggunakan **Laravel Sanctum Bearer Token** (`/api/v1/...`) secara stateless.
* **R-SEC-005: Hashing Password**
  * Seluruh password disimpan menggunakan hashing **bcrypt** (cost minimum 12) atau **Argon2id**. Kebijakan password minimal 8 karakter dengan kombinasi angka dan simbol.

---

## 2. Performance (Skalabilitas & Kecepatan Query)

* **R-PER-001: Caching & Session di Memory**
  * Gunakan **Redis** sebagai session driver dan cache storage untuk data yang sering diakses (seperti master data produk dan menu role).
* **R-PER-002: Asynchronous Queues**
  * Gunakan **Laravel Horizon** (Redis driver) untuk memproses pekerjaan berat di latar belakang agar tidak memblokir thread HTTP utama.
  * Proses wajib Queue: Pengiriman email struk, pembentukan berkas ekspor laporan (Excel/PDF), dan sinkronisasi eksternal.
* **R-PER-003: Database Indexing**
  * Wajib menambahkan index di PostgreSQL untuk seluruh foreign key (seperti `store_id`, `branch_id`, `user_id`) dan kolom yang sering menjadi subjek query filter/sorting (seperti `sku`, `barcode`, `transaction_date`, `status`).
* **R-PER-004: Eager Loading (Pencegahan N+1)**
  * Dilarang keras membiarkan query N+1 pada list data. Selalu gunakan Eager Loading (`with()`) untuk memuat relasi data.
* **R-PER-005: Pagination Wajib**
  * Seluruh daftar data (lists/tables) wajib menggunakan pagination bawaan Laravel. Dilarang memuat data dalam jumlah besar tanpa batas limit.

---

## 3. Dynamic Role & Module System (RBAC Dinamis)

Sistem RBAC disimpan secara dinamis di database, bukan konfigurasi statis, agar admin dapat langsung mengubah role/permission tanpa deployment ulang.

* **R-RBAC-001: Skema RBAC Database**
  * Modul didefinisikan di tabel `modules` dengan slug khusus (e.g., `transaction`, `auth-user`).
  * Role didefinisikan di tabel `roles` per toko (`store_id`).
  * Mapping perizinan disimpan di tabel pivot `role_module_permissions` dengan flag boolean aksi: `can_create`, `can_read`, `can_update`, `can_delete`, `can_approve`.
* **R-RBAC-002: Format Middleware**
  * Middleware Laravel wajib membaca izin akses menggunakan format parameter berikut:
    ```
    permission:slug,can_action
    ```
  * Contoh penggunaan di routes:
    ```php
    Route::middleware(['permission:transaction,can_create'])->post('/checkout', [TransactionController::class, 'store']);
    Route::middleware(['permission:transaction,can_approve'])->post('/void', [TransactionController::class, 'void']);
    ```
  * Middleware akan memvalidasi role user yang sedang login terhadap pivot `role_module_permissions` di database.

---

## 4. Multi-Tenant App Management (Per Toko)

* **R-TNT-001: Isolasi Data Toko**
  * Data terisolasi menggunakan kolom `store_id` (Shared Schema). Setiap query database wajib mem-filter data berdasarkan `store_id` toko yang sedang aktif login.
* **R-TNT-002: Dynamic Theme & Brand Injecting**
  * Setiap toko memiliki nama, berkas logo, dan palet warna (Hex code untuk `color_primary`, `color_secondary`, dan `color_accent`).
  * Di frontend Inertia, React App membaca config toko yang login dan meng-inject nilai-nilai tersebut ke dalam tag HTML `<style>` sebagai CSS variables:
    ```html
    <style>
      :root {
        --color-primary: #3B82F6; /* Diisi dinamis dari store hex */
        --color-secondary: #1F2937;
        --color-accent: #10B981;
      }
    </style>
    ```
  * Seluruh elemen styling UI React (Vite/Tailwind) wajib menggunakan variabel CSS ini (e.g., `bg-[var(--color-primary)]` atau `text-[var(--color-accent)]`) agar tampilan web berubah otomatis tanpa harus rebuild bundle javascript.

---

## 5. Access & Activity Log (Pencatatan Audit Trail)

* **R-LOG-001: Global Activity Listener**
  * Sistem wajib memiliki middleware global atau event listener model Eloquent yang merekam seluruh perubahan database yang sensitif.
  * Atribut yang wajib dicatat di tabel `activity_logs`:
    * `store_id` (ID Toko terkait)
    * `user_id` (ID Kasir/Admin yang bertindak)
    * `module` (Slug modul yang diakses)
    * `action` (Jenis aksi: create, update, delete, void, dsb.)
    * `before_payload` (JSON state database sebelum diubah)
    * `after_payload` (JSON state database setelah diubah)
    * `ip_address`
    * `user_agent`
  * Halaman admin toko menyediakan visualisasi audit log ini dengan fitur filter per pengguna/modul/tanggal.

---

## 6. API-Ready untuk Mobile

* **R-API-001: Versioning & Helper Response**
  * Semua endpoint fungsional utama wajib diekspos sebagai API yang mendukung aplikasi mobile kasir di masa depan melalui prefix `/api/v1/...`.
  * Format respons JSON wajib konsisten menggunakan trait `ApiResponse` bawaan backend:
    ```json
    {
      "success": true,
      "message": "Transaksi berhasil diproses.",
      "data": { ... }
    }
    ```
  * Autentikasi API mobile wajib stateless menggunakan token **Laravel Sanctum**, terpisah dari session cookie web browser.

---

## 7. UX/UI Guidelines (Kasir Usia 30+ Tahun)

Aplikasi POS ini ditujukan bagi kasir yang berusia senior (30-50+ tahun) sehingga kenyamanan visual dan kemudahan operasional menjadi prioritas utama.

* **R-UI-001: Desain Interface Sederhana**
  * Hindari visual yang terlalu berjejal (cluttered). Gunakan tata letak satu kolom atau maksimal dua kolom yang jelas dengan kontras warna yang tinggi.
* **R-UI-002: Target Sentuh & Tombol Besar**
  * Semua tombol aksi utama (seperti tambah produk, checkout, bayar, tutup shift) wajib berukuran besar dengan ukuran minimal `48px` hingga `60px` agar mudah ditekan di layar sentuh tablet tanpa salah klik.
* **R-UI-003: Alur Kerja Minim Langkah**
  * Proses checkout kasir tidak boleh melebihi 3 langkah (Scan produk -> Masukkan nominal pembayaran -> Cetak struk). Hindari pop-up dialog bertumpuk yang membingungkan.
* **R-UI-004: Pesan Feedback Jelas & Non-Teknis**
  * Dilarang menampilkan error code database atau jargon programming di UI kasir. Gunakan kalimat instruktif bahasa Indonesia yang sopan.
  * *Contoh Buruk:* `SQLSTATE[23505]: Unique violation: 7 ERROR: duplicate key value violates unique constraint`
  * *Contoh Baik:* `Gagal menyimpan transaksi. Transaksi ini sudah terbayar sebelumnya.`
  * *Contoh Buruk:* `ERR_CONNECTION_TIMED_OUT`
  * *Contoh Baik:* `Gagal terhubung ke server pembayaran. Silakan periksa koneksi Wi-Fi kasir Anda.`
