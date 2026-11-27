# PRD: Desain UI/UX & Sistem Komponen — Sistem Inventori Kustom (`gi.fig`)

27 Nov 2026 · Dokumen Spesifikasi Desain Antarmuka (OpenPencil → Next.js Handoff)  
Referensi Induk: [PRD Sistem Inventori Kustom.md](./PRD%20Sistem%20Inventori%20Kustom.md) · [DESIGN.md](./DESIGN.md) · Target File Desain: [`gi.fig`](../gi.fig)

---

## 1. Executive Summary

- **Problem Statement**: Dokumen [DESIGN.md](./DESIGN.md) saat ini hanya mendefinisikan komponen halaman *marketing* bergaya editorial (Claude.com), sementara [PRD Sistem Inventori Kustom.md](./PRD%20Sistem%20Inventori%20Kustom.md) menuntut antarmuka aplikasi SaaS multi-tenant padat data (form dari 5 tipe *field* dinamis, konversi satuan bertingkat, alokasi batch FIFO/FEFO, dan tabel 1.000+ item) dalam 2 bahasa tanpa adanya spesifikasi layar maupun pustaka komponen di [`gi.fig`](../gi.fig).
- **Proposed Solution**: Membangun sistem desain terstruktur (Design Tokens, Master Components yang dipetakan 1:1 ke **Tailwind CSS + Radix UI / shadcn/ui + Lucide Icons**, serta spesifikasi seluruh layar produk & halaman demo publik dwibahasa **ID/EN**) secara menyeluruh di dalam file OpenPencil [`gi.fig`](../gi.fig), memadukan *Landing/Demo Switcher* bergaya editorial penuh dengan *App Workspace* **Warm Cream** (`#faf9f5`) ber-sidebar **Dark Navy** (`#181715`).
- **Success Criteria**:
  1. **100% Cakupan Kebutuhan Fungsional MVP**: Seluruh 11 *User Story* (`US-01` s.d. `US-11`) pada PRD induk memiliki *frame* layar lengkap beserta *state* utama (*default, empty, loading, validation error, posted/locked*) di [`gi.fig`](../gi.fig).
  2. **100% Kepatuhan Design Token & Kontras WCAG 2.2 AA**: Pemeriksaan otomatis melalui `open-pencil/lint` (`preset: "strict"` dan `"accessibility"`) menghasilkan **0 pelanggaran** `no-hardcoded-colors`, `color-contrast` ($\ge 4.5:1$ teks normal, $\ge 3.0:1$ komponen UI/teks besar), dan `min-text-size` ($\ge 12\text{ px}$).
  3. **0 Kerusakan Tata Letak & Tumpang Tindih**: Pemeriksaan `open-pencil/analyze_overlaps` menghasilkan **0 temuan** berstatus `critical` atau `major` di seluruh halaman dan *breakpoint* (`1440px`, `768px`, `390px`), termasuk saat teks diuji dengan panjang bahasa Indonesia dan Inggris (toleransi ekspansi teks $+30\%$).
  4. **Efisiensi Alur Perekrut & Onboarding**: Alur klik dari *Landing / Demo Switcher* hingga masuk ke *Dashboard* akun demo terisi data membutuhkan **$\le 2$ klik**, dan alur *Wizard Buat Tenant Baru* hingga layar transaksi penerimaan pertama terdiri dari **$\le 4$ layar berurutan**.
  5. **100% Kesiapan Handoff ke Frontend Stack**: Ekspor variabel menggunakan `open-pencil/design_to_tokens` (`format: "tailwind"`) berjalan tanpa *error* (`0 unresolved token issues`), dan setiap *master component* di `gi.fig` memiliki pemetaan eksplisit ke komponen `shadcn/ui` + `Radix UI` + `Lucide Icons`.

---

## 2. User Experience & Functionality

### User Personas

| Persona | Peran | Konteks Penggunaan UI | Kebutuhan Spesifik Desain |
| --- | --- | --- | --- |
| **Perekrut / Reviewer Portofolio** (Lokal & Internasional) | Penilai kualitas produk & desain | Desktop (`1440px`) atau Mobile (`390px`), ingin menilai dalam $< 3$ menit tanpa registrasi | *Landing page* editorial yang berkarakter, *switcher* bahasa **ID/EN** instan, pembanding visual 4 template bisnis, dan tombol 1-klik masuk akun demo |
| **Pemilik / Admin Bisnis** (`Owner`, `Admin`) | Konfigurator workspace | Mayoritas Desktop (`1440px`) | Antarmuka pengaturan metadata (*field* kustom, hierarki satuan bulat, metode FIFO/FEFO, lokasi, ambang *alert*) yang jelas dampaknya terhadap form transaksi |
| **Staf Gudang / Apotek** (`Staf`) | Operator transaksi harian | Desktop kasir/gudang (`1440px`) & Tablet lorong rak (`768px`) | Form penerimaan/pengeluaran dengan fokus *keyboard* yang jelas, kalkulasi konversi satuan *real-time*, penanda batch FEFO otomatis, dan blokir aksi konfigurasi |
| **Manajer Operasional** (`Admin` / `Owner`) | Pengawas stok & audit | Desktop (`1440px`) & Mobile (`390px`) | Hierarki visual *alert* berdasarkan tingkat urgensi, tabel stok 1.000+ baris yang tetap terbaca (angka `tabular-nums`), kartu stok *append-only*, dan ekspor CSV |
| **Frontend Engineer** (Pelaksana Handoff) | Pengembang Next.js | Membuka [`gi.fig`](../gi.fig) di OpenPencil & mengekstrak token/JSX | Penamaan *layer*, *Auto-Layout*, *variants*, dan variabel warna/tipografi/jarak yang selaras 1:1 dengan Tailwind CSS & `shadcn/ui` |

---

### User Stories & Acceptance Criteria

#### US-UI-01: Sistem Token & Fondasi Visual Editorial-SaaS
> *As a Frontend Engineer / Designer, I want all colors, typography, spacing, and border radii defined as bound OpenPencil Variables in `gi.fig` so that the design system enforces `DESIGN.md` consistently and exports directly to Tailwind CSS tokens.*

**Acceptance Criteria:**
- Koleksi variabel warna di `gi.fig` memuat seluruh palet `DESIGN.md` tanpa *light/dark toggle* di MVP:
  - **Surfaces & Borders**: `canvas` (`#faf9f5`), `surface-soft` (`#f5f0e8`), `surface-card` (`#efe9de`), `surface-cream-strong` (`#e8e0d2`), `surface-dark` (`#181715`), `surface-dark-elevated` (`#252320`), `surface-dark-soft` (`#1f1e1b`), `hairline` (`#e6dfd8`), `hairline-soft` (`#ebe6df`).
  - **Brand & Accents**: `primary` (`#cc785c`), `primary-active` (`#a9583e`), `primary-disabled` (`#e6dfd8`), `accent-teal` (`#5db8a6`), `accent-amber` (`#e8a55a`).
  - **Text**: `ink` (`#141413`), `body-strong` (`#252523`), `body` (`#3d3d3a`), `muted` (`#6c6a64`), `muted-soft` (`#8e8b82`), `on-primary` (`#ffffff`), `on-dark` (`#faf9f5`), `on-dark-soft` (`#a09d96`).
  - **Semantic**: `success` (`#5db872`), `warning` (`#d4a017`), `error` (`#c64545`).
- Skala tipografi menggunakan substitusi *open-source* resmi dari `DESIGN.md`:
  - **Display / Judul Halaman**: `Cormorant Garamond` *weight* `400` (atau `500` sesuai panduan substitusi `DESIGN.md`) dengan *negative letter-spacing* (`-0.3px` s.d. `-1.5px`), tidak pernah *bold* (`700`).
  - **UI, Label, & Body**: `Inter` *weight* `400` dan `500`.
  - **Kode, SKU, Nomor Batch, & Angka Kuantitas Tabel**: `JetBrains Mono` *weight* `400` (`tabular-nums`) agar digit sejajar vertikal di tabel stok dan kartu stok.
- Skala jarak (*spacing*) berbasis kelipatan `4px` (`4, 8, 12, 16, 24, 32, 48, 96px`) dan skala *border-radius* (`4px` badge kecil, `6px` tombol inline, `8px` tombol utama/input/tab, `12px` kartu/panel, `16px` kontainer hero, `9999px` *pill*).
- `open-pencil/lint` dengan aturan `no-hardcoded-colors`, `consistent-spacing`, dan `consistent-radius` menghasilkan **0 error** pada halaman `01 · Foundations & Tokens` dan `02 · Component Library`.

#### US-UI-02: Pustaka Komponen Terpetakan ke `shadcn/ui` + `Radix UI` + `Lucide`
> *As a Frontend Engineer, I want reusable master components with explicit state variants in `gi.fig` so that every UI element maps cleanly to Radix UI / shadcn/ui primitives without ad-hoc styling.*

**Acceptance Criteria:**
- Tersedia minimal **18 master components** di halaman `02 · Component Library` yang seluruhnya memakai *Auto-Layout* (`0` grup statis pada `no-groups` lint):
  1. `Button` (`variant`: `primary-coral`, `secondary-cream`, `secondary-on-dark`, `destructive`, `ghost`, `icon-circular`; `state`: `default`, `active`, `disabled`, `focus`; tinggi standar `40px`, khusus `icon-circular` `36px` di desktop dan `44px` di mobile).
  2. `Input`, `NumberInput`, `Textarea` (tinggi `40px`, radius `8px`, border `1px #e6dfd8`, *focus ring* `3px` `#cc785c` alpha `15%`, state `error` dengan border `#c64545` + pesan validasi).
  3. `Select` / `Combobox` (untuk *custom field dropdown*, pemilih item, satuan, dan lokasi).
  4. `DatePicker` (untuk *custom field* tanggal & tanggal kedaluwarsa batch).
  5. `Switch` & `Checkbox` (untuk *custom field boolean* & izin stok negatif).
  6. `LanguageSwitcher` (toggle segmen `ID | EN` di *TopNav* publik dan *Header* aplikasi).
  7. `Badge` (`variant`: `neutral-cream`, `coral-highlight`, `fifo-fefo`, `stock-ok`, `stock-low`, `batch-expiring`, `batch-expired`, `doc-draft`, `doc-posted`, `field-archived`).
  8. `Tabs` / `CategoryTab` (inactive transparan teks `#6c6a64`, active `#efe9de` teks `#141413`, radius `8px`).
  9. `AppSidebarDark` (lebar `256px` desktop & `64px` *collapsed*, latar `#181715`, teks `#faf9f5` / `#a09d96`, indikator menu aktif `#252320` + aksen `#cc785c`, *tenant switcher*, badge role `Owner`/`Admin`/`Staf`, indikator mode demo).
  10. `DataTable` (header `#f5f0e8`, baris `#faf9f5`, border baris `1px #ebe6df`, *toolbar* pencarian + *filter chips* atribut kustom + tombol Ekspor CSV, *pagination*, *loading skeleton*, dan *empty state*).
  11. `DynamicFormRendererCard` (kontainer grup *field* inti + seksi *"Atribut Kustom Bisnis"* yang menampilkan 5 tipe input secara konsisten).
  12. `UnitConversionHelper` (komponen inline di baris transaksi yang menampilkan rumus konversi langsung, contoh: `Input: 2 Karton → Tersimpan: 240 Strip (Satuan Dasar)`).
  13. `BatchAllocationPreview` (panel/baris pratinjau batch otomatis FIFO/FEFO yang menampilkan kode batch, tgl kedaluwarsa, lokasi, saldo tersedia, serta penanda *skipped* untuk batch kedaluwarsa pada FEFO).
  14. `AlertBanner & AlertListItem` (kartu peringatan stok menipis & mendekati kedaluwarsa dengan indikator urgensi warna semantik).
  15. `KPICard` (latar `#efe9de`, radius `12px`, padding `24px`/`32px`, angka utama memakai `Cormorant Garamond` `36px` atau `JetBrains Mono` sesuai konteks metrik).
  16. `Dialog` / `AlertDialog` (konfirmasi posting dokumen *immutable* & konfirmasi reset data demo).
  17. `Sheet` / `Drawer` (panel geser kanan lebar `480px`–`560px` untuk detail item/form cepat).
  18. `Toast` (umpan balik sukses, error validasi server, dan konflik konkurensi pengeluaran stok).
- Seluruh ikon menggunakan set **Lucide Icons** pada ukuran konsisten (`16px` inline/tombol, `20px` navigasi, `24px` kartu empty/feature) dengan ketebalan garis `1.75px` atau `2px`.

#### US-UI-03: Landing Page Editorial & Demo Switcher Publik (`US-01`, `US-11`)
> *As a Recruiter / Portfolio Reviewer, I want to open a public landing page with a bilingual switcher and launch pre-populated demo workspaces for all 4 business templates without signing up so that I can evaluate how one engine adapts across industries.*

**Acceptance Criteria:**
- Halaman publik mengikuti ritme pergantian permukaan `DESIGN.md` tanpa mengulang warna permukaan yang sama di dua seksi berurutan:
  1. `TopNav` (`64px`, `#faf9f5`): Wordmark proyek + navigasi singkat + *Language Switcher* (`ID | EN`) + link *Masuk* + CTA utama Coral *Coba Demo Langsung*.
  2. `Hero Band` (`#faf9f5`, padding vertikal `96px`, grid 6/6): Judul `Cormorant Garamond` `64px` (`-1.5px` tracking), penjelasan singkat nilai *metadata-driven inventory*, CTA utama + sekunder di kiri; *Product Mockup Card Dark* (`#181715`, radius `16px`) di kanan yang memperlihatkan skema `JSONB` & pratinjau tabel dinamis nyata (bukan ilustrasi abstrak).
  3. `Interactive 4-Template Demo Band` (`#efe9de` kartu di atas `#faf9f5` atau seksi kontras): 4 kartu pemilih template (**Apotek**, **Gudang Distributor**, **Toko Retail**, **Kosong**) yang masing-masing menampilkan: daftar contoh *custom fields*, contoh hierarki satuan, metode stok bawaan (`FEFO` untuk Apotek/Distributor makanan, `FIFO` untuk Retail), dan tombol **1-klik "Buka Akun Demo"** (tanpa form login).
  4. `Architecture & Concurrency Showcase Band` (`#181715` *Surface Dark*): Visualisasi ringkas 3 pilar teknis PRD (*Append-Only Ledger*, *Integer Base Unit*, `SELECT ... FOR UPDATE` konkurensi) dengan gaya `code-window-card` (`#1f1e1b`, `JetBrains Mono`).
  5. `Coral Callout Band` (`#cc785c`, padding `48px`–`64px`) untuk mulai membuat workspace baru dari template + `Dark Footer` (`#181715`).
- Tersedia desain layar **Register & Onboarding Pemilihan Template** (`US-01`) maksimal 3 langkah: (1) Akun & Nama Bisnis, (2) Pilih 1 dari 4 Template dengan pratinjau konfigurasi awal, (3) Masuk ke Workspace dengan *checklist* panduan menuju transaksi pertama.

#### US-UI-04: App Shell, Isolasi Tenant, Hak Akses Role, & Mode Demo (`US-10`, `US-11`)
> *As a Workspace User, I want a persistent navigation shell that clearly shows my active tenant, business template, user role, language, and demo status so that I never confuse tenants or attempt unauthorized configuration edits.*

**Acceptance Criteria:**
- *App Shell* memadukan **Sidebar Kiri Dark Navy** (`#181715`, lebar `256px`) dengan **Area Konten Utama Warm Cream** (`#faf9f5`), menciptakan kontras editorial-produk sesuai `DESIGN.md` tanpa memerlukan *dark mode toggle*.
- Sidebar memuat *Tenant Badge* (nama bisnis + tag template aktif), menu utama (*Dashboard*, *Katalog Item*, *Transaksi Stok [Penerimaan, Pengeluaran, Penyesuaian]*, *Laporan & Kartu Stok*, serta seksi *Konfigurasi [Field Kustom, Satuan, Lokasi, Aturan & Alert, Anggota]*).
- Tersedia *frame* pembanding untuk role **`Staf`** vs **`Owner`/`Admin`**: pada role `Staf`, seksi *Konfigurasi* dan tombol tambah/ubah definisi *field* berada dalam kondisi tersembunyi atau terkunci (*read-only badge* + *tooltip* penjelas) selaras dengan pembatasan server.
- Saat berada di akun demo publik (`US-11`), muncul *Demo Top Banner* ringkas berisi pengingat data contoh fiktif, pemilih pindah cepat antar 4 template demo, dan tombol **Reset Data Demo** beserta dialog konfirmasinya.

#### US-UI-05: Katalog Item & Form Berbasis Konfigurasi Field Dinamis (`US-02`)
> *As a Business Admin or Staff, I want item forms and catalog tables that adapt cleanly to custom field definitions (text, number, date, dropdown, boolean) so that business-specific item attributes can be managed without cluttered layouts.*

**Acceptance Criteria:**
- Tersedia minimal **2 variasi layar Katalog & Form Item** di `gi.fig` untuk membuktikan fleksibilitas *engine* tanpa perubahan tata letak dasar:
  1. **Varian Template Apotek**: Menampilkan kolom & input kustom seperti *Nomor Izin Edar* (`text`, wajib), *Golongan Obat* (`dropdown`: Obat Bebas / Bebas Terbatas / Keras), *Suhu Penyimpanan Maks (°C)* (`number`), dan *Wajib Resep* (`boolean`).
  2. **Varian Template Toko Retail**: Menampilkan *Ukuran* (`dropdown`: S/M/L/XL), *Warna* (`text`), *Tanggal Rilis Koleksi* (`date`), dan *Barang Konsinyasi* (`boolean`).
- Layar **Pengaturan Field Kustom** memiliki tampilan daftar *field* aktif & tab/filter *Field Diarsipkan*, modal/drawer tambah *field* (memilih 1 dari 5 tipe, opsi *Wajib diisi*, serta daftar opsi khusus tipe `dropdown`), dan aksi **Arsipkan Field** (dengan pesan eksplisit bahwa data item lama tetap tersimpan dan tidak dihapus permanen).
- Form Tambah/Ubah Item menampilkan state validasi gagal dari server (contoh: angka diisi teks atau *field* wajib kosong) dengan penanda warna `#c64545` dan teks instruksi perbaikan spesifik di bawah input terkait.

#### US-UI-06: Transaksi Penerimaan, Pengeluaran (FIFO/FEFO), & Penyesuaian (`US-03`, `US-04`, `US-05`, `US-06`)
> *As Warehouse/Pharmacy Staff, I want clear multi-line stock transaction screens with live unit conversion and automatic FIFO/FEFO batch allocation preview so that I can post stock movements accurately and understand immutable ledger rules.*

**Acceptance Criteria:**
- **Layar Penerimaan Barang (`US-05`)**:
  - Memuat header dokumen (nomor referensi, tanggal, lokasi tujuan default, catatan, badge status `Draft` / `Posted`).
  - Tabel baris input item memuat: pemilih Item, input Kuantitas (bilangan bulat), pemilih Satuan (dasar maupun turunan) lengkap dengan `UnitConversionHelper` ke satuan dasar, input Kode Batch & Tanggal Kedaluwarsa (muncul/wajib bila fitur batch aktif), dan Lokasi Rak.
  - Menampilkan dialog konfirmasi sebelum **Posting Dokumen** yang memperingatkan secara eksplisit bahwa dokumen berstatus `Posted` bersifat permanen (*immutable*) dan hanya dapat dikoreksi melalui **Dokumen Penyesuaian**.
  - Tersedia tampilan dokumen berstatus `Posted` (seluruh input terkunci, menampilkan jejak waktu & pengguna pemosting, serta tombol pintas *"Buat Penyesuaian Terkait"*).
- **Layar Pengeluaran Barang (`US-04`, `US-06`)**:
  - Menampilkan badge metode aktif tenant (**FIFO** atau **FEFO**) di header form.
  - Saat item dan kuantitas diisi, komponen `BatchAllocationPreview` menampilkan rincian batch & lokasi mana yang dipilih otomatis (contoh FEFO: mengambil dari `Batch A - Exp 12 Des 2026` sebanyak `80 Strip` lalu sisanya dari `Batch B - Exp 20 Mar 2027` sebanyak `40 Strip`).
  - Menampilkan secara visual baris batch yang **sudah kedaluwarsa** dengan badge `Kedaluwarsa — Dilewati Otomatis (FEFO)` agar staf paham mengapa stok batch tersebut tidak terpakai.
  - Menyediakan *error state* ketika stok tidak mencukupi (jika izin stok negatif mati di `workspace_config`) dan *toast/alert state* jika terjadi konflik konkurensi saat dua staf memposting batch yang sama bersamaan.
- **Layar Penyesuaian Stok (`US-05`)**:
  - Menampilkan saldo sistem saat ini vs kuantitas fisik/koreksi baru dalam satuan dasar, selisih (`+/-`), dan *field* wajib *Alasan Penyesuaian* sebelum diposting ke *ledger*.

#### US-UI-07: Dashboard Alert, Lokasi, Laporan Stok, & Kartu Stok (`US-07`, `US-08`, `US-09`)
> *As an Operations Manager, I want an urgency-sorted alert dashboard, current stock balance filters, and a chronological item stock card with CSV export so that I can act on low/expiring inventory and audit every movement.*

**Acceptance Criteria:**
- **Dashboard (`US-08`)**:
  - Baris atas berisi maksimal 4 kartu ringkasan KPI (Total SKU Aktif, Item Stok Menipis, Batch Mendekati Kedaluwarsa, Transaksi Hari Ini).
  - Panel utama **Daftar Alert Operasional** mengurutkan item berdasarkan tingkat urgensi (Batch Kedaluwarsa / $< 7$ hari di atas, diikuti $< 30$ hari, lalu Stok di bawah ambang minimum), lengkap dengan CTA kontekstual (*Lihat Batch* / *Catat Penerimaan*).
- **Laporan Stok Saat Ini (`US-07`, `US-09`)**:
  - Tabel saldo dari `stock_balances` yang dirinci per **Item, Kode Batch, dan Lokasi Datar** (contoh: `Rak A-01`, `Zona Dingin B-02`), dilengkapi filter per lokasi, status stok, dan *custom field*, serta tombol **Ekspor CSV**.
- **Kartu Stok / Stock Card (`US-09`)**:
  - Halaman/panel detail per item yang menampilkan urutan kronologis entri `stock_ledger` (*append-only*): Tanggal & Jam, Tipe & Nomor Dokumen (klik menuju detail dokumen), Lokasi, Batch, Kuantitas Masuk (`+` warna `#5db872`), Kuantitas Keluar (`-`), Saldo Akhir (dalam satuan dasar dengan tooltip ekuivalen satuan besar), dan Nama Pengguna.

#### US-UI-08: Responsivitas Multi-Device & Ketahanan Dwibahasa ID/EN
> *As a User on different devices and languages, I want key operational screens to work across Desktop, Tablet, and Mobile and switch seamlessly between Indonesian and English without broken layouts.*

**Acceptance Criteria:**
- Seluruh layar utama didesain pada ukuran **Desktop `1440 × 900px`** (kontainer isi maks `1200px` pada *landing page*, dan *fluid workspace* dengan sidebar `256px` pada aplikasi).
- Tersedia desain responsif pada **Tablet `768 × 1024px`** dan **Mobile `390 × 844px`** minimal untuk 5 alur kritis:
  1. *Landing Page & 4-Template Demo Switcher*
  2. *Dashboard & Daftar Alert*
  3. *Katalog Item* (dengan pencarian & *filter sheet*)
  4. *Form Penerimaan / Pengeluaran Barang*
  5. *Laporan Stok & Kartu Stok*
- Tersedia pasangan *frame* dwibahasa (**Bahasa Indonesia** dan **English**) pada *Landing Page*, *Dashboard*, dan *Form Transaksi Stok* untuk memvalidasi bahwa *Auto-Layout* tidak mengalami *text truncation* atau *overflow* ketika panjang label berubah hingga $+30\%$.

---

### Non-Goals

Hal-hal berikut **TIDAK** dikerjakan dalam cakupan PRD UI ini:
1. **Penulisan kode frontend Next.js / Go / SQL**: Seluruh *deliverable* fase ini berupa desain sistem komponen, variabel token, dan layar lengkap di dalam [`gi.fig`](../gi.fig) yang siap di-*handoff* ke tahap implementasi kode berikutnya.
2. **Tema Gelap Penuh (*Dark Mode Toggle*) untuk Area Kerja Aplikasi**: Mengikuti keputusan desain MVP, kontras gelap hanya dipakai secara terarah pada *App Sidebar* (`#181715`), *Code/Mockup Showcase Cards* (`#181715`), dan *Footer* publik; kanvas kerja utama selalu menggunakan **Warm Cream** (`#faf9f5`).
3. **Desain Fitur Pasca-MVP (v1.1 / v2.0)**: Tidak mendesain layar *multi-warehouse hierarchy*, transfer antar gudang, alur *approval* dokumen bertingkat, *rule engine builder* bebas, pemindai *barcode* kamera khusus mobile native, integrasi POS/akuntansi, maupun halaman *billing/subscription*.
4. **Ilustrasi Vektor Dekoratif Kompleks atau Fotografi Stok**: Sesuai `DESIGN.md`, visual mengandalkan tipografi editorial, blok permukaan krem-gelap-koral, dan *product chrome mockup* nyata.
5. **Fitur AI di dalam Produk Inventori**: Aplikasi inventori tidak memiliki *chatbot* atau asisten AI (sesuai *Non-Goals* PRD induk).

---

## 3. AI System Requirements (If Applicable)

> **Catatan Konteks:** Produk Sistem Inventori Kustom **tidak** memuat fitur berbasis AI bagi pengguna akhir. Namun, proses pembuatan, inspeksi, dan verifikasi desain UI di dalam [`gi.fig`](../gi.fig) dieksekusi menggunakan **AI Design Agent yang terhubung ke `@open-pencil/mcp`**. Bagian ini menetapkan kebutuhan sistem AI untuk alur kerja desain tersebut.

### Tool Requirements

1. **Runtime & Konfigurasi MCP**:
   - Server MCP: **`open-pencil`** (`@open-pencil/mcp` v0.16.0 melalui `stdio.mjs` yang terhubung ke aplikasi desktop OpenPencil aktif pada Windows localhost TCP).
   - Variabel lingkungan `OPENPENCIL_MCP_ROOT` pada konfigurasi MCP wajib diarahkan ke direktori kerja `C:\Users\pgfe\Bitb\general-inventory` (atau induk `C:\Users\pgfe\Bitb`) agar memiliki izin baca/tulis ke [`gi.fig`](../gi.fig).
2. **Kapabilitas Tool MCP yang Digunakan**:
   - **Manajemen Dokumen & Halaman**: `open_file`, `save_file`, `list_pages`, `create_page`, `switch_page`.
   - **Sistem Token / Variabel**: `create_collection`, `create_variable`, `set_variable`, `bind_variable`, `import_design_tokens`, `design_to_tokens`.
   - **Pembuatan Komponen & Layar**: `render` (JSX-ke-scene-graph), `create_component`, `create_instance`, `combine_as_variants`, `set_layout`, `set_layout_child`, `insert_icon` / `fetch_icons` (set **Lucide**), `batch_update`.
   - **Audit Kualitas & Kesiapan Handoff**: `lint`, `lint_fix`, `analyze_overlaps`, `analyze_colors`, `analyze_typography`, `analyze_spacing`, `design_to_component_map`, `export_image`, `get_codegen_prompt`.

### Evaluation Strategy

Kualitas *output* desain yang dihasilkan agen AI dievaluasi secara deterministik pada setiap halaman `gi.fig` sebelum dinyatakan selesai:

| Dimensi Evaluasi | Tool Pemeriksa | Ambang Kelulusan Wajib (Pass Gate) |
| --- | --- | --- |
| **Konsistensi Variabel & Token** | `open-pencil/lint` (`rules: ["no-hardcoded-colors", "consistent-spacing", "consistent-radius"]`) | **0 temuan** warna *hardcoded* di luar variabel koleksi; 100% *padding/gap/radius* mengikuti skala token |
| **Aksesibilitas Visual (WCAG 2.2 AA)** | `open-pencil/lint` (`preset: "accessibility"`) | **0 temuan** kontras teks di bawah `4.5:1` (teks $< 18\text{pt}$) atau `3.0:1` (teks besar/komponen); ukuran teks minimum $\ge 12\text{px}$ |
| **Kebersihan Struktur Scene Graph** | `open-pencil/lint` (`rules: ["prefer-auto-layout", "no-default-names", "no-empty-frames", "no-groups"]`) | **$\ge 95\%$** *container frame* memakai *Auto-Layout*; **0** *frame* bernama generik (`Frame 1`, `Rectangle 2`) pada komponen dan seksi utama |
| **Integritas Geometri & Overflow** | `open-pencil/analyze_overlaps` (`severity: "major"`) | **0** `sibling-overlap` tidak disengaja dan **0** `parent-overflow` (teks/elemen keluar batas *frame*) di semua *breakpoint* & bahasa |
| **Validitas Ekspor Token ke Kode** | `open-pencil/design_to_tokens` (`format: "tailwind"`) & `design_to_component_map` | Menghasilkan CSS `@theme` Tailwind tanpa *issue* referensi putus; seluruh layar memakai *instance* dari `02 · Component Library` (`0` *detached instances*) |
| **Inspeksi Visual Terender** | `open-pencil/export_image` + tinjauan visual per halaman | Hirarki baca jelas, ritme permukaan `DESIGN.md` terjaga, dan angka tabel sejajar vertikal |

---

## 4. Technical Specifications

### Architecture Overview

Arsitektur dokumen [`gi.fig`](../gi.fig) disusun menjadi **6 halaman terstruktur** dengan alur ketergantungan satu arah (*Tokens → Master Components → Screen Templates → Responsive & Bilingual Variants → Code Handoff*):

```
[DESIGN.md + PRD Induk]
         │
         ▼
┌─────────────────────────────────────────────────────────────────┐
│ gi.fig (OpenPencil Scene Graph)                                 │
│                                                                 │
│  Page 00 · Cover & Screen Matrix                                │
│  Page 01 · Foundations & Tokens (Variables: Color/Space/Radius) │
│       └──► Page 02 · Component Library (shadcn/Radix 1:1 Map)   │
│                 ├──► Page 03 · Public Demo & Onboarding (ID/EN) │
│                 ├──► Page 04 · Core App Screens (US-02..US-10)  │
│                 └──► Page 05 · Responsive (768/390) & States    │
└─────────────────────────────────────────────────────────────────┘
         │
         ├──► design_to_tokens (format: "tailwind") ──► globals.css (@theme)
         └──► design_to_component_map / get_jsx     ──► Next.js + shadcn/ui + TanStack Table
```

#### Pemetaan Struktur Layar terhadap Kebutuhan PRD Induk

| Halaman di `gi.fig` | Daftar Frame Utama | Cakupan User Story PRD Induk | Ukuran Viewport |
| --- | --- | --- | --- |
| `00 · Cover & Overview` | Sampul Proyek, Legenda Status, Peta Navigasi Alur User | Dokumentasi & Orientasi | `1440 × 900` |
| `01 · Foundations & Tokens` | Palet Warna, Skala Tipografi (`Cormorant Garamond`, `Inter`, `JetBrains Mono`), Spacing, Radius, Elevasi & Ikonografi | Fondasi `DESIGN.md` | `1440 × auto` |
| `02 · Component Library` | 18 Master Components beserta matriks *Variant* & *State* + Tabel Pemetaan ke `shadcn/ui` | Standarisasi UI | `1440 × auto` |
| `03 · Public Demo & Onboarding` | (1) Landing Page + 4-Template Demo Switcher (`ID` & `EN`), (2) Login, (3) Register + Pilih Template Wizard (3 langkah) | `US-01`, `US-11` | `1440`, `768`, `390` |
| `04 · Core App Screens` | (1) Dashboard & Alert + Demo Reset Banner, (2) Katalog Item — Apotek & Toko Retail, (3) Drawer/Form Item Dinamis (5 tipe field), (4) Daftar Dokumen Stok, (5) Form Penerimaan (`Draft` & `Posted`), (6) Form Pengeluaran FIFO/FEFO + *Expired Batch Skip*, (7) Form Penyesuaian, (8) Laporan Saldo Stok + Filter + CSV, (9) Kartu Stok Item, (10) Pengaturan: Field Kustom (Aktif & Arsip), Satuan Bertingkat, Lokasi Datar, Aturan Stok & Alert, Anggota & Perbandingan Role `Staf` | `US-02` s.d. `US-11` | `1440 × 900+` |
| `05 · Responsive, Bilingual & Edge States` | Layar Mobile (`390px`) & Tablet (`768px`) untuk 5 alur inti; Perbandingan layar `ID` vs `EN`; Kumpulan *Empty State*, *Skeleton Loading*, *Server Validation Error*, *Negative Stock Blocked*, & *Concurrency Conflict Toast* | `US-02` s.d. `US-11` | `768 × 1024`, `390 × 844`, `1440 × 900` |

---

### Integration Points

1. **Sinkronisasi Kontrak Data dengan REST API Go (`/api/v1`) dari PRD Induk**:
   - Setiap kolom tabel dan input form di `gi.fig` dirancang selaras dengan tabel skema PRD induk: `tenants`, `workspace_config` (`outbound_method: FIFO | FEFO`, `allow_negative_stock`, `expiry_warning_days`), `field_definitions` (`name`, `type: text | number | date | dropdown | boolean`, `is_required`, `is_archived`), `items` (`attributes` JSONB, `min_stock_threshold`), `units` & `unit_conversions` (faktor konversi bilangan bulat), `locations`, `batches`, `documents` (`status: draft | posted`), `stock_ledger`, dan `stock_balances`.
   - Tidak boleh ada elemen UI di desain yang mengasumsikan kuantitas pecahan desimal; seluruh *field* kuantitas dan tampilan saldo memformat **bilangan bulat** dalam satuan terpilih maupun satuan dasar.
2. **Pemetaan Komponen ke Target Tech Stack Frontend**:
   - **Styling & Tokens**: Variabel OpenPencil diekspor ke blok `@theme` Tailwind CSS; warna semantik dipetakan ke variabel CSS `shadcn/ui` (`--background: #faf9f5`, `--foreground: #141413`, `--card: #efe9de`, `--primary: #cc785c`, `--primary-foreground: #ffffff`, `--border: #e6dfd8`, `--destructive: #c64545`, `--sidebar-background: #181715`, `--sidebar-foreground: #faf9f5`).
   - **Tabel & Form**: Komponen `DataTable` dirancang mengikuti anatomi **TanStack Table** (kolom dinamis dari `field_definitions`, *column visibility*, *server-side pagination* untuk target $\le 500\text{ ms}$ pada 1.000 item), sedangkan `DynamicFormRendererCard` mengikuti pola *field controller* **React Hook Form**.
3. **Integrasi Lokalisasi (`ID` / `EN`)**:
   - Seluruh teks statis UI dirancang agar dapat dipetakan ke kamus kunci lokalisasi (`next-intl` / JSON dictionary `id.json` & `en.json`), sementara nama *custom field* mengikuti metadata yang dibuat oleh masing-masing tenant/template.

---

### Security & Privacy

1. **Pembatasan Akses File MCP (`OPENPENCIL_MCP_ROOT`)**:
   - Server `open-pencil` wajib dibatasi akses direktori kerjanya hanya pada lingkup repositori proyek sehingga operasi baca/tulis/ekspor tidak menyentuh direktori sensitif lain di mesin pengembang.
2. **Representasi Visual Keamanan Multi-Tenant & RBAC**:
   - Desain wajib menyertakan penanda identitas tenant aktif yang selalu terlihat di `AppSidebarDark` untuk mencegah kesalahan input lintas bisnis bagi pengguna yang tergabung di lebih dari satu tenant.
   - Desain state khusus role `Staf` mendokumentasikan secara eksplisit batas otorisasi UI (menu konfigurasi tidak dapat diakses/diubah), dengan catatan spesifikasi *handoff* bahwa pembatasan sesungguhnya tetap ditegakkan oleh API Go melalui klaim JWT (`tenant_id`, `role`).
3. **Data Contoh 100% Fiktif**:
   - Seluruh teks nama perusahaan, email pengguna, nama staf, nomor dokumen, dan item pada keempat template demo di `gi.fig` wajib menggunakan data fiktif (bukan data pasien, distributor, atau pelanggan nyata).

---

## 5. Risks & Roadmap

### Phased Rollout

Pengerjaan desain di [`gi.fig`](../gi.fig) dibagi menjadi 3 fase terukur yang selaras dengan tahapan produk di PRD induk:

- **MVP Design (`gi.fig` v1.0 — Target Selesai Sebelum Implementasi Kode Frontend)**:
  - **Tahap M1 (Fondasi & Komponen)**: Setup `OPENPENCIL_MCP_ROOT`, pembuatan struktur 6 halaman di `gi.fig`, pengisian penuh `01 · Foundations & Tokens` dan `02 · Component Library` (18 komponen + *lint* `0` error).
  - **Tahap M2 (Public Editorial & Onboarding)**: Penyelesaian `03 · Public Demo & Onboarding` (Landing Page editorial, 4-Template Demo Switcher, Auth & Wizard Buat Tenant dalam bahasa `ID` dan `EN`).
  - **Tahap M3 (Core Inventory Workspace)**: Penyelesaian seluruh 10 kelompok layar di `04 · Core App Screens` (Dashboard Alert, Katalog & Form Dinamis 2 template kontras, Penerimaan/Pengeluaran FIFO-FEFO/Penyesuaian, Laporan & Kartu Stok, serta 5 tab Konfigurasi + state role `Staf`).
  - **Tahap M4 (Responsive, Edge States, & Handoff QA)**: Penyelesaian `05 · Responsive, Bilingual & Edge States` (`768px`, `390px`, validasi error/konkurensi), audit akhir `lint` + `analyze_overlaps`, dan uji ekspor `design_to_tokens` (`tailwind`).
- **v1.1 Design Iteration (Pasca-Uji Coba Pengguna Nyata)**:
  - Penambahan desain pemilih gudang bertingkat (*multi-warehouse & hierarchical rack tree*), alur *approval* dokumen berjenjang, layar transfer stok antar gudang, mode *stock opname* lembar hitung penuh, dan pemilih kolom kustom pada laporan.
- **v2.0 Design Iteration (Ekspansi Produk Penuh)**:
  - Penambahan desain *visual template editor*, *rule builder* bersyarat (kondisi → aksi), pengaturan integrasi notifikasi Email/WhatsApp, tipe *custom field* relasi antar item, halaman *billing* langganan, serta opsi *Dark Mode* penuh di seluruh ruang kerja aplikasi jika dibutuhkan pengguna.

---

### Technical Risks

| Risiko Desain & Teknis | Dampak | Strategi Mitigasi Konkret |
| --- | --- | --- |
| **Lisensi font `Copernicus` & `StyreneB` tidak tersedia publik** | Tampilan teks di OpenPencil dan browser Next.js melenceng dari proporsi `DESIGN.md` | Tetapkan sejak awal pasangan font *open-source* terukur di Google Fonts / sistem: **`Cormorant Garamond`** (*weight* `500` dengan `-0.02em` tracking sesuai catatan substitusi `DESIGN.md`) untuk Display, **`Inter`** untuk UI/Body, dan **`JetBrains Mono`** untuk kode/angka tabel |
| **Kepadatan informasi rendah akibat gaya editorial (*padding* besar `32px`/`96px`) pada tabel 1.000 baris** | Staf harus melakukan *scrolling* berlebihan saat mengoperasikan katalog stok dan form multi-baris | Terapkan pemisahan skala kepadatan (*density tier*): pertahankan ritme lapang (`96px` seksi, `32px` kartu) pada *Landing Page* (`Page 03`), namun gunakan kepadatan terukur (`16px`–`24px` padding panel, tinggi baris tabel `44px`, font `14px`) pada *App Workspace* (`Page 04`) sambil tetap memakai palet *Warm Cream* |
| **Kontras warna teks `Muted Soft` (`#8e8b82`) di atas `Surface Card` (`#efe9de`) berpotensi gagal WCAG AA** | Teks label sekunder atau *caption* sulit dibaca dan gagal audit `open-pencil/lint` | Batasi penggunaan `#8e8b82` hanya untuk elemen dekoratif/non-esensial pada latar `#faf9f5`, dan wajibkan teks sekunder fungsional di atas `#efe9de` memakai minimal `Muted` (`#6c6a64`, rasio kontras $\ge 4.6:1$) atau `Body` (`#3d3d3a`) |
| **Ekspansi panjang teks saat berpindah bahasa `ID` ↔ `EN` merusak baris tombol & header tabel** | Tombol terpotong (*clipped*) atau kolom tabel bertumpuk di viewport `768px` dan `390px` | Gunakan `Auto-Layout` dengan mode lebar `Hug Contents` + `min-width` pada tombol/badge, aktifkan *text wrapping* pada label kartu, dan verifikasi langsung menggunakan pasangan *frame* `ID` vs `EN` dengan `analyze_overlaps` |
| **`OPENPENCIL_MCP_ROOT` masih mengarah ke direktori proyek lain (`shiftconnect`) atau aplikasi desktop OpenPencil belum dibuka** | Agen AI gagal membuka/menyimpan [`gi.fig`](../gi.fig) saat tahap eksekusi desain dimulai | Jadikan pembaruan `OPENPENCIL_MCP_ROOT` ke `C:\Users\pgfe\Bitb\general-inventory` dan pemeriksaan koneksi `list_documents` / `open_file` sebagai langkah prasyarat pertama pada Tahap M1 |
