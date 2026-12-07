# Standar Teknis, Struktur Proyek & Breakdown Task — DistroHub

> Konvensi kerja & rencana eksekusi sebelum koding. Stack: Laravel 11, PHP 8.3, MySQL 8,
> Livewire 3, Tailwind 3, Alpine.js, Vite.

---

## 1. Kebutuhan Environment

| Komponen | Versi minimum | Catatan |
|----------|---------------|---------|
| PHP | 8.3 | ekstensi: pdo_mysql, mbstring, gd, zip, bcmath, curl, fileinfo |
| Composer | 2.x | |
| MySQL | 8.0 | atau MariaDB 10.6+ |
| Node.js | 20 LTS | untuk Vite/Tailwind |
| Redis | 7 _(opsional)_ | queue & cache (produksi) |
| Web server | Nginx + PHP-FPM | produksi |

---

## 2. Paket / Library

| Kebutuhan | Paket |
|-----------|-------|
| RBAC | `spatie/laravel-permission` |
| UI reaktif | `livewire/livewire` |
| Export Excel | `maatwebsite/excel` |
| Export PDF | `barryvdh/laravel-dompdf` |
| Media/foto | `spatie/laravel-medialibrary` |
| Audit log | `owen-it/laravel-auditing` |
| Dev tools | `laravel/pint` (format), `larastan/larastan` (static analysis), `barryvdh/laravel-debugbar` |
| Testing | Pest / PHPUnit (bawaan) |

---

## 3. Struktur Folder (Laravel + domain modules)

```
app/
├─ Models/                 # Eloquent: Product, Order, PurchaseOrder, Stock, …
├─ Livewire/               # komponen halaman (Orders/Create, Purchasing/PoForm, …)
├─ Http/
│  ├─ Controllers/         # tipis; mayoritas via Livewire
│  └─ Middleware/
├─ Services/               # logika bisnis (lihat §4)
│  ├─ Pricing/PriceResolver.php
│  ├─ Inventory/StockPoster.php
│  ├─ Inventory/CostCalculator.php   # HPP rata-rata
│  ├─ Sales/OrderService.php
│  ├─ Purchasing/PurchaseService.php
│  └─ Support/DocumentNumberGenerator.php
├─ Policies/               # otorisasi per-model
├─ Enums/                  # OrderStatus, PoStatus, MovementType, …
└─ Support/                # helper umum

database/
├─ migrations/
├─ seeders/                # sesuai 06-data-awal-seed.md
└─ factories/

resources/views/           # Blade layout + komponen Livewire
routes/web.php             # sesuai struktur rute di 01-rancangan-aplikasi.md
tests/                     # Feature & Unit (Pest)
docs/                      # dokumen rancangan (ini)
```

> **Prinsip:** logika bisnis di **Services**, bukan di Controller/Livewire/Model. Komponen Livewire
> memanggil Service. Service mengembalikan hasil & menulis ke DB dalam transaction.

---

## 4. Service Inti (wajib unit-test)

| Service | Tanggung jawab | Acuan |
|---------|----------------|-------|
| `PriceResolver` | tentukan harga jual (special→level→default) | aturan §2 di `03-aturan-bisnis.md` |
| `DiscountResolver` | tentukan diskon bertingkat dari qty | §3 |
| `TaxCalculator` | hitung DPP, PPN, grand total | §4 |
| `CostCalculator` | HPP rata-rata bergerak (masuk/keluar) | §5 |
| `StockPoster` | tulis stock_movements + update stocks (atomic) | §6 |
| `DocumentNumberGenerator` | nomor dokumen aman race-condition | §9 |
| `ApprovalService` | pilih flow per nilai, buat & proses approval bertingkat | §7b |
| `OrderService` / `PurchaseService` | orkestrasi alur order/PO + state machine | §7 |

---

## 5. Konvensi Kode

- **Format:** Laravel Pint (PSR-12). Jalankan sebelum commit.
- **Static analysis:** Larastan level 5+.
- **Penamaan:** Model singular PascalCase; tabel plural snake_case; route kebab-case; method camelCase.
- **Enum** untuk semua status (PHP 8.1 enum), bukan string lepas.
- **Money** selalu integer/decimal, jangan float. Helper format Rupiah terpusat.
- **Transaksi DB** untuk setiap operasi yang menyentuh stok/keuangan (`DB::transaction`).
- **Validasi** via Form Request / aturan Livewire; pesan error Bahasa Indonesia.
- **Commit message**: konvensional (`feat:`, `fix:`, `refactor:`…).

---

## 6. Strategi Testing (minimum)

| Area | Jenis test | Contoh kasus |
|------|-----------|--------------|
| PriceResolver | Unit | special price menang atas level & default |
| DiscountResolver | Unit | qty 30 → tier 5%, qty 60 → tier 10% |
| CostCalculator | Unit | avg cost setelah 2x penerimaan beda harga |
| StockPoster | Feature | GRN menambah stok; surat jalan mengurangi; tolak jika kurang |
| UOM | Unit | 2 PACK → 24 PCS qty_base |
| State machine | Feature | order pending→approved→delivered; transisi ilegal ditolak |
| Approval bertingkat | Feature | nilai >50jt butuh 3 level; reject di L1 → rejected; pembuat tak bisa approve sendiri |
| Stok tak minus | Feature | surat jalan ditolak bila qty melebihi stok |
| RBAC | Feature | sales tidak bisa approve order |

Target: semua **Service inti** punya unit test sebelum dianggap selesai.

---

## 7. Lingkungan & Deploy (ringkas)

- **Dev:** lokal (Herd/Valet/Sail), `.env` lokal, `APP_DEBUG=true`.
- **Staging:** server uji, DemoSeeder boleh.
- **Produksi:** `APP_DEBUG=false`, queue worker (Redis), scheduler (`php artisan schedule:run` via cron untuk reminder TOP & alert stok), backup DB harian.
- **CI (opsional):** jalankan Pint + Larastan + test pada push.

---

## 8. Breakdown Task per Fase

Estimasi relatif (S=kecil, M=sedang, L=besar). Tiap fase = aplikasi yang bisa dijalankan.

### Fase 0 — Setup
- [ ] Init Laravel + Git + .env + DB (S)
- [ ] Pasang paket (Livewire, spatie/permission, dll) (S)
- [ ] Layout dasar (sidebar, topbar, dark mode) + Tailwind (M)
- [ ] Auth (login/logout/profil) + RBAC skeleton + RolePermissionSeeder (M)

### Fase 1 — Master Data
- [ ] Migrasi semua master + Units + PriceLevels (M)
- [ ] CRUD: brand, kategori, region, warehouse, supplier, user (M)
- [ ] CRUD Produk + **multi-satuan/konversi** + harga per satuan + harga per level (L)
- [ ] CRUD Toko + price level + koordinat (M)
- [ ] CRUD diskon bertingkat & harga khusus pelanggan (M)
- [ ] CRUD konfigurasi approval (flow & step) + `ApprovalService` + test (M)
- [ ] Seeder data awal + ApprovalFlowSeeder (S)

### Fase 2 — Inventory multi-gudang
- [ ] `StockPoster` + `CostCalculator` + unit test (L)
- [ ] Daftar stok per gudang + alert menipis (M)
- [ ] Kartu stok / mutasi (M)
- [ ] Transfer antar-gudang (M)
- [ ] Penyesuaian stok / opname (S)

### Fase 3 — Purchasing
- [ ] PR + approval (M)
- [ ] PO + items (UOM, pajak) + approval + state machine (L)
- [ ] Goods Receipt → posting stok + HPP (L)
- [ ] Hutang (AP) + pembayaran supplier (M)
- [ ] Laporan pembelian (M)
- [ ] DocumentNumberGenerator (S)

### Fase 4 — Sales: Kunjungan
- [ ] Kunjungan + GPS check-in + geofence + foto (L)
- [ ] Daftar & validasi kunjungan (M)

### Fase 5 — Sales: Order & Transaksi
- [ ] `PriceResolver` + `DiscountResolver` + `TaxCalculator` + test (L)
- [ ] Form Order (Livewire real-time UOM/harga/diskon/pajak) (L)
- [ ] Approval order + state machine (M)
- [ ] Surat jalan → posting stok keluar (M)

### Fase 6 — Dashboard & Laporan
- [ ] Dashboard KPI + grafik per brand + rank sales (L)
- [ ] Pencapaian brand/sales/toko + produk terlaris (M)
- [ ] Export Excel/PDF (M)

### Fase 7 — Keuangan
- [ ] Invoice (AR) + pembayaran toko (M)
- [ ] Daftar piutang & hutang + jatuh tempo (M)
- [ ] Reminder otomatis (scheduler + notifikasi) (M)

### Fase 8 — Target & Notifikasi
- [ ] Target per sales/brand/region + progress (M)
- [ ] Target vs realisasi (M)
- [ ] Notifikasi in-app + email (approval, jatuh tempo, stok) (M)

### Fase 9 — PWA & Polish
- [ ] PWA + mode offline kunjungan/order + sinkron (L)
- [ ] Audit log aktif di model penting (S)
- [ ] Peta sebaran toko & rute (M)
- [ ] Hardening, optimasi query laporan, backup, dokumentasi (M)

---

## 9. Definition of Done (per fitur)
- Fungsi berjalan sesuai aturan di `03-aturan-bisnis.md`.
- Validasi input + pesan error jelas (Bahasa Indonesia).
- Otorisasi sesuai `04-matriks-hak-akses.md`.
- Service inti tertutup unit test; alur utama tertutup feature test.
- Lolos Pint + Larastan.
- Tidak ada query N+1 pada halaman daftar (eager load).
