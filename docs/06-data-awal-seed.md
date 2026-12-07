# Data Awal / Seed — DistroHub

> Data master minimum yang ditanam saat instalasi (database seeder) agar aplikasi langsung bisa dipakai
> & ditest. Data contoh (produk/toko) ditandai _CONTOH_ — diganti data riil saat go-live atau diimpor.

---

## 1. Roles & Permissions (`RolePermissionSeeder`)

Roles: `super-admin`, `admin`, `spv`, `sales`, `purchasing`, `gudang`.

Permissions di-generate dari daftar di `04-matriks-hak-akses.md` (format `<modul>.<aksi>`), lalu di-assign
ke tiap role sesuai matriks. `super-admin` di-bypass via `Gate::before`.

```
modul: master.product, master.brand, master.unit, master.store, master.supplier,
       master.warehouse, master.region, master.user, pricing.level, pricing.special,
       pricing.tier, visit, order, pr, po, grn, ap, stock, transfer, delivery,
       ar, report.sales, report.purchasing, report.stock, target, settings, audit, role
aksi : view, create, update, delete, approve, export, payment, set, manage
```

---

## 2. User Awal (`UserSeeder`)

| Nama | Email | Role | Password (awal) |
|------|-------|------|-----------------|
| Super Admin | admin@distrohub.test | super-admin | `password` (wajib ganti) |
| Back Office | bo@distrohub.test | admin | `password` |
| Supervisor | spv@distrohub.test | spv | `password` |
| Purchasing | beli@distrohub.test | purchasing | `password` |
| Gudang | gudang@distrohub.test | gudang | `password` |
| Faridh _(CONTOH)_ | faridh@distrohub.test | sales | `password` |

> Untuk produksi: hanya buat Super Admin, sisanya dibuat lewat aplikasi.

---

## 3. Units (`UnitSeeder`) — satuan global

| code | name |
|------|------|
| PCS | Pieces |
| PACK | Pack |
| LUSIN | Lusin (12) |
| DUS | Dus / Karton |
| BOX | Box |
| ROLL | Roll |
| METER | Meter |
| KONTAINER | Kontainer |

---

## 4. Price Levels (`PriceLevelSeeder`)

| code | name | is_default |
|------|------|:----------:|
| RETAIL | Retail / Eceran | ✅ |
| GROSIR | Grosir | — |
| VIP | Pelanggan VIP | — |

---

## 5. Brands (`BrandSeeder`) — dari data nyata MyKAS

Philips, Schneider, Panasonic, Supreme, Legrand, Orenchi, Pila, Cable Ties, Quantum, Vivan, Shukaku.

---

## 6. Product Categories (`CategorySeeder`) — contoh

Lampu, Kabel, Saklar & Stop Kontak, MCB & Proteksi, Isolasi, Aksesori (Cable Ties), Regulator Gas, Lainnya.

---

## 7. Regions (`RegionSeeder`) — wilayah Bogor (dari data nyata)

```
Bogor
 ├─ Cibinong
 ├─ Leuwiliang
 ├─ Gunung Putri
 ├─ Tanah Sareal
 ├─ Bogor Utara
 ├─ Bogor Tengah
 ├─ Cigudeg
 └─ Tenjo
```

---

## 8. Warehouses (`WarehouseSeeder`)

| code | name | is_default |
|------|------|:----------:|
| WH-PUSAT | Gudang Pusat | ✅ |
| WH-CABANG1 _(CONTOH)_ | Gudang Cabang 1 | — |

---

## 9. Settings (`SettingSeeder`) — konfigurasi global

| key | value | group |
|-----|-------|-------|
| `app_name` | DistroHub | umum |
| `default_tax_percent` | 11 | pajak (dapat diubah admin → dokumen baru) |
| `tax_editable_per_document` | false | pajak (tidak editable saat transaksi) |
| `geofence_radius_m` | 100 | kunjungan |
| `default_top_days` | 30 | penjualan |
| `allow_negative_stock` | false | inventory (terkunci — stok tak boleh minus) |
| `prevent_self_approval` | true | approval (pembuat tak boleh approve sendiri) |
| `low_stock_alert` | true | inventory |
| `document_prefix_so` | SO | penomoran |
| `document_prefix_po` | PO | penomoran |
| `currency` | IDR | umum |

---

## 9b. Approval Flows (`ApprovalFlowSeeder`)

Konfigurasi awal approval bertingkat (bisa diubah di Pengaturan). Rentang per `doc_type` tidak tumpang-tindih.

**Sales Order (`order`):**
| Flow | min – max | Level 1 | Level 2 | Level 3 |
|------|-----------|---------|---------|---------|
| SO Kecil | 0 – 5.000.000 | spv | — | — |
| SO Sedang | 5.000.001 – 50.000.000 | spv | admin | — |
| SO Besar | > 50.000.000 | spv | admin | super-admin |

**Purchase Order (`po`):**
| Flow | min – max | Level 1 | Level 2 |
|------|-----------|---------|---------|
| PO Standar | 0 – 25.000.000 | purchasing | — |
| PO Besar | > 25.000.000 | purchasing | admin |

**Purchase Requisition (`pr`):**
| Flow | min – max | Level 1 |
|------|-----------|---------|
| PR Default | semua | admin |

> Angka di atas contoh awal — sesuaikan dengan kebijakan perusahaan saat go-live.

---

## 10. Data Contoh untuk Testing (opsional, `DemoSeeder`)

> Hanya untuk environment dev/staging — JANGAN dijalankan di produksi.

- **Produk contoh** (dengan multi-satuan & harga):
  - `PILA HB MV 3.7K lm 38W 865 E27` — brand Pila, base PCS; PCS=1 (jual 15.000), PACK=12 (168.000), DUS=144 (1.900.000).
  - `CABLE TIES 3.6 x 300 MM ISI 100 PCS WHITE` — brand Cable Ties, base PCS.
  - `Cu/PVC/PVC (NYM) 2x1.5 mm2` — brand Supreme, base METER/ROLL.
- **Toko contoh:** MEKAR JAYA ELEKTRIK (Leuwiliang), CV. HASCO KREASI UTAMA (Cigudeg), CAHAYA RESTU (Cibinong) — dengan koordinat & price level.
- **Supplier contoh:** PT Philips Indonesia, PT Schneider, dll (default TOP 30 hari).
- **Stok awal** beberapa produk di Gudang Pusat + diskon bertingkat contoh (≥12 → 5%, ≥48 → 10%).

---

## 11. Urutan Eksekusi Seeder (`DatabaseSeeder`)

```
1. RolePermissionSeeder   (roles & permissions dulu)
2. UserSeeder
3. UnitSeeder
4. PriceLevelSeeder
5. BrandSeeder
6. CategorySeeder
7. RegionSeeder
8. WarehouseSeeder
9. SettingSeeder
10. ApprovalFlowSeeder    (flow & step approval bertingkat)
11. DemoSeeder            (hanya non-produksi: php artisan db:seed --class=DemoSeeder)
```

> Perintah: `php artisan migrate --seed` (produksi tanpa DemoSeeder).
