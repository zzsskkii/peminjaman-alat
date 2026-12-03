# PRD — Peminjaman Alat (Sistem Peminjaman Alat Sekolah)

| | |
|---|---|
| **Produk** | Sistem Inventaris / Peminjaman Alat — SMK TI Airlangga |
| **Status** | Prototipe yang sudah berjalan. PRD ini mencatat apa yang sudah dibangun per commit `340a6b0` (2026-02-28) dan apa yang masih kurang. |
| **Stack** | Laravel 12 (PHP 8.2+), MySQL, Blade + JavaScript biasa, antrean (queue) database, Pest untuk pengujian |
| **Bahasa UI** | Bahasa Indonesia |

---

## 1. Masalah

Siswa meminjam peralatan sekolah bersama, seperti laptop, proyektor LCD, remote, kabel HDMI, dan speaker. Pencatatan di kertas atau mengandalkan ingatan menimbulkan masalah:

- barang tidak dikembalikan di akhir hari, dan tidak ada catatan siapa yang membawanya;
- tidak ada tampilan langsung berapa jumlah tiap barang yang tersedia;
- petugas menghabiskan waktu untuk mencatat peminjaman dan pengembalian secara manual.

## 2. Tujuan

Menyediakan kios mandiri tempat siswa meminjam dan mengembalikan alat dengan men-tap kartu pelajar, serta halaman admin untuk menyetujui pinjaman, mengelola stok, dan memproses pengembalian.

### Ukuran keberhasilan (usulan)

- Setiap pinjaman terhubung ke satu kartu siswa dan memiliki batas waktu pengembalian.
- Stok tersedia yang tampil di kios selalu sama dengan barang yang benar-benar ada di rak.
- Pinjaman yang terlambat ditandai otomatis dan siswa menerima pengingat.
- Satu kali peminjaman atau pengembalian di kios selesai dalam waktu kurang dari 30 detik.

## 3. Pengguna

| Persona | Deskripsi | Akses |
|---|---|---|
| **Siswa** | Meminjam dan mengembalikan alat di kios menggunakan kartu RFID/NFC. | Halaman kios publik `/`, dikenali hanya dari UID kartu |
| **Admin / petugas** | Menyetujui pinjaman, mengelola katalog barang, memproses pengembalian secara manual. | `/admin/*`, email + password, `users.is_admin = true` |

## 4. Cakupan: yang sudah ada saat ini

### 4.1 Kios — alur peminjaman (`/?mode=borrow`)

1. Kios menampilkan semua **barang aktif** beserta stok tersedianya. Gambar barang dipilih berdasarkan nama barang (laptop, proyektor, HDMI/kabel, remote, speaker/audio, selain itu ikon umum).
2. Siswa men-tap kartunya. Pembaca kartu mengetikkan UID ke kolom input yang otomatis fokus lalu menekan Enter. → `POST /tap-card` dengan `mode=borrow`.
3. Sistem memeriksa:
   - kartu milik siswa yang **aktif**; jika tidak, 404 "Kartu tidak terdaftar atau siswa tidak aktif";
   - siswa **tidak punya pinjaman aktif** (status `borrowed` atau `overdue` dan tidak ditolak); jika punya, 422 yang meminta siswa pindah ke mode Kembalikan.
4. Siswa memilih satu atau lebih barang beserta jumlahnya, menambahkan catatan (opsional), lalu mengirim. → `POST /loans/borrow`.
5. Dalam satu transaksi database dengan penguncian baris (row lock) pada barang:
   - setiap barang harus aktif dan `available_stock`-nya cukup;
   - `available_stock` langsung dikurangi;
   - dibuat sebuah `Loan` dengan `status=borrowed` dan `approval_status=pending`, serta satu `LoanItem` per barang.
6. **Batas waktu:** pukul 16.00 pada hari peminjaman. Jika meminjam setelah pukul 16.00, batasnya pukul 16.00 keesokan harinya.

**Aturan:** seorang siswa hanya boleh memiliki **satu pinjaman aktif** dalam satu waktu.

### 4.2 Kios — alur pengembalian (`/?mode=return`)

1. Siswa men-tap kartunya. → `POST /tap-card` dengan `mode=return`. Sistem mengembalikan pinjaman aktif siswa beserta sisa jumlah tiap barang.
2. Siswa memilih barang yang dikembalikan. Pengembalian sebagian diperbolehkan. → `POST /loans/return-items`.
3. Dalam satu transaksi:
   - jumlah yang dikembalikan tidak boleh melebihi sisa yang masih dipinjam;
   - `available_stock` ditambah dan `loan_items.returned_quantity` diperbarui;
   - jika semua barang sudah kembali, pinjaman menjadi `returned` dengan `return_method=tap_card`. Jika belum, status tetap `borrowed`, atau menjadi `overdue` jika sudah lewat batas waktu.

### 4.3 Admin — autentikasi

- `GET/POST /admin/login`. Hanya pengguna dengan `is_admin = true` yang bisa masuk. Sesi menggunakan "remember me".
- Middleware `auth` + `admin` (`EnsureAdmin`) melindungi semua rute admin lainnya. Pengguna non-admin mendapat 403.
- `POST /admin/logout`.

### 4.4 Admin — dashboard utama (`/admin/dashboard`)

- **Kartu statistik:** total siswa, total barang, pinjaman aktif, pinjaman terlambat.
- **Pengelolaan barang (CRUD):**
  - Tambah atau ubah: nama, kategori (dari kategori aktif), total stok (≥ 1), status aktif.
  - **Kode barang dibuat otomatis**: 3 huruf pertama kategori ditambah 3 digit nomor urut (misalnya `LAP-001`). Kode dibuat ulang jika kategori diganti.
  - Saat mengubah barang, total stok tidak boleh kurang dari jumlah yang sedang dipinjam. `available_stock` dihitung ulang.
  - Penghapusan ditolak, dengan pesan kesalahan, jika barang pernah tercatat dalam data peminjaman (FK `restrictOnDelete`).
- **Tabel pinjaman aktif** (10 terbaru):
  - Ubah status persetujuan: `pending` → `approved` / `rejected`.
  - **Tolak** mengembalikan semua stok yang masih dipinjam dan menutup pinjaman (`status=returned`, `return_method=manual`). Pinjaman yang sudah ditolak tidak bisa diubah lagi.
  - **Hapus** mengembalikan stok yang masih dipinjam, lalu menghapus pinjaman beserta barang-barangnya.

### 4.5 Admin — dashboard pengembalian (`/admin/returns`)

- **Antrean pengembalian:** semua pinjaman aktif dengan `approval_status=approved`.
- **Proses pengembalian:** satu klik menandai semua barang yang masih dipinjam sebagai sudah kembali, mengembalikan stok, dan menutup pinjaman dengan `return_method=manual`. Hanya pinjaman yang sudah disetujui yang bisa diproses.
- **Statistik:** jumlah antrean, pengembalian hari ini, pinjaman aktif yang masih menunggu persetujuan.
- **Riwayat:** 15 pinjaman terakhir yang sudah dikembalikan.

### 4.6 Deteksi keterlambatan dan pengingat

- Perintah `loans:send-return-reminders` dijalankan **setiap 5 menit** oleh scheduler.
- Perintah ini mencari pinjaman dengan `status=borrowed` yang sudah melewati `due_at` dan belum diberi notifikasi. Untuk setiap pinjaman, status diubah menjadi `overdue`, `wa_notified_at` diisi, lalu `SendLoanReturnReminderJob` dimasukkan ke antrean.
- Job tersebut mengirim **pengingat WhatsApp**. **Saat ini masih simulasi:** job hanya menulis log. Job mencatat peringatan jika siswa tidak punya nomor WhatsApp.
- Setiap pinjaman paling banyak menerima satu pengingat.

### 4.7 Model data

```
students ──< loans ──< loan_items >── items >── item_categories
users (admin, ditandai is_admin)
```

| Tabel | Kolom utama |
|---|---|
| `students` | `student_number` (unik), `card_uid` (unik), `name`, `class_name`, `whatsapp_number`, `is_active` |
| `item_categories` | `name` (unik), `is_active` |
| `items` | `code` (unik), `name`, `category` (teks lama), `category_id`, `stock`, `available_stock`, `is_active` |
| `loans` | `student_id`, `borrowed_at`, `due_at`, `returned_at`, `status` (borrowed/returned/overdue), `approval_status` (pending/approved/rejected), `return_method` (tap_card/manual), `wa_notified_at`, `notes` |
| `loan_items` | `loan_id`, `item_id`, `quantity`, `returned_quantity`, `condition_on_return` (belum dipakai); unik (`loan_id`, `item_id`) |

### 4.8 Data awal (seeder)

Akun admin, 5 kategori (Laptop, LCD, Kabel, Remote, Audio), contoh siswa dengan kartu `CARD-00x`, contoh barang, dan contoh pinjaman.

## 5. Kekurangan dan masalah yang diketahui

Ditemukan dengan membaca kode. Diurutkan berdasarkan dampaknya terhadap kebenaran data dan keamanan.

### 5.1 Bug

| # | Masalah | Lokasi | Dampak |
|---|---|---|---|
| B1 | **Zona waktu dipatok ke `UTC`** di `config/app.php`. Batas waktu pukul 16.00 dihitung dalam UTC, yang berarti pukul 23.00 WIB. | `config/app.php`, `LoanFlowController::resolveDueAt` | Batas waktu dan pengingat keterlambatan mundur 7 jam. Waktu di halaman admin ditampilkan dalam UTC. |
| B2 | `storeBorrow` hanya memeriksa pinjaman dengan `status=borrowed`, tidak termasuk `overdue`. | `LoanFlowController::storeBorrow` | Dengan memanggil API secara langsung, siswa yang pinjamannya **terlambat** bisa membuat pinjaman kedua. UI kios terlindungi oleh `tapCard`, tetapi API-nya tidak. |
| B3 | Pengembalian lewat kios tidak memeriksa `approval_status`, sedangkan pengembalian manual oleh admin mewajibkan status `approved`. | `returnItems` vs `processReturn` | Aturannya tidak konsisten: pinjaman yang masih menunggu persetujuan bisa dikembalikan di kios, tetapi tidak bisa diproses oleh admin. |
| B4 | Penolakan dan penghapusan pinjaman mengubah stok di luar transaksi database. | `AdminAuthController::updateLoan`, `destroyLoan` | Jika terjadi kegagalan di tengah proses, jumlah stok bisa menjadi salah. |
| B5 | Migration `add_photo_path_to_items_table` kosong. | migration `2026_02_12_105954` | Migration tidak berguna. Foto barang ditebak dari nama barang. |

### 5.2 Kekurangan fitur

| # | Kekurangan |
|---|---|
| G1 | **Belum ada halaman kelola siswa.** Siswa dan UID kartu hanya bisa ditambahkan lewat seeder atau langsung ke database. |
| G2 | **Belum ada halaman kelola kategori.** Kategori hanya berasal dari seeder. |
| G3 | **Persetujuan hanya formalitas.** Stok sudah dipesan dan siswa sudah membawa barang sebelum ada persetujuan. Arti "pending" dan "approved" perlu diputuskan (lihat §7). |
| G4 | Dashboard admin hanya menampilkan **10 pinjaman aktif terbaru**. Tidak ada paginasi, pencarian, atau filter, sehingga pinjaman lama yang masih pending bisa terlewat. |
| G5 | **Pengingat WhatsApp masih kerangka.** Belum terhubung ke gateway. Hanya satu pengingat per pinjaman, tanpa tindak lanjut. |
| G6 | Belum ada riwayat atau laporan per siswa maupun per barang, dan belum ada fitur ekspor. |
| G7 | Kolom `condition_on_return` sudah ada tetapi tidak pernah diisi. Belum ada pencatatan kerusakan atau kehilangan. |
| G8 | Status terlambat hanya diperbarui jika scheduler **dan** queue worker berjalan. Keduanya belum didokumentasikan. |
| G9 | README masih bawaan Laravel. Belum ada petunjuk instalasi atau deployment. |

### 5.3 Keamanan dan operasional

| # | Masalah |
|---|---|
| S1 | Endpoint kios **publik dan tanpa autentikasi**. Siapa pun yang tahu atau bisa menebak UID kartu dapat meminjam atas nama siswa tersebut. Pertimbangkan pembatasan berdasarkan token perangkat kios atau IP, serta rate limiting pada `/tap-card`. |
| S2 | Seeder membuat akun admin bawaan dengan password yang sudah diketahui (`admin12345`). Password ini wajib diganti saat dipakai di produksi. |
| S3 | Pengujian hanya berupa contoh test bawaan. Logika peminjaman, pengembalian, dan stok belum diuji. |

## 6. Kebutuhan untuk iterasi berikutnya (usulan)

**P0: kebenaran data**
1. Atur zona waktu aplikasi ke `Asia/Jakarta`, atau buat agar bisa dikonfigurasi, lalu periksa logika batas waktu (B1).
2. Tolak peminjaman jika siswa punya pinjaman aktif apa pun, baik `borrowed` maupun `overdue` (B2).
3. Bungkus perubahan stok saat menolak dan menghapus pinjaman dalam transaksi (B4).
4. Tambahkan feature test Pest untuk peminjaman, pengembalian sebagian, pengembalian penuh, penolakan, penghapusan, dan batas stok.

**P1: fitur inti admin**
5. CRUD siswa, termasuk pendaftaran UID kartu dan aktivasi/nonaktifkan siswa (G1).
6. CRUD kategori (G2).
7. Putuskan model persetujuan dan terapkan secara sama di alur kios dan admin (G3, B3).
8. Paginasi dan filter untuk pinjaman aktif dan riwayat (G4).

**P2: pengingat dan laporan**
9. Integrasi gateway WhatsApp yang sebenarnya dengan jadwal pengingat yang bisa diatur (G5).
10. Riwayat pinjaman, laporan, dan ekspor CSV (G6).
11. Pencatatan kondisi barang saat dikembalikan (G7).
12. Pengamanan kios: autentikasi perangkat dan rate limiting (S1).
13. README proyek dengan petunjuk instalasi, scheduler, dan queue worker (G8, G9).

## 7. Pertanyaan terbuka

1. **Arti persetujuan:** apakah admin harus menyetujui **sebelum** siswa membawa barang, atau persetujuan hanya pemeriksaan setelahnya? Ini menentukan apakah stok perlu dipesan selama pinjaman masih pending.
2. **Batas waktu:** apakah pukul 16.00 berlaku tetap untuk semua barang dan semua hari? Bagaimana dengan akhir pekan, hari libur, atau pinjaman beberapa hari, misalnya laptop untuk proyek?
3. **Satu pinjaman per siswa:** apakah siswa boleh menambah barang ke pinjaman yang sedang berjalan tanpa mengembalikan dulu?
4. **Kebijakan pengingat:** siapa yang diingatkan (siswa, orang tua, wali kelas)? Seberapa sering, dan apakah perlu eskalasi ke admin?
5. **Perangkat kartu:** model pembaca kartu apa yang dipakai? Apakah bekerja seperti keyboard (asumsi saat ini)?

## 8. Di luar cakupan (saat ini)

- Aplikasi mobile
- Dukungan banyak sekolah (multi-tenant)
- Reservasi barang untuk tanggal mendatang
- Denda atau sanksi
