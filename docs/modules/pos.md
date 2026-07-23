# MODUL KASIR / TRANSAKSI PENJUALAN & SHIFT

## Status
**Partial** (Mode offline-first / PWA baru direncanakan pada Fase 2)

---

## User Stories

* **User Story (Transaksi):** *Sebagai Kasir (Usia 30+), saya ingin memasukkan produk ke keranjang belanja dengan memindai barcode/QR produk secara cepat dan memproses pembayaran non-tunai via QRIS dinamis melalui antarmuka web Inertia yang sederhana dan bertombol besar agar saya tidak salah klik.*
* **Alur Utama (Transaksi):**
  1. Kasir menempatkan kursor pada input pencarian produk cepat (otomatis fokus saat halaman kasir dimuat).
  2. Kasir mengarahkan barcode produk ke pemindai hardware (HID emulasi keyboard).
  3. Sistem mendeteksi kode SKU/barcode, mencocokkannya dengan database/caching produk Redis, lalu otomatis menambahkan produk ke keranjang dengan jumlah 1 unit (response time `< 100ms`).
  4. Jika produk tidak ditemukan, sistem memberikan notifikasi audio bernada rendah (error beep) dan menampilkan pop-up instruktif: *"Produk tidak ditemukan. Silakan cek kembali barcode barang atau cari nama produk secara manual di kolom pencarian."*
  5. Setelah semua produk dimasukkan, kasir memilih tombol besar metode pembayaran: **"Tunai"** atau **"QRIS Dinamis"**.
  6. Jika memilih QRIS Dinamis, sistem mengirimkan request ke backend untuk men-generate QRIS via Payment Gateway API. QR code ditampilkan dengan ukuran besar di layar menghadap pelanggan.
  7. Pelanggan memindai dan membayar. Sistem melakukan polling status pembayaran ke backend (atau menerima webhook dari payment gateway).
  8. Setelah sukses, transaksi ditutup, stok terpotong, dan struk belanja otomatis dicetak via printer thermal.

* **User Story (Void):** *Sebagai Kasir, saya ingin membatalkan item belanja atau membatalkan seluruh transaksi yang salah (Void) dengan otorisasi supervisor berupa input PIN secara cepat.*
* **Alur Utama (Void):**
  1. Kasir memilih opsi "Batal Transaksi" (Void) pada layar POS (tombol besar berwarna merah kontras).
  2. Sistem menampilkan pop-up **"Supervisor Butuh Memasukkan PIN"**.
  3. Supervisor memasukkan PIN otorisasi mereka di perangkat kasir tersebut.
  4. Setelah PIN tervalidasi oleh backend, sistem memproses void.
  5. Sistem menulis entri di **Activity Log** (`activity_logs`) mencantumkan user_id, action 'void', detail data before/after, IP, dan user agent.

* **User Story (Tutup Kasir / Rekonsiliasi):** *Sebagai Kasir, saya ingin menutup shift kerja saya di akhir hari dengan menginput sisa uang fisik di laci kasir agar sistem dapat menghitung selisih kas harian secara otomatis.*
* **Alur Utama (Tutup Kasir):**
  1. Kasir memilih menu "Tutup Shift".
  2. Kasir menghitung uang fisik di laci kasir dan memasukkan jumlahnya ke sistem melalui numeric pad besar.
  3. Kasir menekan tombol "Simpan & Tutup Shift".
  4. Sistem mencatat log tutup shift dengan timestamp, jumlah uang fisik, selisih kas, dan status shift diubah menjadi `CLOSED`.
  5. Printer otomatis mencetak laporan penutupan shift (X-Report/Z-Report).

---

## Data Model
Referensi ke tabel di [03-schema.md](../03-schema.md):
* [shift_logs](../03-schema.md#11-shift_logs-pencatatan-bukatutup-kasir) (Pencatatan Buka/Tutup Kasir)
* [transactions](../03-schema.md#12-transactions-data-transaksi-penjualan) (Data Transaksi Penjualan)
* [transaction_items](../03-schema.md#13-transaction_items-detail-item-belanja) (Detail Item Belanja)
* [activity_logs](../03-schema.md#14-activity_logs-access--activity-logs) (Access & Activity Logs)

---

## API Endpoints & Routes (Versioned)

### Web (Inertia Routes)
* `GET /cashier` -> Halaman utama transaksi kasir (Inertia View)
* `POST /cashier/checkout` -> Memproses transaksi checkout (Inertia controller redirect)
* `POST /cashier/void` -> Membatalkan transaksi (membutuhkan PIN supervisor)
* `POST /cashier/shift/close` -> Menutup shift kasir

### REST API v1 (API-Ready Mobile)
* `POST /api/v1/transactions/checkout` -> REST API checkout
* `POST /api/v1/transactions/qris/generate` -> Generate dynamic QRIS
* `GET /api/v1/transactions/status/{id}` -> Get payment status
* `POST /api/v1/payment/webhook` -> Webhook notification handler

---

## Business Rules

* **M-POS-001:** Keranjang belanja (Cart) dikelola di client state React. Penambahan barang lewat ketikan pencarian atau scan barcode harus diproses secara instan (target `< 100ms`).
* **M-POS-002: Alur Scan QR & Barcode**
  * Deteksi scanner HID: Halaman mendengarkan input keyboard global numerik cepat diakhiri tombol `Enter` untuk memproses SKU produk tanpa memerlukan fokus manual pada text input box.
  * Proteksi backend: Request pencarian SKU dibatasi rate request-nya dan disanitasi dari SQL injection.
* **M-POS-003: Alur Pembayaran QRIS Dinamis & Webhook**
  * Transaksi QRIS memiliki TTL (Time-to-Live) maksimal **3 menit**. Jika tidak dibayar, QRIS kedaluwarsa.
  * Backend memverifikasi webhook dari payment gateway menggunakan Signature Hash dan memvalidasi keunikan ID webhook untuk mencegah *replay attack*.
* **M-POS-004:** Format struk belanja dicetak dalam font monospace menggunakan raw bytes ESC/POS dikirim langsung ke printer thermal lokal.
* **Mekanisme Idempotensi:** Request checkout menyertakan `Idempotency-Key` (UUIDv4) di header/payload request. Jika key sudah terproses sukses di Redis, kembalikan response sukses yang disimpan sebelumnya tanpa menulis ulang database.
* **Pedoman UI/UX Kasir Senior (Usia 30+):**
  * Interface kasir bersih, kontras tinggi.
  * Tombol berukuran minimal `48px` hingga `60px` dengan label teks yang jelas (misal: "Bayar Tunai", "Batal Transaksi").
  * Feedback error harus ramah dan tidak teknis. Jika printer gagal merespons, tampilkan: *"Gagal mencetak struk belanja. Silakan periksa apakah kabel printer kasir sudah tercolok dan kertas thermal masih tersedia."*

---

## Acceptance Criteria

* **AC-002:** Kasir tidak dapat melakukan void atau diskon manual tanpa input PIN admin/owner yang valid pada pop-up konfirmasi.
* **AC-003:** Setiap checkout transaksi berhasil wajib memotong stok pada cabang bersangkutan. Jika stok tidak mencukupi, sistem memberikan peringatan (kecuali diatur stok minus diizinkan).
* **AC-004:** Pengujian load testing dengan 50 concurrent request transaksi checkout kasir harus memiliki p95 response time `< 300ms`.
* **AC-005:** Pengiriman request checkout yang sama persis (menggunakan Idempotency-Key yang sama) dalam waktu kurang dari 1 menit hanya akan menghasilkan **1 record transaksi** di PostgreSQL.
