# Rancangan Aplikasi Distribution Management System (Sales + Purchasing)

> **Nama kerja:** DistroHub (nama final bisa diganti)
> **Jenis:** Sistem Distribusi terpadu — Purchasing + Inventory (multi-gudang) + Sales Force Automation (SFA) + Sales Order Management
> **Stack:** Laravel 11 + MySQL 8 + Blade/Livewire + Tailwind CSS
> **Status dokumen:** Draft v2 — _Rancangan lengkap sebelum implementasi_
> **Tanggal:** 16 Juni 2026
> **Perubahan v2:** Tambah modul Purchasing (beli dari supplier), multi-gudang, hutang (AP); notifikasi WA ditunda (pakai email/in-app dulu).

---

## 1. Latar Belakang & Tujuan

Aplikasi ini adalah penyempurnaan dari konsep **MyKAS** (`so.mykas.id`): sistem manajemen
tim sales lapangan untuk distributor produk kelistrikan (brand: Philips, Schneider,
Panasonic, Supreme, Legrand, Pila, Quantum, Vivan, dll).

### Masalah pada aplikasi lama (MyKAS)
- Bukti kunjungan hanya foto + timestamp → rawan kunjungan fiktif (tidak ada GPS).
- Tidak ada manajemen stok/inventory.
- Tidak ada pembanding **target vs realisasi**.
- Tidak ada mode offline (sales sering kehilangan sinyal di lapangan).
- Tidak ada notifikasi approval / jatuh tempo pembayaran (TOP).
- Manajemen piutang (TOP) tidak terlihat.
- Laporan masih dasar.

### Tujuan aplikasi baru
1. Mendigitalkan & memvalidasi aktivitas sales lapangan (kunjungan ber-GPS).
2. Mengelola sales order dari kunjungan/WA sampai approval & pengiriman.
3. **Mengelola pembelian (purchasing) dari supplier/principal** sampai barang masuk gudang.
4. Memantau **stok multi-gudang**, piutang (AR), dan hutang (AP) secara real-time.
5. Menyediakan target vs realisasi per sales/brand/wilayah.
6. Memberi insight melalui dashboard & laporan yang dapat diekspor.

### Siklus bisnis terpadu (purchasing → stok → sales)
```
PURCHASING                 STOK (multi-gudang)              SALES
Supplier/Principal  ──beli──►  Barang Masuk (+)  ──jual──►  Toko/Pelanggan
   (Philips, dll)              Barang Keluar (−)            (kunjungan sales)
        │                            │                          │
   Hutang (AP)              Kartu stok akurat              Piutang (AR)
```
Purchasing menjadi sumber resmi "barang masuk" sehingga stok selalu akurat.

---

## 2. Pengguna & Peran (Role)

| Role | Deskripsi | Akses Utama |
|------|-----------|-------------|
| **Super Admin** | Pemilik sistem | Semua modul + konfigurasi sistem & user |
| **Admin / Back Office** | Operasional kantor | Master data, approval order, stok, laporan |
| **Supervisor (SPV)** | Atasan tim sales | Pantau tim, set target, approval, laporan wilayah |
| **Sales / Salesman** | Tim lapangan | Kunjungan, buat order, lihat target & pencapaian sendiri |
| **Purchasing** | Staf pembelian | Buat PR/PO, kelola supplier, hutang (AP), laporan pembelian |
| **Gudang** | Petugas gudang | Stok per gudang, penerimaan barang, transfer antar-gudang, surat jalan |

> Hak akses diatur dengan **Role-Based Access Control (RBAC)** menggunakan paket
> `spatie/laravel-permission`.

---

## 3. Daftar Modul & Fitur

### A. Modul inti (setara MyKAS)
1. **Autentikasi & Profil** — login, lupa password, profil, dark/light mode.
2. **Dashboard** — grafik tren penjualan per brand, ranking sales, ringkasan KPI.
3. **Kunjungan Sales** — catat kunjungan + foto bukti + catatan toko.
4. **Sales Order** — buat order (produk, qty, harga, diskon, TOP), status approval.
5. **Transaksi** — daftar & edit transaksi, status (Approved/Rejected/Pending).
6. **Pencapaian Brand** — total qty & nilai penjualan per brand.
7. **Pencapaian Sales** — performa per sales (penjualan, jumlah kunjungan, order).
8. **Pencapaian Toko** — pembelian per toko + detail per brand.
9. **Produk Terlaris** — ranking produk per brand.

### B. Modul Purchasing (pembelian dari supplier/principal) — BARU
10. **Manajemen Supplier/Principal** — data supplier sumber brand (Philips, Schneider, dll), termasuk syarat pembayaran (TOP beli).
11. **Purchase Requisition (PR)** — permintaan pembelian; bisa otomatis terusul saat stok di bawah minimum.
12. **Purchase Order (PO)** — pesanan ke supplier (produk, qty, harga beli, diskon, TOP) + approval bertingkat.
13. **Penerimaan Barang (Goods Receipt / GRN)** — terima barang dari PO ke gudang tertentu → **otomatis menambah stok**; dukung penerimaan sebagian.
14. **Hutang / Accounts Payable (AP)** — tagihan dari supplier, jatuh tempo, pembayaran.
15. **Laporan Pembelian** — per supplier, brand, produk, periode; ekspor Excel/PDF.

### C. Modul Inventory multi-gudang — BARU/ditingkatkan
16. **Manajemen Gudang** — banyak lokasi gudang/cabang.
17. **Multi-Satuan & Konversi (Multi-UOM)** — produk punya banyak satuan (PCS, PACK, DUS, BOX, KONTAINER) dengan faktor konversi ke satuan dasar. Beli dalam DUS, jual eceran per PCS/PACK; stok otomatis dikonversi & selalu disimpan dalam satuan dasar.
18. **Stok per Gudang** — stok produk per gudang + minimum stok + alert menipis (dalam satuan dasar).
19. **Kartu Stok / Mutasi** — riwayat masuk/keluar/penyesuaian per produk per gudang.
20. **Transfer Antar-Gudang** — pindah stok antar lokasi dengan dokumen transfer.
21. **Surat Jalan / Pengiriman** — keluarkan stok untuk order yang disetujui.

### D. Harga & Diskon (Pricing) — BARU
22. **Tingkat Harga / Price Level** — grup harga pelanggan (mis. Retail, Grosir, VIP); satu produk bisa berharga beda per grup, dikombinasikan dengan harga per satuan.
23. **Harga Khusus per Pelanggan** — override harga untuk toko tertentu (langganan besar), bisa dibatasi periode berlaku.
24. **Diskon Bertingkat (Quantity Break)** — diskon otomatis naik sesuai jumlah beli (mis. ≥12 → 5%, ≥48 → 10%); bisa per produk/satuan/price level. Urutan harga: harga khusus toko → harga price level → harga default satuan, lalu diskon bertingkat dihitung dari qty.

### E. Fitur tambahan lain (peningkatan dari MyKAS)
25. **GPS Check-in + Geofencing** — validasi sales benar-benar di lokasi toko.
26. **Target vs Realisasi** — target bulanan per sales/brand/wilayah + progress bar.
27. **Manajemen Piutang / TOP (AR)** — daftar tagihan toko, jatuh tempo, reminder otomatis.
28. **Notifikasi** — **in-app + email dulu** (approval PR/PO/order, jatuh tempo AP/AR, stok menipis, target). WhatsApp menyusul di fase lanjut.
29. **PWA / Mode Offline** — sales bisa catat kunjungan & order saat offline, sinkron saat online.
30. **Peta & Rute Kunjungan** — peta sebaran toko + saran rute harian.
31. **Master Data** — produk, brand, kategori, toko/pelanggan, supplier, gudang, wilayah, sales, user.
32. **Laporan & Ekspor** — Excel & PDF, filter rentang tanggal/wilayah/gudang.
33. **Audit Log** — jejak aktivitas penting (siapa mengubah apa).
34. **Pengaturan Sistem** — TOP default, diskon, wilayah, gudang utama, hari kerja, dsb.

### F. Fitur masa depan (fase lanjut, opsional)
- Notifikasi **WhatsApp** (gateway pihak ketiga / WA Business API).
- Aplikasi mobile native (Flutter) khusus sales.
- Forecast penjualan & saran pembelian otomatis berbasis tren historis.
- Program loyalti/poin untuk toko.
- Modul keuangan ringkas (laba kotor per produk = harga jual − harga beli).

---

## 4. Arsitektur Teknis

```
┌─────────────────────────────────────────────────────┐
│                     Browser / PWA                     │
│        (Blade + Livewire + Tailwind + Alpine.js)      │
└───────────────────────┬───────────────────────────────┘
                        │ HTTPS
┌───────────────────────▼───────────────────────────────┐
│                  Laravel 11 (PHP 8.3)                  │
│  Controllers · Livewire · Services · Policies (RBAC)   │
│  Queue (notifikasi) · Scheduler (reminder TOP)         │
└───────┬───────────────────────┬───────────────────────┘
        │                       │
┌───────▼────────┐     ┌────────▼─────────┐
│   MySQL 8       │     │  Storage (foto)  │
│  (data utama)   │     │  S3 / local disk │
└─────────────────┘     └──────────────────┘
```

### Paket utama Laravel
| Kebutuhan | Paket |
|-----------|-------|
| RBAC | `spatie/laravel-permission` |
| Export Excel | `maatwebsite/excel` |
| Export PDF | `barryvdh/laravel-dompdf` |
| Datatables interaktif | Livewire (custom) atau `yajra/laravel-datatables` |
| Media/foto | `spatie/laravel-medialibrary` |
| Audit log | `owen-it/laravel-auditing` |
| Notifikasi WA | API gateway (Fonnte/Wablas) via HTTP |

---

## 5. Rancangan Database (ERD ringkas)

> Notasi: PK = primary key, FK = foreign key.

### Master Data
- **users** (id, name, email, password, role, phone, photo, is_active)
- **roles / permissions** (dari spatie)
- **regions** — wilayah (id, name, parent_id) → mis. Bogor > Cibinong, Leuwiliang
- **brands** (id, name, logo, is_active)
- **product_categories** (id, name)
- **products** (id, code, name, brand_id `FK`, category_id `FK`, base_unit_id `FK`, is_active)
  - `base_unit_id` = satuan dasar (terkecil) tempat stok disimpan, mis. PCS
  - Harga tidak disimpan di sini — semua harga (per satuan) ada di `product_units`
- **units** — master satuan global (id, code[PCS/PACK/DUS/BOX/KONTAINER], name)
- **product_units** — satuan + konversi + **harga per satuan** (id, product_id `FK`, unit_id `FK`, conversion_to_base, is_base, barcode, purchase_price, sell_price)
  - `conversion_to_base` = jumlah satuan dasar dalam 1 satuan ini (mis. 1 DUS = 144 → 144)
  - `sell_price` & `purchase_price` **ditetapkan independen per satuan** — BUKAN kelipatan otomatis dari harga PCS. Jadi harga jual per DUS bisa lebih murah (per-PCS-nya) dibanding eceran. Saat input transaksi, harga otomatis terisi dari satuan yang dipilih (tetap bisa diubah manual).
  - UNIQUE(product_id, unit_id) · tepat satu baris dengan `is_base=true` (conversion=1)
  - Contoh: PCS = Rp 15.000 (1) · PACK = Rp 168.000 (12, ≈Rp 14.000/pcs) · DUS = Rp 1.900.000 (144, ≈Rp 13.194/pcs)
- **stores** (id, code, name, owner_name, phone, address, region_id `FK`, latitude, longitude, sales_id `FK`, **price_level_id `FK`**, is_active)
  - = "Toko/Pelanggan" (mis. MEKAR JAYA ELEKTRIK_Leuwiliang); `price_level_id` = grup harga toko
- **salespeople** — bisa di tabel users (role sales) atau tabel terpisah jika perlu data sales non-login.

### Harga & Diskon (Pricing)
- **price_levels** — tingkat/grup harga (id, code[RETAIL/GROSIR/VIP], name, is_default)
- **product_unit_prices** — harga per satuan **per price level** (id, product_unit_id `FK`, price_level_id `FK`, sell_price)
  - UNIQUE(product_unit_id, price_level_id). Harga default (level utama) tetap di `product_units.sell_price`; tabel ini untuk override per grup.
- **customer_special_prices** — harga khusus per toko (id, store_id `FK`, product_id `FK`, unit_id `FK`, sell_price, valid_from, valid_to, is_active)
  - Prioritas tertinggi; berlaku hanya untuk toko & periode tertentu.
- **discount_tiers** — diskon bertingkat per jumlah (id, product_id `FK` nullable, product_unit_id `FK` nullable, price_level_id `FK` nullable, min_qty, discount_percent, valid_from, valid_to)
  - mis. min_qty 12 → 5%, min_qty 48 → 10%. Dipilih tier dengan `min_qty` tertinggi yang ≤ qty pesanan.

> **Urutan resolusi harga jual (prioritas tinggi → rendah):**
> `customer_special_prices` → `product_unit_prices` (sesuai price level toko) → `product_units.sell_price` (default).
> Setelah harga ditetapkan, **diskon bertingkat** (`discount_tiers`) dihitung berdasarkan qty baris.

### Operasional
- **visits** — Kunjungan Sales
  - (id, sales_id `FK`, store_id `FK`, visited_at, latitude, longitude, distance_meter, photo_path, note, channel[toko/wa], is_valid)
- **orders** — Sales Order / Transaksi
  - (id, order_no, store_id `FK`, sales_id `FK`, order_by[toko/wa], order_date, top_days, status[pending/approved/rejected], note, subtotal, discount_total, grand_total, created_by, approved_by, approved_at)
- **order_items**
  - (id, order_id `FK`, product_id `FK`, unit_id `FK`, qty, qty_base, unit_price, discount_percent, line_total)
  - `unit_id` = satuan yang dipilih saat jual (PCS/PACK/DUS); `qty` dalam satuan itu; `qty_base` = qty × konversi (dipakai untuk potong stok)

### Purchasing (pembelian dari supplier)
- **suppliers** (id, code, name, contact_name, phone, email, address, default_top_days, is_active)
- **product_supplier** (pivot) (product_id `FK`, supplier_id `FK`, last_buy_price) — produk bisa dari >1 supplier
- **purchase_requisitions** (id, pr_no, requested_by `FK`, warehouse_id `FK`, status[draft/approved/rejected/closed], note, created_at)
- **purchase_requisition_items** (id, pr_id `FK`, product_id `FK`, qty)
- **purchase_orders** (id, po_no, supplier_id `FK`, warehouse_id `FK`, pr_id `FK` nullable, order_date, top_days, status[draft/approved/sent/partial/received/closed/cancelled], subtotal, discount_total, grand_total, created_by, approved_by, approved_at)
- **purchase_order_items** (id, po_id `FK`, product_id `FK`, unit_id `FK`, qty, qty_base, qty_received_base, unit_cost, discount_percent, line_total)
  - beli dalam satuan apa pun (mis. DUS); `qty_base` = qty × konversi
- **goods_receipts** (id, grn_no, po_id `FK`, warehouse_id `FK`, received_by `FK`, received_at, note) — menambah stok
- **goods_receipt_items** (id, grn_id `FK`, po_item_id `FK`, product_id `FK`, unit_id `FK`, qty, qty_base_received)
  - stok bertambah sebesar `qty_base_received` (selalu dalam satuan dasar)

### Inventory multi-gudang & pengiriman
> **Prinsip Multi-UOM:** stok & semua mutasi **selalu disimpan dalam satuan dasar** (mis. PCS).
> Satuan transaksi (DUS/PACK) hanya untuk input/tampilan; sistem mengonversi memakai
> `product_units.conversion_to_base` sebelum menyentuh stok. Ini menjaga stok tetap konsisten.

- **warehouses** (id, code, name, address, region_id `FK`, is_default, is_active)
- **stocks** (id, product_id `FK`, **warehouse_id `FK`**, qty_on_hand, min_qty) — UNIQUE(product_id, warehouse_id); qty dalam **satuan dasar**
- **stock_movements** (id, product_id `FK`, **warehouse_id `FK`**, type[in/out/adjust/transfer_in/transfer_out], qty, ref_type, ref_id, note, created_by, created_at) — qty dalam **satuan dasar**
- **stock_transfers** (id, transfer_no, from_warehouse_id `FK`, to_warehouse_id `FK`, status, created_by, created_at)
- **stock_transfer_items** (id, transfer_id `FK`, product_id `FK`, qty)
- **deliveries / surat_jalan** (id, order_id `FK`, warehouse_id `FK`, delivery_no, status, shipped_at)

### Keuangan: Piutang (AR) & Hutang (AP)
- **invoices** (id, order_id `FK`, invoice_no, amount, due_date, status[unpaid/partial/paid]) — piutang ke toko
- **payments** (id, invoice_id `FK`, amount, paid_at, method, note)
- **supplier_bills** (id, po_id `FK`, bill_no, amount, due_date, status[unpaid/partial/paid]) — hutang ke supplier (AP)
- **supplier_payments** (id, supplier_bill_id `FK`, amount, paid_at, method, note)

### Target & Konfigurasi
- **targets** (id, period[YYYY-MM], scope[sales/brand/region], scope_id, target_amount, target_qty)
- **settings** (key, value) — konfigurasi global
- **notifications** (bawaan Laravel)
- **audit_logs** (bawaan paket auditing)

### Relasi kunci
```
# Sisi PURCHASING
suppliers 1───* purchase_orders 1───* purchase_order_items *───1 products
purchase_orders 1───* goods_receipts ──(menambah)──► stocks
purchase_orders 1───1 supplier_bills 1───* supplier_payments   (HUTANG/AP)

# INVENTORY (multi-gudang)
warehouses 1───* stocks *───1 products
warehouses 1───* stock_movements
warehouses *───* stock_transfers (from/to)

# Sisi SALES
brands 1───* products *───* order_items *───1 orders *───1 stores
regions 1───* stores 1───* visits ; stores *───1 users(sales)
orders ──(mengurangi via surat jalan)──► stocks
orders 1───1 invoices 1───* payments                          (PIUTANG/AR)
```

---

## 6. Struktur Rute / Halaman (ringkas)

```
/login, /logout, /profile
/dashboard

# Sales (lapangan & SPV)
/visits                 daftar & tambah kunjungan (GPS check-in)
/orders                 daftar sales order
/orders/create          buat order baru
/orders/{id}/edit       edit order

# Laporan / Pencapaian
/reports/brand          pencapaian brand
/reports/sales          pencapaian sales
/reports/store          pencapaian toko
/reports/top-products   produk terlaris
/reports/target         target vs realisasi
/reports/receivables    piutang & jatuh tempo

# Master data (admin)
/master/products, /master/brands, /master/stores,
/master/regions, /master/users, /master/targets
/master/units, /master/price-levels      satuan & tingkat harga
/master/discount-tiers                    diskon bertingkat
/master/special-prices                    harga khusus per pelanggan

# Purchasing (purchasing/admin)
/purchasing/suppliers       master supplier
/purchasing/requisitions    daftar & buat PR
/purchasing/orders          daftar & buat PO
/purchasing/orders/{id}     detail/approval PO
/purchasing/receipts        penerimaan barang (GRN)
/purchasing/bills           hutang supplier (AP)
/reports/purchasing         laporan pembelian

# Inventory multi-gudang (gudang/admin)
/master/warehouses          master gudang
/stock                      daftar stok per gudang
/stock/movements            kartu stok / mutasi
/stock/transfers            transfer antar-gudang
/deliveries                 surat jalan / pengiriman

# Sistem
/settings, /audit-logs, /notifications
```

---

## 7. Roadmap Implementasi (bertahap)

| Fase | Isi | Hasil |
|------|-----|-------|
| **0. Setup** | Init Laravel, DB, auth, RBAC, layout, Tailwind | Kerangka aplikasi siap |
| **1. Master Data** | Brand, kategori, produk + **multi-satuan/konversi (UOM)** + **harga (price level/diskon bertingkat)**, toko, supplier, **gudang**, wilayah, user, sales | CRUD master lengkap |
| **2. Inventory multi-gudang** | Stok per gudang (satuan dasar), kartu stok, transfer antar-gudang, alert menipis, **konversi satuan otomatis** | Fondasi stok akurat |
| **3. Purchasing** | Supplier, PR, PO + approval, penerimaan barang (GRN → stok +) | Siklus beli lengkap |
| **4. Sales — Kunjungan** | Kunjungan + GPS check-in + foto | Sales bisa catat kunjungan |
| **5. Sales — Order & Transaksi** | Buat order, item, approval, surat jalan (stok −) | Alur jual lengkap |
| **6. Dashboard & Laporan** | Grafik, pencapaian brand/sales/toko, produk terlaris, laporan pembelian | Laporan setara + melebihi MyKAS |
| **7. Keuangan** | Piutang (AR) + Hutang (AP), invoice, pembayaran, reminder jatuh tempo | Kontrol tagihan dua arah |
| **8. Target & Notifikasi** | Target vs realisasi; notifikasi in-app + email | Kontrol target & pengingat |
| **9. PWA & Polish** | Mode offline, audit log, ekspor PDF/Excel, peta rute, hardening | Siap produksi |

> **Catatan:** Setiap fase menghasilkan aplikasi yang bisa dipakai (incremental).
> Inventory (fase 2) sengaja didahulukan karena jadi fondasi purchasing & sales.
> Notifikasi WhatsApp masuk fase lanjut (lihat bagian F), bukan rilis awal.

---

## 8. Keputusan yang Sudah Diambil

- ✅ **Stack:** Laravel 11 + MySQL.
- ✅ **Cakupan:** rancang lengkap dulu, lalu implementasi bertahap.
- ✅ **Purchasing disatukan** dalam satu aplikasi dengan sales (siklus beli–stok–jual).
- ✅ **Multi-gudang:** ya, dengan transfer antar-gudang.
- ✅ **Notifikasi:** email + in-app dulu; WhatsApp ditunda ke fase lanjut.
- ✅ **PPN/Pajak:** ya — PO & invoice mendukung PPN. Tiap dokumen punya DPP (subtotal setelah diskon), nilai PPN (tarif dapat dikonfigurasi, default 11%), dan total termasuk pajak. Disiapkan flag pajak per item agar fleksibel (kena/tidak kena pajak).
- ✅ **Metode HPP:** rata-rata bergerak (Moving Average). Setiap penerimaan barang (GRN) memperbarui harga rata-rata; barang keluar dinilai pada rata-rata saat itu untuk hitung laba kotor.
- ✅ **Stok tidak boleh minus:** transaksi keluar ditolak bila stok kurang (`allow_negative_stock=false`).
- ✅ **Tarif PPN tidak editable per transaksi**, tapi dapat diubah di Pengaturan (antisipasi regulasi); dokumen lama pakai tarif snapshot saat dibuat.
- ✅ **Approval bertingkat (multi-level)** untuk PR/PO/Order berdasarkan nilai dokumen, dikonfigurasi via flow & step (lihat `03-aturan-bisnis.md` §7b); konfigurasi contoh dipakai default, diubah di Pengaturan. Pembuat tak boleh approve sendiri.
- ✅ **Reservasi stok: tidak** (MVP) — stok dipotong saat surat jalan.
- ✅ **Diskon:** tier otomatis + override manual (menggantikan tier, tercatat audit), tidak ditumpuk.
- ✅ **Role Finance & batasan gudang per petugas ditunda** (MVP) — AR/AP oleh Admin; gudang lihat semua.

### Dampak ke database (akibat keputusan PPN & HPP)
- `purchase_orders` & `orders`: tambah kolom `tax_percent`, `tax_amount`, `dpp`, `grand_total` (sudah termasuk pajak).
- `purchase_order_items` & `order_items`: tambah `is_taxable`.
- `products` / `stocks`: tambah `avg_cost` (harga pokok rata-rata berjalan).
- `stock_movements`: tambah `unit_cost` untuk jejak HPP saat mutasi.

## 9. Pertanyaan Terbuka (sisa — bersifat operasional, tidak menghambat development)

1. **Nama final aplikasi** — "DistroHub" hanya nama kerja.
2. **Hosting** — VPS sendiri, shared hosting, atau cloud (Niagahoster/Hostinger/AWS)?
3. **Data awal** — apakah ada data lama (produk/toko/sales/supplier) yang perlu diimpor?

> Semua keputusan yang memengaruhi struktur data & logika inti sudah final. Siap masuk Fase 0.

---

_Dokumen ini akan diperbarui seiring keputusan diambil. Setelah disetujui,
implementasi dimulai dari Fase 0._
