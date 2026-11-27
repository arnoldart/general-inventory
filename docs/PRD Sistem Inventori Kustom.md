# PRD: Sistem Inventori Kustom

Nov 18, 2026 · @waduh

## 1. Ringkasan Eksekutif

Sistem ini membiarkan tiap bisnis mengatur sendiri cara stoknya dikelola, tanpa perlu aplikasi baru untuk setiap jenis bisnis. Tujuan proyek: portofolio untuk melamar kerja sekaligus fondasi produk yang bisa dipakai bisnis sungguhan.

**Problem Statement.** Apotek, gudang distributor, dan toko retail butuh atribut item, satuan, aturan keluar stok, dan alert yang berbeda, tetapi kebanyakan aplikasi inventori memaksa satu pola baku.

**Proposed Solution.** Satu engine inventori multi-tenant yang konfigurasinya disimpan sebagai metadata (field kustom, satuan, metode FIFO/FEFO, lokasi, aturan alert), dengan empat template sebagai titik awal: Apotek, Gudang Distributor, Toko Retail, dan Kosong.

**Success Criteria (KPI).**

- Tenant baru dari template sampai transaksi stok pertama dalam 10 menit atau kurang.
- Keempat template berjalan di engine yang sama tanpa perubahan kode.
- Pengeluaran stok FIFO/FEFO benar di 100% dari minimal 20 skenario uji otomatis.
- Daftar 1.000 item tampil dalam 500 ms atau kurang (p95) di lingkungan demo.
- Cakupan test logika stok (ledger, FIFO/FEFO, konversi satuan) minimal 80%.

## 2. Pengalaman Pengguna dan Fungsionalitas

### Persona

| Persona | Peran | Kebutuhan utama |
| --- | --- | --- |
| Pemilik/Admin bisnis | Mengatur sistem | Menyesuaikan field, satuan, metode stok, dan alert dengan cara kerja bisnisnya |
| Staf gudang/apotek | Operator harian | Mencatat penerimaan dan pengeluaran dengan cepat dan minim salah |
| Manajer | Pengawas | Melihat stok, alert, dan riwayat pergerakan |
| Perekrut/reviewer | Penilai portofolio | Mencoba demo tanpa mendaftar dan melihat perbedaan antar template |

### User Story dan Acceptance Criteria

**US-01 Pilih template.** Sebagai pemilik bisnis, saya ingin memilih template saat mendaftar agar langsung punya konfigurasi awal yang sesuai.

- Tersedia 4 template: Apotek, Gudang Distributor, Toko Retail, Kosong.
- Tenant baru terbentuk dengan field, satuan, dan metode stok default dari template.
- Semua konfigurasi bisa diubah setelah tenant dibuat.

**US-02 Field kustom.** Sebagai admin, saya ingin mendefinisikan field item sendiri agar data item sesuai bisnis saya.

- Tipe field: teks, angka, tanggal, dropdown, boolean; tiap field bisa wajib atau opsional.
- Form tambah/ubah item dirender dari definisi field, tanpa migrasi database.
- Server menolak data yang tidak sesuai tipe atau melanggar aturan wajib.
- Field yang sudah terpakai tidak dihapus permanen, hanya diarsipkan.

**US-03 Satuan dan konversi.** Sebagai admin, saya ingin mengatur satuan bertingkat agar transaksi bisa memakai satuan yang dipakai di lapangan.

- Satu satuan dasar per item, satuan turunan punya faktor konversi bilangan bulat (contoh: 1 karton = 12 box = 120 strip).
- Transaksi boleh memakai satuan mana pun, stok selalu tersimpan dalam satuan dasar.

**US-04 Metode keluar stok.** Sebagai admin, saya ingin memilih FIFO atau FEFO agar pengeluaran stok mengikuti aturan bisnis saya.

- Pengeluaran memilih batch otomatis sesuai metode terpilih.
- Pada FEFO, batch yang sudah kedaluwarsa tidak dipilih secara otomatis.
- Stok tidak boleh menjadi negatif kecuali diizinkan di konfigurasi tenant.

**US-05 Penerimaan barang.** Sebagai staf, saya ingin mencatat penerimaan barang agar stok bertambah dengan jejak yang jelas.

- Dokumen berisi baris item, jumlah, satuan, dan field batch/kedaluwarsa jika diaktifkan.
- Setiap baris menghasilkan entri ledger.
- Dokumen yang sudah diposting tidak bisa diubah; koreksi lewat dokumen penyesuaian.

**US-06 Pengeluaran barang.** Sebagai staf, saya ingin mencatat pengeluaran barang agar stok berkurang secara akurat.

- Dua pengeluaran bersamaan pada batch yang sama tidak membuat stok negatif (diuji dengan tes konkurensi).
- Setiap entri ledger memuat referensi dokumen, pengguna, dan waktu.

**US-07 Lokasi sederhana.** Sebagai admin, saya ingin membuat daftar lokasi (rak/zona) agar tahu barang tersimpan di mana.

- MVP: satu gudang dengan daftar lokasi datar; stok dicatat per item, batch, dan lokasi.

**US-08 Alert.** Sebagai manajer, saya ingin diberi tahu stok menipis dan barang mendekati kedaluwarsa agar bisa bertindak lebih awal.

- Admin menentukan ambang stok minimum per item dan jumlah hari sebelum kedaluwarsa.
- Daftar alert tampil di dashboard dan terurut berdasarkan tingkat urgensi.

**US-09 Laporan stok.** Sebagai manajer, saya ingin melihat stok saat ini dan kartu stok agar bisa menelusuri pergerakan.

- Stok saat ini dihitung dari ledger dan bisa difilter per item, lokasi, dan field kustom.
- Kartu stok per item menampilkan semua pergerakan berurutan.
- Daftar bisa diekspor ke CSV.

**US-10 Role dan akses.** Sebagai pemilik, saya ingin membatasi hak akses staf agar konfigurasi tidak berubah sembarangan.

- Tiga role: Owner, Admin, Staf; staf tidak bisa mengubah konfigurasi.
- Setiap query dibatasi ke tenant pengguna, data antar tenant tidak pernah tercampur.

**US-11 Demo publik.** Sebagai perekrut, saya ingin membuka demo dengan data contoh agar bisa menilai tanpa mendaftar.

- Akun demo tersedia untuk tiap template, berisi data contoh.
- Data demo bisa direset ke kondisi awal.
- README menjelaskan keputusan desain (JSONB, ledger, konkurensi).

### Non-Goals

Tidak dibangun pada MVP:

- Integrasi POS, e-commerce, atau akuntansi.
- Pemindai barcode berbasis perangkat keras dan aplikasi mobile native.
- Alur approval dokumen dan transfer antar gudang.
- Hierarki lokasi bertingkat dan metode LIFO/rata-rata.
- Mesin aturan umum (kondisi dan aksi bebas) dan notifikasi email/WhatsApp.
- Billing langganan, pembayaran, dan fitur berbasis AI.

## 3. Cakupan MVP (2-4 minggu)

MVP membuktikan satu hal: satu engine yang sama melayani apotek, distributor, dan toko retail hanya lewat konfigurasi. Rencana ini berasumsi dikerjakan satu orang selama 4 minggu; jika waktu memendek, fitur dipotong dari kolom "Ditunda" di bawah, bukan kualitasnya.

| Fitur | Di MVP | Catatan / ditunda ke |
| --- | --- | --- |
| Auth, multi-tenant, 3 role (Owner, Admin, Staf) | Ya |  |
| 4 template bisnis | Ya | Template baru lewat editor: v2.0 |
| Field kustom (teks, angka, tanggal, dropdown, boolean) | Ya | Field relasi antar item: v2.0 |
| Satuan bertingkat dan konversi | Ya |  |
| Metode keluar stok FIFO dan FEFO | Ya | LIFO dan rata-rata: v1.1 |
| Penerimaan, pengeluaran, penyesuaian (ledger) | Ya | Stock opname penuh: v1.1 |
| Lokasi datar dalam satu gudang | Ya | Hierarki dan multi-gudang: v1.1 |
| Alert stok minimum dan mendekati kedaluwarsa (dashboard) | Ya | Notifikasi email/WhatsApp: v2.0 |
| Laporan stok, kartu stok, ekspor CSV | Ya | Laporan dengan kolom kustom: v1.1 |
| Demo publik, data contoh, README arsitektur | Ya |  |
| Approval dokumen, transfer antar gudang | Tidak | v1.1 |
| Mesin aturan umum (kondisi dan aksi bebas) | Tidak | v2.0 |

### Urutan pengerjaan

1. **Minggu 1, fondasi.** Skema database, auth, isolasi tenant (`tenant_id` di semua query), CRUD item dengan field kustom (US-01, US-02, US-10).
2. **Minggu 2, inti stok.** Satuan dan konversi, ledger, penerimaan, pengeluaran FIFO/FEFO, tes konkurensi (US-03 sampai US-06).
3. **Minggu 3, operasional.** Lokasi, alert, laporan stok, kartu stok, ekspor CSV, dokumen penyesuaian (US-07 sampai US-09).
4. **Minggu 4, poles.** Empat template, data demo, deployment, README, perbaikan bug (US-01, US-11).

Jalur 2 minggu: kerjakan minggu 1 dan 2 saja, dengan template Apotek dan Gudang Distributor; sisanya ditunda.

### Definisi selesai MVP

- Kelima KPI di Ringkasan Eksekutif terpenuhi.
- Seluruh acceptance criteria US-01 sampai US-11 lulus.
- Demo online dapat dibuka tanpa registrasi dan README menjelaskan keputusan desain.

## 4. Spesifikasi Teknis

### Ikhtisar arsitektur

Frontend Next.js memanggil REST API Go, dan PostgreSQL menyimpan data inti secara relasional serta atribut dinamis sebagai JSONB. Backend menjadi sumber kebenaran skema field: frontend mengambil definisi field lewat API lalu merender form dan kolom tabel dari situ.

&#91;embedded content: arsitektur · 3 lapisan\]

Frontend hanya merender; aturan field dan semua perubahan stok dijalankan di API Go, lalu ditulis ke PostgreSQL.

### Stack

| Lapisan | Pilihan | Alasan |
| --- | --- | --- |
| Frontend | Next.js, TypeScript, TanStack Table, React Hook Form | Form dan tabel dibangun dari konfigurasi |
| Backend | Go, router chi, pgx + sqlc, golang-migrate | Transaksi stok dan konkurensi yang rapi, query bertipe aman |
| Database | PostgreSQL dengan JSONB | Atribut dinamis tetap bisa di-index dan di-query |
| Auth | JWT akses + refresh token | `tenant_id` dan role dibawa di token |
| Deploy | Docker; hosting TBD | Belum ditentukan |

### Model data inti

| Tabel | Fungsi |
| --- | --- |
| `tenants`, `users`, `memberships` | Bisnis, pengguna, dan role per tenant |
| `workspace_config` | Metode keluar stok, izin stok negatif, hari peringatan kedaluwarsa |
| `field_definitions` | Nama, tipe, wajib/opsional, status arsip |
| `items` | Atribut inti, kolom `attributes` (JSONB), ambang stok minimum |
| `units`, `unit_conversions` | Satuan dasar dan turunan beserta faktor konversi |
| `locations` | Daftar lokasi datar |
| `batches` | Batch per item: kode dan tanggal kedaluwarsa |
| `documents`, `document_lines` | Penerimaan, pengeluaran, penyesuaian (draft atau diposting) |
| `stock_ledger` | Setiap pergerakan stok, hanya bisa ditambah |
| `stock_balances` | Saldo per item, batch, lokasi untuk daftar stok yang cepat |

### Keputusan desain utama

- **Ledger append-only.** Stok saat ini diturunkan dari ledger; koreksi berupa entri baru, tidak pernah mengubah entri lama, sehingga jejak audit ikut terbentuk.
- **Saldo dalam transaksi yang sama.** `stock_balances` diperbarui satu transaksi dengan ledger agar daftar stok memenuhi target 500 ms.
- **Konkurensi.** Pengeluaran berjalan dalam transaksi dengan `SELECT ... FOR UPDATE` pada baris saldo batch yang dipilih.
- **Kuantitas bilangan bulat.** Semua jumlah disimpan sebagai bilangan bulat dalam satuan dasar, tanpa pecahan desimal, agar tidak ada selisih pembulatan.
- **Validasi field dinamis.** Server memvalidasi `attributes` terhadap `field_definitions`; frontend hanya mencerminkan definisi yang sama.
- **Isolasi tenant.** Kolom `tenant_id` ada di setiap tabel dan setiap query menyaringnya dari token.

### Titik integrasi

- REST API JSON (`/api/v1`) dengan dokumentasi OpenAPI.
- PostgreSQL sebagai satu-satunya penyimpanan data; auth memakai JWT.
- Tidak ada integrasi pihak ketiga di MVP.

### Keamanan dan privasi

- Password di-hash dengan argon2id atau bcrypt; access token berumur pendek, refresh token dirotasi.
- Role diperiksa di server, bukan hanya disembunyikan di UI.
- Tes otomatis memastikan tenant A tidak dapat membaca atau mengubah data tenant B.
- Query memakai parameter (sqlc) untuk mencegah SQL injection; login dibatasi dengan rate limit.
- Data yang disimpan terbatas pada nama, email, dan data inventori; data demo sepenuhnya fiktif.

### Strategi pengujian

- Unit test: FIFO/FEFO, konversi satuan, validasi field (target cakupan 80%).
- Tes integrasi dengan PostgreSQL sungguhan di Docker: konkurensi pengeluaran dan isolasi tenant.
- Tes performa ringan: seed 1.000 item lalu ukur p95 daftar item.

## 5. Risiko dan Roadmap

### Rollout bertahap

MVP membuktikan konsep dalam 4 minggu, v1.1 memperdalam kustomisasi, dan v2.0 membuka otomasi serta kustomisasi tanpa batas. Gerbang antar fase di bawah ini adalah usulan dan bisa diubah.

&#91;embedded content: roadmap · 3 fase, 2 gerbang\]

Belum ada tanggal untuk v1.1 dan v2.0; keduanya baru dijadwalkan setelah gerbang sebelumnya lulus.

- **MVP (minggu 1-4).** Cakupan di bagian 3. Gerbang: semua KPI dan acceptance criteria lulus, demo online dapat dibuka.
- **v1.1.** Hierarki lokasi dan multi-gudang, LIFO dan rata-rata, approval dokumen, transfer antar gudang, stock opname penuh, laporan dengan kolom kustom. Gerbang: minimal satu pengguna nyata mencoba dan memberi umpan balik.
- **v2.0.** Mesin aturan umum, notifikasi email/WhatsApp, editor template, field relasi antar item, dan penagihan langganan jika dilanjutkan sebagai produk. Gerbang: keputusan untuk meneruskan sebagai produk nyata.

### Risiko teknis

| Risiko | Dampak | Mitigasi |
| --- | --- | --- |
| Scope melebar melebihi 4 minggu | MVP terlambat | Cakupan dikunci di bagian 3; potong dari kolom "Ditunda"; ada jalur 2 minggu |
| Race condition pada pengeluaran stok | Stok negatif atau salah | Transaksi dengan `SELECT ... FOR UPDATE`; tes konkurensi wajib lulus |
| Validasi field dinamis rumit | Data rusak di JSONB | Hanya 5 tipe field; validasi di server; field terpakai diarsipkan, bukan dihapus |
| Query JSONB melambat saat data tumbuh | KPI 500 ms gagal | Index GIN hanya untuk field yang difilter; ukur p95 sejak minggu 2 |
| Kebocoran data antar tenant | Fatal bagi kepercayaan | `tenant_id` di semua query; tes isolasi otomatis; row-level security di v1.1 |
| Go masih baru bagi pengembang | Jadwal bergeser | Pakai router sederhana dan sqlc, hindari framework berat; sisakan buffer di minggu 4 |
| Demo publik disalahgunakan | Data demo rusak | Reset data demo berkala, batasi ukuran input, rate limit |

### Pertanyaan terbuka

- Hosting dan domain demo: TBD.
- Dikerjakan sendiri atau tim: diasumsikan sendiri.
- Bahasa antarmuka: hanya Indonesia, atau juga Inggris agar perekrut internasional bisa menilai?
