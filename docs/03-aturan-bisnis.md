# Aturan Bisnis & Alur Proses — DistroHub

> Pendamping `01-rancangan-aplikasi.md` & `02-skema-database.md`.
> Dokumen ini mengunci logika yang rawan salah sebelum coding: konversi satuan, resolusi harga,
> diskon bertingkat, HPP rata-rata, posting stok, state machine status dokumen, dan penomoran.

---

## 1. Konversi Satuan (Multi-UOM)

**Prinsip:** stok & semua mutasi disimpan dalam **satuan dasar** (`products.base_unit_id`).
Satuan transaksi hanya untuk input/tampilan.

```
qty_base = qty × product_units.conversion_to_base
```

Contoh: jual 2 PACK (1 PACK = 12 PCS) → `qty_base = 2 × 12 = 24 PCS`.

**Aturan:**
- Tiap produk WAJIB punya tepat satu `product_units` dengan `is_base = true` & `conversion_to_base = 1`.
- `conversion_to_base` harus > 0.
- Saat menampilkan stok, sistem boleh memformat balik ke satuan besar (mis. 1.411 PCS → "9 DUS 9 PACK 7 PCS") hanya untuk tampilan; nilai tersimpan tetap base.
- Mengubah `conversion_to_base` setelah ada transaksi: TIDAK boleh mengubah baris lama (qty_base sudah terkunci); hanya berlaku untuk transaksi baru.

---

## 2. Resolusi Harga Jual

Saat menambah item order, harga `unit_price` ditentukan dengan urutan prioritas:

```
1. customer_special_prices  → cocok store_id + product_id + unit_id + tanggal berlaku & is_active
2. product_unit_prices       → cocok product_unit (product+unit) + price_level_id toko
3. product_units.sell_price  → harga default satuan
```

Ambil yang **pertama ketemu** dari atas. Harga hasil tetap **boleh diubah manual** oleh user berwenang
(perubahan dicatat di audit log).

### Pseudocode
```
function resolveSellPrice(store, product, unit, date):
    sp = customerSpecialPrice(store, product, unit, date)   # valid_from..valid_to, is_active
    if sp: return sp.sell_price

    pu = productUnit(product, unit)
    if store.price_level_id:
        pl = productUnitPrice(pu, store.price_level_id)
        if pl: return pl.sell_price

    return pu.sell_price        # default
```

---

## 3. Diskon Bertingkat (Quantity Break)

Setelah harga didapat, hitung diskon dari `discount_tiers` berdasarkan `qty` baris (satuan transaksi).

**Aturan pemilihan tier:**
- Saring tier yang scope-nya cocok: `product_unit_id` ATAU `product_id` ATAU `price_level_id` (yang paling spesifik diutamakan) dan tanggal berlaku valid.
- Dari yang cocok, pilih tier dengan `min_qty` **tertinggi** yang masih `≤ qty`.
- Jika tidak ada tier cocok → diskon 0% (atau diskon manual jika diinput).

Contoh tabel (produk X):
| min_qty | discount_percent |
|--------:|------------------:|
| 12 | 5 |
| 48 | 10 |

- Beli 10 → tidak ada tier ≤ 10 → 0%
- Beli 30 → tier tertinggi ≤ 30 = (12 → 5%) → **5%**
- Beli 60 → tier tertinggi ≤ 60 = (48 → 10%) → **10%**

### Override manual (KEPUTUSAN)
- Diskon tier **dihitung otomatis** sebagai default & tidak ditumpuk.
- User berwenang boleh **mengganti** `discount_percent` secara manual → nilai manual **menggantikan** tier (bukan ditambahkan di atasnya).
- Setiap override manual **dicatat di audit log** (nilai tier asli vs nilai manual + siapa & kapan).

### Perhitungan baris
```
line_gross   = qty × unit_price
discount_percent = manual_override ?? tier_discount   # manual menggantikan tier bila ada
line_total   = line_gross × (1 − discount_percent/100)
```

---

## 4. Perhitungan Pajak (PPN) per Dokumen

Berlaku untuk `orders` & `purchase_orders`.

```
subtotal        = Σ line_gross (semua item)
discount_total  = Σ (line_gross − line_total)
dpp             = subtotal − discount_total
tax_base        = Σ line_total item yang is_taxable = true
tax_amount      = tax_base × (tax_percent / 100)        # default 11%
grand_total     = dpp + tax_amount
```

> Item dengan `is_taxable = false` tidak dihitung dalam `tax_base`.

### Aturan tarif PPN (KEPUTUSAN)
- `tax_percent` **TIDAK editable per transaksi** — diambil otomatis dari `settings.default_tax_percent` (default 11).
- Tarif **dapat diubah di menu Pengaturan** oleh admin/super-admin → antisipasi perubahan regulasi pemerintah (mis. 11% → 12%).
- Saat dokumen dibuat, tarif **di-snapshot** ke kolom `tax_percent` dokumen. Mengubah setting hanya memengaruhi **dokumen baru**; dokumen lama tetap memakai tarif lamanya (jejak histori akurat).
- (Opsional fase lanjut) tabel `tax_rates` ber-`effective_date` jika perlu jadwal perubahan tarif otomatis.

---

## 5. HPP Rata-rata Bergerak (Moving Average)

Disimpan di `stocks.avg_cost` per produk per gudang.

### Saat barang MASUK (Goods Receipt / transfer_in)
```
total_lama   = qty_on_hand × avg_cost
total_masuk  = qty_masuk_base × unit_cost
qty_baru     = qty_on_hand + qty_masuk_base
avg_cost     = (total_lama + total_masuk) / qty_baru      # jika qty_baru > 0
qty_on_hand  = qty_baru
```

### Saat barang KELUAR (penjualan / transfer_out)
```
cost_at_sale = avg_cost (saat itu)        # disimpan di order_items.cost_at_sale
qty_on_hand  = qty_on_hand − qty_keluar_base
# avg_cost TIDAK berubah saat keluar
```

> Laba kotor baris = `line_total − (qty_base × cost_at_sale)`.
> Transfer antar gudang: keluar pakai avg_cost gudang asal; masuk ke gudang tujuan pakai unit_cost = avg_cost asal.

---

## 6. Posting Stok (kapan stok berubah)

| Kejadian | Efek stok | Tipe movement |
|----------|-----------|---------------|
| Goods Receipt dikonfirmasi | + `qty_base_received` ke gudang PO | `in` |
| Surat jalan / delivery `shipped` | − `qty_base` dari gudang order | `out` |
| Stock transfer `completed` | − asal, + tujuan | `transfer_out` / `transfer_in` |
| Penyesuaian stok (opname) | ± selisih | `adjust` |

**Aturan penting:**
- Stok **TIDAK** berkurang saat order dibuat/approved — hanya saat **surat jalan** dikeluarkan (mencegah stok minus karena order belum tentu kirim).
- (Opsional) reservasi stok: bisa ditambah kolom `qty_reserved` jika ingin "kunci" stok saat approved. **Belum dipakai di MVP.**
- Setiap perubahan stok WAJIB menulis baris `stock_movements` + update `stocks` dalam **satu transaksi DB** (atomic).
- **Stok TIDAK BOLEH minus (KEPUTUSAN):** transaksi keluar (surat jalan / transfer keluar) **ditolak** jika `qty_on_hand < qty_keluar_base`. Tampilkan pesan jelas + sisa stok. `settings.allow_negative_stock = false` (terkunci).

---

## 7. State Machine Status Dokumen

> Transisi `→ approved` pada PR/PO/Order melewati **approval bertingkat** (§7b): dokumen baru lolos
> ketika SEMUA level menyetujui; satu reject → `rejected`.

### 7.1 Purchase Requisition (PR)
```
draft ──ajukan──► pending(approval bertingkat) ──semua setuju──► approved ──jadi PO──► closed
                                                └─ada tolak──► rejected
```

### 7.2 Purchase Order (PO)
```
draft ──ajukan──► pending(approval bertingkat) ──semua setuju──► approved ──kirim──► sent
                                                └─ada tolak──► rejected
                                     │ (Goods Receipt)
                                     ▼
              sebagian diterima ──► partial ──semua diterima──► received ──► closed
draft/approved ──batal──► cancelled
```
- `partial`: ada item dgn `qty_received_base < qty_base`.
- `received`: semua item terpenuhi → buat `supplier_bill` (AP).

### 7.3 Sales Order
```
pending(approval bertingkat) ──semua setuju──► approved ──surat jalan──► delivered ──lunas──► closed
                             └─ada tolak──► rejected
pending/approved ──batal──► cancelled
```
- Saat `approved` → boleh buat surat jalan & `invoice` (AR).
- Saat `delivered` → stok terpotong (ditolak bila stok tidak cukup, §6).

### 7.4 Invoice / Supplier Bill (AR & AP)
```
unpaid ──bayar sebagian──► partial ──pelunasan──► paid
```
- Update otomatis: `paid_amount` bertambah dari setiap payment; status mengikuti `paid_amount` vs `amount`.

### 7.5 Goods Receipt & Stock Transfer
- Goods Receipt: dibuat → `received_at` terisi → posting stok (tidak ada status kompleks).
- Stock Transfer: `draft` → `completed` (posting stok) / `cancelled`.

---

## 7b. Approval Bertingkat (Multi-level Approval) — KEPUTUSAN

Dokumen yang butuh persetujuan: **PR, PO, Sales Order**. Jumlah level & siapa yang menyetujui
ditentukan **berdasarkan nilai dokumen** (`grand_total`) lewat konfigurasi (bukan hardcode).

### Konsep
- **`approval_flows`** — definisi alur per `doc_type` + rentang nominal (`min_amount`..`max_amount`).
- **`approval_steps`** — langkah berurutan dalam satu flow (level 1,2,3…) + role penyetuju tiap level.
- **`document_approvals`** — instance approval per dokumen (dibuat saat diajukan), mencatat status tiap level.

### Alur
```
Dokumen diajukan (submit)
   │
   ├─ pilih flow: doc_type cocok & grand_total ∈ [min_amount, max_amount]
   ├─ buat document_approvals utk tiap step (status=pending)
   ▼
Level 1 approve ──► Level 2 approve ──► … ──► semua level approve ──► status dokumen = APPROVED
   │                                              
   └─ ada yang REJECT di level mana pun ──► status dokumen = REJECTED (alur berhenti)
```

### Aturan
- Approval **harus berurutan**: level N hanya bisa diproses setelah level N−1 approved.
- Penyetuju level X harus punya role yang ditetapkan di `approval_steps.approver_role` (cek via RBAC).
- Penyetuju tidak boleh menyetujui dokumen yang ia buat sendiri (kecuali super-admin) — opsi `prevent_self_approval`.
- Setiap aksi (approve/reject + catatan) tercatat di `document_approvals` & audit log.
- Jika tidak ada flow yang cocok (mis. nominal kecil) → boleh dikonfigurasi **auto-approve** (flow 1 level oleh role pembuat) atau wajib minimal 1 level.

### Contoh konfigurasi (Sales Order)
| Flow | Rentang nilai | Level 1 | Level 2 |
|------|---------------|---------|---------|
| SO Kecil | ≤ Rp 5.000.000 | SPV | — |
| SO Sedang | Rp 5–50 juta | SPV | Admin |
| SO Besar | > Rp 50 juta | SPV | Admin → Super Admin (L3) |

Contoh PO:
| Flow | Rentang nilai | Level 1 | Level 2 |
|------|---------------|---------|---------|
| PO Standar | ≤ Rp 25 juta | Purchasing Lead | — |
| PO Besar | > Rp 25 juta | Purchasing Lead | Admin/Direksi |

> Konfigurasi flow & step dikelola di menu Pengaturan (master approval), sehingga bisa diubah tanpa ganti kode.

---

## 8. Validasi GPS Kunjungan (Geofencing)

Saat sales check-in:
```
distance_meter = haversine(store.lat/lng, checkin.lat/lng)
is_valid = distance_meter ≤ radius_geofence   # settings: geofence_radius_m, default 100
```
- Jika `is_valid = false` → kunjungan tetap tercatat tapi ditandai (diberi flag/warning untuk SPV).
- Foto bukti wajib (`photo_path`) untuk channel `toko`.
- Toko tanpa koordinat → `is_valid = null` (tidak bisa divalidasi), beri peringatan agar lengkapi koordinat.

---

## 9. Penomoran Dokumen

Format: `PREFIX-DDMMYY-NNNN` (NNNN = urut harian, reset tiap hari, 4 digit).

| Dokumen | Prefix | Contoh |
|---------|--------|--------|
| Sales Order | `SO` | `SO-160626-0001` |
| Purchase Requisition | `PR` | `PR-160626-0001` |
| Purchase Order | `PO` | `PO-160626-0001` |
| Goods Receipt | `GRN` | `GRN-160626-0001` |
| Surat Jalan | `DO` | `DO-160626-0001` |
| Stock Transfer | `TRF` | `TRF-160626-0001` |
| Invoice (AR) | `INV` | `INV-160626-0001` |
| Supplier Bill (AP) | `BILL` | `BILL-160626-0001` |

**Implementasi:** generate dalam transaksi DB dengan lock baris counter (atau hitung MAX urut hari berjalan)
agar tidak bentrok saat banyak user. Disarankan tabel `document_sequences(doc_type, date, last_number)` untuk keandalan.

---

## 10. Ringkasan Aturan Kritis (checklist developer)

- [ ] Semua perubahan stok bersifat **atomic** (movement + saldo dalam satu DB transaction).
- [ ] `qty_base` dihitung & disimpan saat input, tidak dihitung ulang dari konversi terbaru.
- [ ] Resolusi harga mengikuti urutan: special → level → default.
- [ ] Diskon tier = min_qty tertinggi yang ≤ qty.
- [ ] PPN: hanya item `is_taxable` masuk `tax_base`.
- [ ] HPP rata-rata diperbarui hanya saat **masuk**, dibekukan saat **keluar**.
- [ ] Stok berkurang saat **surat jalan**, bukan saat order dibuat.
- [ ] Nomor dokumen unik & berurutan via mekanisme aman dari race condition.
- [ ] Validasi: tolak keluar bila stok tidak cukup (sesuai keputusan minus/tidak).

---

## 11. Keputusan & Pertanyaan Terbuka

### Sudah diputuskan ✅
1. **Stok tidak boleh minus** — transaksi keluar ditolak jika stok kurang (`allow_negative_stock=false`).
2. **PPN tidak editable per transaksi**, tapi tarif **dapat di-customize di Pengaturan** (antisipasi regulasi); dokumen lama pakai tarif snapshot saat dibuat.
3. **Approval bertingkat** PR/PO/Order — berdasarkan nilai dokumen, konfigurasi via flow & step (§7b). Konfigurasi contoh §7b dipakai sebagai default, diubah lewat menu Pengaturan.
4. **Reservasi stok: TIDAK** (MVP) — stok dipotong saat surat jalan, bukan saat approve.
5. **Diskon: tier default + override manual** (menggantikan tier, tercatat audit) — tidak ditumpuk.
6. **prevent_self_approval = ya** — pembuat tak boleh menyetujui dokumennya sendiri (kecuali super-admin).

### Masih perlu diputuskan ❓
_(tidak ada yang memengaruhi logika inti — sisanya bersifat operasional: nama final, hosting, impor data)_
