# Matriks Hak Akses (RBAC) — DistroHub

> Acuan otorisasi untuk `spatie/laravel-permission`. Mendefinisikan **permission**, **role**,
> dan pemetaan role → permission, plus aturan data-scope (sales hanya lihat datanya sendiri).

---

## 1. Daftar Role

| Kode | Nama | Ringkasan |
|------|------|-----------|
| `super-admin` | Super Admin | Akses penuh + konfigurasi sistem |
| `admin` | Admin / Back Office | Master data, approval, stok, laporan |
| `spv` | Supervisor | Pantau & approve tim, target, laporan wilayah |
| `sales` | Sales / Salesman | Kunjungan & order miliknya sendiri |
| `purchasing` | Purchasing | PR/PO, supplier, hutang (AP) |
| `gudang` | Gudang | Stok, penerimaan, transfer, surat jalan |

> `super-admin` melewati semua pengecekan (Gate::before → return true).

---

## 2. Konvensi Penamaan Permission

Format: `<modul>.<aksi>` — aksi standar: `view`, `create`, `update`, `delete`, `approve`, `export`.

Contoh: `order.create`, `po.approve`, `report.sales.view`.

---

## 3. Matriks Permission per Role

Legenda: ✅ = boleh · 🟡 = boleh terbatas (lihat catatan scope) · — = tidak

### 3.1 Master Data
| Permission | super-admin | admin | spv | sales | purchasing | gudang |
|------------|:---:|:---:|:---:|:---:|:---:|:---:|
| `master.product.*` | ✅ | ✅ | view | view | view | view |
| `master.brand.*` / `category.*` | ✅ | ✅ | view | view | view | view |
| `master.unit.*` | ✅ | ✅ | — | — | view | view |
| `master.store.*` | ✅ | ✅ | 🟡 view wilayah | 🟡 view sendiri | — | — |
| `master.supplier.*` | ✅ | ✅ | — | — | ✅ | view |
| `master.warehouse.*` | ✅ | ✅ | — | — | — | view |
| `master.region.*` | ✅ | ✅ | view | — | — | — |
| `master.user.*` | ✅ | 🟡 (non-admin) | — | — | — | — |
| `pricing.level.*` / `pricing.special.*` / `pricing.tier.*` | ✅ | ✅ | view | — | — | — |

### 3.2 Sales
| Permission | super-admin | admin | spv | sales | purchasing | gudang |
|------------|:---:|:---:|:---:|:---:|:---:|:---:|
| `visit.view` | ✅ | ✅ | 🟡 tim | 🟡 sendiri | — | — |
| `visit.create` | ✅ | ✅ | ✅ | ✅ | — | — |
| `order.view` | ✅ | ✅ | 🟡 tim | 🟡 sendiri | — | view |
| `order.create` | ✅ | ✅ | ✅ | ✅ | — | — |
| `order.update` | ✅ | ✅ | 🟡 tim | 🟡 sendiri (sblm approve) | — | — |
| `order.approve` | ✅ | ✅ | ✅ | — | — | — |
| `order.delete` | ✅ | ✅ | — | — | — | — |

### 3.3 Purchasing
| Permission | super-admin | admin | spv | sales | purchasing | gudang |
|------------|:---:|:---:|:---:|:---:|:---:|:---:|
| `pr.view` / `pr.create` | ✅ | ✅ | — | — | ✅ | 🟡 create |
| `pr.approve` | ✅ | ✅ | — | — | 🟡 | — |
| `po.view` / `po.create` / `po.update` | ✅ | ✅ | — | — | ✅ | view |
| `po.approve` | ✅ | ✅ | — | — | 🟡 (sesuai limit) | — |
| `grn.view` / `grn.create` | ✅ | ✅ | — | — | view | ✅ |
| `ap.view` (hutang) | ✅ | ✅ | — | — | ✅ | — |
| `ap.payment` | ✅ | ✅ | — | — | 🟡 | — |

### 3.4 Inventory
| Permission | super-admin | admin | spv | sales | purchasing | gudang |
|------------|:---:|:---:|:---:|:---:|:---:|:---:|
| `stock.view` | ✅ | ✅ | view | 🟡 produk | view | ✅ |
| `stock.adjust` | ✅ | ✅ | — | — | — | ✅ |
| `transfer.view` / `transfer.create` | ✅ | ✅ | — | — | — | ✅ |
| `delivery.view` / `delivery.create` | ✅ | ✅ | — | — | — | ✅ |

### 3.5 Keuangan & Laporan
| Permission | super-admin | admin | spv | sales | purchasing | gudang |
|------------|:---:|:---:|:---:|:---:|:---:|:---:|
| `ar.view` (piutang) | ✅ | ✅ | 🟡 wilayah | 🟡 sendiri | — | — |
| `ar.payment` | ✅ | ✅ | — | — | — | — |
| `report.sales.view` | ✅ | ✅ | 🟡 wilayah | 🟡 sendiri | — | — |
| `report.purchasing.view` | ✅ | ✅ | — | — | ✅ | — |
| `report.stock.view` | ✅ | ✅ | view | — | view | ✅ |
| `report.*.export` | ✅ | ✅ | 🟡 | — | 🟡 | 🟡 |
| `target.view` / `target.set` | ✅ | ✅(set) | view | view sendiri | — | — |

### 3.6 Sistem
| Permission | super-admin | admin | spv | sales | purchasing | gudang |
|------------|:---:|:---:|:---:|:---:|:---:|:---:|
| `settings.manage` (termasuk tarif PPN) | ✅ | 🟡 | — | — | — | — |
| `approval.manage` (kelola flow & step) | ✅ | ✅ | — | — | — | — |
| `audit.view` | ✅ | ✅ | — | — | — | — |
| `user.manage` / `role.manage` | ✅ | 🟡 | — | — | — | — |

> **Catatan approval bertingkat:** hak *memproses* persetujuan tiap level ditentukan oleh
> `approval_steps.approver_role` (lihat `03-aturan-bisnis.md` §7b), BUKAN hanya permission `*.approve`.
> Permission `*.approve` = boleh masuk antrian approval; role di step menentukan level mana yang ia tangani.
> Pembuat dokumen tidak boleh menyetujui dokumennya sendiri bila `prevent_self_approval=true` (kecuali super-admin).

---

## 4. Aturan Data-Scope (di luar permission)

Selain permission (boleh/tidak boleh aksi), ada **batasan baris data** yang diterapkan via Policy / Global Scope:

| Role | Batasan data |
|------|--------------|
| `sales` | Hanya `visits`/`orders`/`stores` dengan `sales_id = user.id`; piutang & laporan hanya miliknya. |
| `spv` | Hanya data toko/sales di `region` yang dia bawahi (via `users.region_id` / penugasan). |
| `gudang` | Stok/transfer/penerimaan untuk gudang yang ditugaskan (jika multi-gudang dibatasi per petugas). |
| `purchasing` | Semua data pembelian; tidak melihat data sales pribadi. |
| `admin`, `super-admin` | Semua data. |

> Implementasi scope: Eloquent Global Scope atau filter di query builder + Laravel Policy per model.

---

## 5. Catatan Implementasi

- Definisikan permission via **seeder** (`RolePermissionSeeder`) agar konsisten antar-environment.
- Gunakan **Gate::before** untuk `super-admin` (bypass semua).
- Cek permission di: route middleware (`can:order.create`), tombol UI (`@can`), dan Policy untuk akses per-baris.
- 🟡 "terbatas limit" pada `po.approve` → ambang nominal approval dari `settings` (mis. purchasing boleh approve PO ≤ Rp X, di atas itu butuh admin). **Opsional, fase lanjut.**
- Perubahan role/permission penting dicatat di `audit_logs`.

---

## 6. Keputusan & Pertanyaan Terbuka

### Sudah diputuskan ✅
- **Approval bertingkat berdasarkan nilai** — SPV jadi Level 1 untuk order, naik ke Admin/Super Admin untuk nominal besar (lihat flow di `06-data-awal-seed.md` §9b). Begitu juga PO (Purchasing → Admin). Konfigurasi contoh dipakai sebagai default, diubah di Pengaturan.
- **prevent_self_approval = true** (pembuat tak boleh approve sendiri, kecuali super-admin).
- **Role Finance ditunda (MVP)** — AR/AP & pembayaran ditangani role `admin` dulu. Bisa dipecah jadi role terpisah di fase lanjut.
- **Gudang lihat semua gudang (MVP)** — belum dibatasi per petugas. Pembatasan per-gudang menyusul bila diperlukan (kolom penugasan gudang sudah bisa ditambah belakangan tanpa rombak).
