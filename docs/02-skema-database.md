# Skema Database Detail — DistroHub

> Pendamping `01-rancangan-aplikasi.md`. Dokumen ini definisi tabel siap-migration (Laravel 11 / MySQL 8).
> Konvensi: semua tabel pakai `id` BIGINT auto-increment, `created_at`/`updated_at` (timestamps),
> dan `deleted_at` (soft delete) kecuali tabel pivot/transaksi yang ditandai. Nama tabel jamak, snake_case.

---

## 1. Konvensi Umum

| Aturan | Keterangan |
|--------|------------|
| Primary key | `id` BIGINT UNSIGNED AUTO_INCREMENT |
| Timestamps | `created_at`, `updated_at` (nullable TIMESTAMP) |
| Soft delete | `deleted_at` pada master data (produk, toko, supplier, user, dll) |
| Uang | `DECIMAL(18,2)` |
| Kuantitas | `DECIMAL(18,3)` (mendukung pecahan, mis. 1,5 kg) |
| Persen | `DECIMAL(5,2)` (0–100) |
| Koordinat | `DECIMAL(10,7)` untuk latitude/longitude |
| Status/enum | kolom `ENUM` atau `VARCHAR` + constant di model |
| Audit pembuat | `created_by`, `updated_by`, `approved_by` → FK ke `users.id` |
| Charset | `utf8mb4_unicode_ci` |

---

## 2. Diagram ERD (Mermaid)

> Render di editor yang mendukung Mermaid (VS Code + ekstensi, GitHub, dll).

```mermaid
erDiagram
    users ||--o{ stores : "sales"
    regions ||--o{ stores : ""
    regions ||--o{ warehouses : ""
    price_levels ||--o{ stores : ""

    brands ||--o{ products : ""
    product_categories ||--o{ products : ""
    units ||--o{ product_units : ""
    products ||--o{ product_units : ""
    product_units ||--o{ product_unit_prices : ""
    price_levels ||--o{ product_unit_prices : ""
    products ||--o{ customer_special_prices : ""
    stores ||--o{ customer_special_prices : ""
    products ||--o{ discount_tiers : ""

    suppliers ||--o{ purchase_orders : ""
    products }o--o{ suppliers : "product_supplier"
    purchase_requisitions ||--o{ purchase_requisition_items : ""
    purchase_orders ||--o{ purchase_order_items : ""
    purchase_requisitions ||--o| purchase_orders : ""
    purchase_orders ||--o{ goods_receipts : ""
    goods_receipts ||--o{ goods_receipt_items : ""
    purchase_orders ||--o| supplier_bills : ""
    supplier_bills ||--o{ supplier_payments : ""

    warehouses ||--o{ stocks : ""
    products ||--o{ stocks : ""
    warehouses ||--o{ stock_movements : ""
    products ||--o{ stock_movements : ""
    warehouses ||--o{ stock_transfers : "from/to"
    stock_transfers ||--o{ stock_transfer_items : ""

    stores ||--o{ visits : ""
    users ||--o{ visits : "sales"
    stores ||--o{ orders : ""
    users ||--o{ orders : "sales"
    orders ||--o{ order_items : ""
    orders ||--o| deliveries : ""
    orders ||--o| invoices : ""
    invoices ||--o{ payments : ""

    units ||--o{ order_items : ""
    units ||--o{ purchase_order_items : ""
```

---

## 3. Master Data

### 3.1 `users`
| Kolom | Tipe | Ket |
|-------|------|-----|
| id | bigint PK | |
| name | varchar(120) | |
| email | varchar(150) UNIQUE | login |
| password | varchar(255) | hashed |
| phone | varchar(25) nullable | |
| photo | varchar(255) nullable | path avatar |
| region_id | bigint FK→regions nullable | wilayah kerja (sales/SPV) |
| is_active | boolean default 1 | |
| email_verified_at, remember_token | bawaan Laravel | |

> Role memakai paket `spatie/laravel-permission` (`roles`, `permissions`, `model_has_roles`, dll) — tidak didefinisikan manual.

### 3.2 `regions` (wilayah, hierarkis)
| Kolom | Tipe | Ket |
|-------|------|-----|
| id | bigint PK | |
| parent_id | bigint FK→regions nullable | mis. Bogor > Cibinong |
| name | varchar(100) | |
| is_active | boolean default 1 | |

### 3.3 `brands`
| Kolom | Tipe | Ket |
|-------|------|-----|
| id | bigint PK | |
| name | varchar(100) UNIQUE | Philips, Schneider, dll |
| logo | varchar(255) nullable | |
| is_active | boolean default 1 | |

### 3.4 `product_categories`
| id | bigint PK |
| name | varchar(100) |
| parent_id | bigint FK→product_categories nullable |
| is_active | boolean default 1 |

### 3.5 `units` (master satuan global)
| Kolom | Tipe | Ket |
|-------|------|-----|
| id | bigint PK | |
| code | varchar(20) UNIQUE | PCS, PACK, DUS, BOX, KONTAINER |
| name | varchar(50) | |

### 3.6 `products`
| Kolom | Tipe | Ket |
|-------|------|-----|
| id | bigint PK | |
| code | varchar(40) UNIQUE | kode/SKU |
| name | varchar(180) | |
| brand_id | bigint FK→brands | |
| category_id | bigint FK→product_categories nullable | |
| base_unit_id | bigint FK→units | satuan dasar penyimpanan stok |
| description | text nullable | |
| is_active | boolean default 1 | |
| deleted_at | softdelete | |

> Harga TIDAK di sini — ada di `product_units` & turunannya.

### 3.7 `product_units` (satuan + konversi + harga default)
| Kolom | Tipe | Ket |
|-------|------|-----|
| id | bigint PK | |
| product_id | bigint FK→products | |
| unit_id | bigint FK→units | |
| conversion_to_base | decimal(18,3) | jumlah satuan dasar dalam 1 satuan ini |
| is_base | boolean default 0 | tepat satu true per produk (conversion=1) |
| barcode | varchar(50) nullable | barcode per satuan |
| purchase_price | decimal(18,2) default 0 | harga beli acuan |
| sell_price | decimal(18,2) default 0 | harga jual default (level utama) |

Index: UNIQUE(`product_id`,`unit_id`).

### 3.8 `stores` (toko/pelanggan)
| Kolom | Tipe | Ket |
|-------|------|-----|
| id | bigint PK | |
| code | varchar(30) UNIQUE | mis. 01000 |
| name | varchar(180) | |
| owner_name | varchar(120) nullable | |
| phone | varchar(25) nullable | |
| address | text nullable | |
| region_id | bigint FK→regions nullable | |
| price_level_id | bigint FK→price_levels nullable | grup harga |
| sales_id | bigint FK→users nullable | sales penanggung jawab |
| latitude, longitude | decimal(10,7) nullable | titik lokasi (geofence) |
| credit_limit | decimal(18,2) default 0 | batas piutang (opsional) |
| is_active | boolean default 1 | |
| deleted_at | softdelete | |

### 3.9 `warehouses` (gudang)
| Kolom | Tipe | Ket |
|-------|------|-----|
| id | bigint PK | |
| code | varchar(30) UNIQUE | |
| name | varchar(120) | |
| address | text nullable | |
| region_id | bigint FK→regions nullable | |
| is_default | boolean default 0 | gudang utama |
| is_active | boolean default 1 | |

---

## 4. Harga & Diskon (Pricing)

### 4.1 `price_levels`
| id | bigint PK |
| code | varchar(20) UNIQUE — RETAIL/GROSIR/VIP |
| name | varchar(60) |
| is_default | boolean default 0 |

### 4.2 `product_unit_prices` (harga per satuan per level)
| Kolom | Tipe | Ket |
|-------|------|-----|
| id | bigint PK | |
| product_unit_id | bigint FK→product_units | |
| price_level_id | bigint FK→price_levels | |
| sell_price | decimal(18,2) | |

Index: UNIQUE(`product_unit_id`,`price_level_id`).

### 4.3 `customer_special_prices` (harga khusus per toko)
| Kolom | Tipe | Ket |
|-------|------|-----|
| id | bigint PK | |
| store_id | bigint FK→stores | |
| product_id | bigint FK→products | |
| unit_id | bigint FK→units | |
| sell_price | decimal(18,2) | |
| valid_from | date nullable | |
| valid_to | date nullable | |
| is_active | boolean default 1 | |

Index: (`store_id`,`product_id`,`unit_id`).

### 4.4 `discount_tiers` (diskon bertingkat / quantity break)
| Kolom | Tipe | Ket |
|-------|------|-----|
| id | bigint PK | |
| product_id | bigint FK→products nullable | scope produk |
| product_unit_id | bigint FK→product_units nullable | scope satuan |
| price_level_id | bigint FK→price_levels nullable | scope grup harga |
| min_qty | decimal(18,3) | ambang batas qty (dalam satuan transaksi) |
| discount_percent | decimal(5,2) | |
| valid_from, valid_to | date nullable | |

> Pilih tier dengan `min_qty` tertinggi yang ≤ qty baris. Detail di `03-aturan-bisnis.md`.

---

## 5. Purchasing

### 5.1 `suppliers`
| id | bigint PK |
| code | varchar(30) UNIQUE |
| name | varchar(180) |
| contact_name | varchar(120) nullable |
| phone | varchar(25) nullable |
| email | varchar(150) nullable |
| address | text nullable |
| default_top_days | smallint default 0 — TOP beli (hari) |
| is_active | boolean default 1 |
| deleted_at | softdelete |

### 5.2 `product_supplier` (pivot)
| product_id | bigint FK→products |
| supplier_id | bigint FK→suppliers |
| last_buy_price | decimal(18,2) nullable |
PRIMARY KEY(`product_id`,`supplier_id`). Tanpa timestamps.

### 5.3 `purchase_requisitions` (PR)
| id | bigint PK |
| pr_no | varchar(30) UNIQUE |
| warehouse_id | bigint FK→warehouses |
| requested_by | bigint FK→users |
| status | enum(draft, approved, rejected, closed) default draft |
| note | text nullable |
| approved_by | bigint FK→users nullable |
| approved_at | timestamp nullable |

### 5.4 `purchase_requisition_items`
| id | bigint PK |
| pr_id | bigint FK→purchase_requisitions (cascade) |
| product_id | bigint FK→products |
| qty | decimal(18,3) |

### 5.5 `purchase_orders` (PO)
| Kolom | Tipe | Ket |
|-------|------|-----|
| id | bigint PK | |
| po_no | varchar(30) UNIQUE | |
| supplier_id | bigint FK→suppliers | |
| warehouse_id | bigint FK→warehouses | gudang tujuan |
| pr_id | bigint FK→purchase_requisitions nullable | asal PR |
| order_date | date | |
| top_days | smallint default 0 | termin pembayaran |
| status | enum(draft, approved, sent, partial, received, closed, cancelled) default draft | |
| subtotal | decimal(18,2) | sebelum diskon & pajak |
| discount_total | decimal(18,2) default 0 | |
| dpp | decimal(18,2) | subtotal − diskon |
| tax_percent | decimal(5,2) default 11 | |
| tax_amount | decimal(18,2) default 0 | |
| grand_total | decimal(18,2) | dpp + pajak |
| note | text nullable | |
| created_by, approved_by | bigint FK→users | |
| approved_at | timestamp nullable | |

### 5.6 `purchase_order_items`
| Kolom | Tipe | Ket |
|-------|------|-----|
| id | bigint PK | |
| po_id | bigint FK→purchase_orders (cascade) | |
| product_id | bigint FK→products | |
| unit_id | bigint FK→units | satuan beli (mis. DUS) |
| qty | decimal(18,3) | dalam satuan beli |
| qty_base | decimal(18,3) | = qty × konversi |
| qty_received_base | decimal(18,3) default 0 | akumulasi diterima (satuan dasar) |
| unit_cost | decimal(18,2) | harga per satuan beli |
| discount_percent | decimal(5,2) default 0 | |
| is_taxable | boolean default 1 | |
| line_total | decimal(18,2) | |

### 5.7 `goods_receipts` (GRN / penerimaan)
| id | bigint PK |
| grn_no | varchar(30) UNIQUE |
| po_id | bigint FK→purchase_orders |
| warehouse_id | bigint FK→warehouses |
| received_by | bigint FK→users |
| received_at | datetime |
| note | text nullable |

### 5.8 `goods_receipt_items`
| Kolom | Tipe | Ket |
|-------|------|-----|
| id | bigint PK | |
| grn_id | bigint FK→goods_receipts (cascade) | |
| po_item_id | bigint FK→purchase_order_items | |
| product_id | bigint FK→products | |
| unit_id | bigint FK→units | |
| qty | decimal(18,3) | satuan terima |
| qty_base_received | decimal(18,3) | menambah stok |
| unit_cost | decimal(18,2) | untuk hitung HPP rata-rata |

---

## 6. Inventory & Pengiriman

### 6.1 `stocks` (saldo stok per gudang — satuan dasar)
| Kolom | Tipe | Ket |
|-------|------|-----|
| id | bigint PK | |
| product_id | bigint FK→products | |
| warehouse_id | bigint FK→warehouses | |
| qty_on_hand | decimal(18,3) default 0 | satuan dasar |
| avg_cost | decimal(18,2) default 0 | HPP rata-rata bergerak |
| min_qty | decimal(18,3) default 0 | ambang alert |

Index: UNIQUE(`product_id`,`warehouse_id`).

### 6.2 `stock_movements` (kartu stok)
| Kolom | Tipe | Ket |
|-------|------|-----|
| id | bigint PK | |
| product_id | bigint FK→products | |
| warehouse_id | bigint FK→warehouses | |
| type | enum(in, out, adjust, transfer_in, transfer_out) | |
| qty | decimal(18,3) | + masuk / − keluar (satuan dasar) |
| unit_cost | decimal(18,2) nullable | HPP saat mutasi |
| balance_after | decimal(18,3) nullable | saldo setelah mutasi (audit) |
| ref_type | varchar(40) nullable | mis. goods_receipt, order, transfer |
| ref_id | bigint nullable | id dokumen sumber |
| note | varchar(255) nullable | |
| created_by | bigint FK→users | |
| created_at | timestamp | |

Index: (`product_id`,`warehouse_id`,`created_at`).

### 6.3 `stock_transfers`
| id | bigint PK |
| transfer_no | varchar(30) UNIQUE |
| from_warehouse_id | bigint FK→warehouses |
| to_warehouse_id | bigint FK→warehouses |
| status | enum(draft, completed, cancelled) default draft |
| note | text nullable |
| created_by | bigint FK→users |

### 6.4 `stock_transfer_items`
| id | bigint PK |
| transfer_id | bigint FK→stock_transfers (cascade) |
| product_id | bigint FK→products |
| qty | decimal(18,3) — satuan dasar |

### 6.5 `deliveries` (surat jalan)
| id | bigint PK |
| delivery_no | varchar(30) UNIQUE |
| order_id | bigint FK→orders |
| warehouse_id | bigint FK→warehouses |
| status | enum(draft, shipped, delivered, cancelled) default draft |
| shipped_at | datetime nullable |
| note | text nullable |
| created_by | bigint FK→users |

---

## 7. Sales

### 7.1 `visits` (kunjungan sales)
| Kolom | Tipe | Ket |
|-------|------|-----|
| id | bigint PK | |
| sales_id | bigint FK→users | |
| store_id | bigint FK→stores | |
| visited_at | datetime | |
| latitude, longitude | decimal(10,7) nullable | titik check-in |
| distance_meter | int nullable | jarak ke titik toko (geofence) |
| is_valid | boolean default 1 | lolos validasi geofence |
| photo_path | varchar(255) nullable | bukti foto |
| channel | enum(toko, wa) default toko | |
| note | text nullable | |

### 7.2 `orders` (sales order / transaksi)
| Kolom | Tipe | Ket |
|-------|------|-----|
| id | bigint PK | |
| order_no | varchar(30) UNIQUE | mis. SO-010626-0001 |
| store_id | bigint FK→stores | |
| sales_id | bigint FK→users | |
| warehouse_id | bigint FK→warehouses | gudang sumber barang |
| order_by | enum(toko, wa) | sumber order |
| order_date | date | |
| top_days | smallint default 0 | |
| status | enum(pending, approved, rejected, delivered, closed, cancelled) default pending | |
| subtotal | decimal(18,2) | |
| discount_total | decimal(18,2) default 0 | |
| dpp | decimal(18,2) | |
| tax_percent | decimal(5,2) default 11 | |
| tax_amount | decimal(18,2) default 0 | |
| grand_total | decimal(18,2) | |
| note | text nullable | |
| created_by, approved_by | bigint FK→users | |
| approved_at | timestamp nullable | |

### 7.3 `order_items`
| Kolom | Tipe | Ket |
|-------|------|-----|
| id | bigint PK | |
| order_id | bigint FK→orders (cascade) | |
| product_id | bigint FK→products | |
| unit_id | bigint FK→units | satuan jual |
| qty | decimal(18,3) | satuan jual |
| qty_base | decimal(18,3) | = qty × konversi (potong stok) |
| unit_price | decimal(18,2) | hasil resolusi harga |
| discount_percent | decimal(5,2) default 0 | dari diskon bertingkat / manual |
| is_taxable | boolean default 1 | |
| cost_at_sale | decimal(18,2) nullable | HPP saat jual (untuk laba) |
| line_total | decimal(18,2) | |

---

## 8. Keuangan: Piutang (AR) & Hutang (AP)

### 8.1 `invoices` (piutang ke toko)
| id | bigint PK |
| invoice_no | varchar(30) UNIQUE |
| order_id | bigint FK→orders |
| amount | decimal(18,2) |
| paid_amount | decimal(18,2) default 0 |
| due_date | date |
| status | enum(unpaid, partial, paid) default unpaid |

### 8.2 `payments` (pembayaran toko)
| id | bigint PK |
| invoice_id | bigint FK→invoices |
| amount | decimal(18,2) |
| paid_at | date |
| method | varchar(40) — cash/transfer/giro |
| note | varchar(255) nullable |
| created_by | bigint FK→users |

### 8.3 `supplier_bills` (hutang ke supplier / AP)
| id | bigint PK |
| bill_no | varchar(30) UNIQUE |
| po_id | bigint FK→purchase_orders |
| amount | decimal(18,2) |
| paid_amount | decimal(18,2) default 0 |
| due_date | date |
| status | enum(unpaid, partial, paid) default unpaid |

### 8.4 `supplier_payments`
| id | bigint PK |
| supplier_bill_id | bigint FK→supplier_bills |
| amount | decimal(18,2) |
| paid_at | date |
| method | varchar(40) |
| note | varchar(255) nullable |
| created_by | bigint FK→users |

---

## 9. Target, Konfigurasi & Sistem

### 9.1 `targets`
| id | bigint PK |
| period | char(7) — format YYYY-MM |
| scope | enum(sales, brand, region) |
| scope_id | bigint — id sales/brand/region |
| target_amount | decimal(18,2) default 0 |
| target_qty | decimal(18,3) default 0 |
Index: UNIQUE(`period`,`scope`,`scope_id`).

### 9.2 `settings`
| key | varchar(80) PK |
| value | text nullable |
| group | varchar(40) nullable |

### 9.4 Approval Bertingkat (multi-level)

#### `approval_flows`
| Kolom | Tipe | Ket |
|-------|------|-----|
| id | bigint PK | |
| doc_type | enum(pr, po, order) | jenis dokumen |
| name | varchar(80) | mis. "SO Besar" |
| min_amount | decimal(18,2) default 0 | grand_total ≥ |
| max_amount | decimal(18,2) nullable | grand_total ≤ (null = tak terbatas) |
| prevent_self_approval | boolean default 1 | pembuat tak boleh approve sendiri |
| is_active | boolean default 1 | |

> Pemilihan flow: `doc_type` cocok & `grand_total` ∈ [min_amount, max_amount] & aktif. Rentang tidak boleh tumpang-tindih per doc_type.

#### `approval_steps`
| Kolom | Tipe | Ket |
|-------|------|-----|
| id | bigint PK | |
| flow_id | bigint FK→approval_flows (cascade) | |
| level | smallint | urutan 1,2,3… |
| approver_role | varchar(40) | kode role penyetuju (spv/admin/super-admin/…) |
| label | varchar(60) nullable | |

Index: UNIQUE(`flow_id`,`level`).

#### `document_approvals` (instance per dokumen)
| Kolom | Tipe | Ket |
|-------|------|-----|
| id | bigint PK | |
| doc_type | enum(pr, po, order) | |
| doc_id | bigint | id dokumen terkait |
| level | smallint | |
| approver_role | varchar(40) | role yang diharapkan |
| status | enum(pending, approved, rejected) default pending | |
| approver_id | bigint FK→users nullable | yang benar-benar memproses |
| note | varchar(255) nullable | |
| acted_at | timestamp nullable | |

Index: (`doc_type`,`doc_id`,`level`). Dibuat saat dokumen diajukan; diproses berurutan per level.

### 9.3 Bawaan paket
- `notifications` (notifikasi Laravel) — id (uuid), type, notifiable, data, read_at.
- `audit_logs` (owen-it/laravel-auditing) — user_id, event, auditable_type/id, old_values, new_values, url, ip_address, created_at.
- `jobs`, `failed_jobs` (queue), `sessions`, `cache` (bawaan Laravel).

---

## 10. Catatan Index & Integritas

- Semua FK pakai `ON DELETE RESTRICT` kecuali item dokumen (`*_items`) yang `CASCADE` mengikuti induknya.
- Index tambahan untuk performa laporan: `orders(order_date, sales_id)`, `orders(store_id)`,
  `order_items(product_id)`, `purchase_orders(order_date, supplier_id)`, `visits(sales_id, visited_at)`,
  `stock_movements(product_id, warehouse_id, created_at)`.
- Nomor dokumen (`order_no`, `po_no`, dll) UNIQUE + di-generate berurutan (lihat `03-aturan-bisnis.md` §penomoran).

---

_Selanjutnya: `03-aturan-bisnis.md` (logika & state machine) dan `04-matriks-hak-akses.md` (RBAC)._
