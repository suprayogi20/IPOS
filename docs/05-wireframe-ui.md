# Wireframe / Mockup UI — DistroHub

> Sketsa tata letak (low-fidelity) halaman kunci. Tujuan: menyepakati **struktur & alur layar**,
> bukan desain final. Layout: sidebar kiri + topbar + area konten (mirip MyKAS, lebih lengkap).
> Komponen UI: Tailwind + Livewire. Tabel data pakai pola DataTable (search, sort, paginate, filter tanggal).

---

## 0. Kerangka Global (semua halaman)

```
┌──────────────────────────────────────────────────────────────────────┐
│ [≡] DistroHub        Cari…                       🔔(3)  🌙  ▼ Budi (Admin)│  ← Topbar
├───────────────┬──────────────────────────────────────────────────────┤
│  MENU         │                                                        │
│  ▢ Dashboard  │                                                        │
│  ▾ Sales      │                   AREA KONTEN                          │
│  ▾ Purchasing │                                                        │
│  ▾ Inventory  │                                                        │
│  ▾ Keuangan   │                                                        │
│  ▾ Laporan    │                                                        │
│  ▾ Master     │                                                        │
│  ▢ Pengaturan │                                                        │
└───────────────┴──────────────────────────────────────────────────────┘
```
- Menu tampil sesuai **role** (mis. sales tidak lihat Purchasing).
- Topbar: pencarian global, notifikasi, dark/light, profil.

---

## 1. Dashboard

```
┌─ Dashboard ────────────────────────────────────────────────────────────┐
│ Filter: [ 01/06/2026 – 30/06/2026 ▼ ]   [Gudang: Semua ▼]               │
│                                                                          │
│ ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐                     │
│ │ Penjualan│ │ Pembelian│ │ Piutang  │ │ Stok     │   ← KPI cards       │
│ │ Rp 2,1 M │ │ Rp 1,4 M │ │ Rp 380 jt│ │ menipis 7│                     │
│ └──────────┘ └──────────┘ └──────────┘ └──────────┘                     │
│                                                                          │
│ ┌─ Grafik Penjualan per Brand (line) ──────────────────────────────┐    │
│ │   ╱╲      ╱╲                                                       │    │
│ │  ╱  ╲╱╲  ╱  ╲___                                                   │    │
│ │ Jan Feb Mar Apr Mei Jun …                                         │    │
│ │ ●Philips ●Schneider ●Supreme ●Panasonic …                         │    │
│ └───────────────────────────────────────────────────────────────────┘    │
│                                                                          │
│ ┌─ Rank Sales (tabel) ─────────┐  ┌─ Target vs Realisasi ───────────┐   │
│ │ 1. Wildan   Rp 382 jt  ▓▓▓▓  │  │ Wildan  ▓▓▓▓▓▓▓░░ 78%           │   │
│ │ 2. Mashadi  Rp 444 jt  ▓▓▓▓▓ │  │ Mashadi ▓▓▓▓▓▓▓▓▓ 102% ✓        │   │
│ └──────────────────────────────┘  └─────────────────────────────────┘   │
└──────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Kunjungan Sales — daftar + tambah (GPS)

```
┌─ Kunjungan Sales ──────────────────────────────────────────────────────┐
│ Filter: [01/06–30/06] [Sales:▼] [+ Tambah Kunjungan]      [⬇ Excel]      │
│ Show[10] entries                                  Search:[________]      │
│ ┌────┬────────┬───────┬──────────────┬─────────────────┬──────────────┐ │
│ │ #  │ Bukti  │ Sales │ Tgl Kunjungan│ Toko            │ Catatan      │ │
│ ├────┼────────┼───────┼──────────────┼─────────────────┼──────────────┤ │
│ │ 1  │ [foto] │Faridh │02-06 12:07   │MEKAR JAYA ✅GPS │ harga batu…  │ │
│ │ 2  │ [foto] │Faridh │02-06 12:39   │IDOLA ELEKTRIK⚠️ │ stok cukup   │ │
│ └────┴────────┴───────┴──────────────┴─────────────────┴──────────────┘ │
└──────────────────────────────────────────────────────────────────────────┘

  ── Modal "Tambah Kunjungan" ───────────────────────────
  │ Toko*     [ MEKAR JAYA ELEKTRIK ▼ ]                  │
  │ Lokasi    📍 -6.55, 106.72  (jarak 32 m ✅ valid)    │
  │ Foto*     [ 📷 Ambil Foto ]   [thumbnail]            │
  │ Catatan   [____________________________]            │
  │ Channel   ( ) Toko  ( ) WA                           │
  │                       [ Batal ]  [ Simpan ]          │
  └──────────────────────────────────────────────────────
```

---

## 3. Buat Sales Order (paling kompleks — UOM + harga + diskon)

```
┌─ Buat Sales Order ─────────────────────────────────────────────────────┐
│ Toko*    [ CV. HASCO KREASI UTAMA ▼ ]  Level harga: GROSIR              │
│ Gudang*  [ Gudang Pusat ▼ ]   Sales: Faridh   TOP: [30 hari ▼]          │
│ ──────────────────────────────────────────────────────────────────────  │
│ + Tambah Produk: [ cari produk / scan barcode ____________ ]            │
│ ┌────────────────────┬──────┬──────┬─────────┬────────┬────────┬─────┐  │
│ │ Produk             │ Qty  │Satuan│ Harga    │ Disk % │ Subtotal│  ✕ │  │
│ ├────────────────────┼──────┼──────┼─────────┼────────┼────────┼─────┤  │
│ │ PILA HB MV 3.7K…   │  10  │ DUS ▼│1.900.000│  10    │17.100.000│ ✕ │  │
│ │  (1 DUS=144 PCS → 1.440 PCS) • stok: 5.000 PCS ✓                  │  │
│ │ Lampu LED X        │   5  │ PCS ▼│   15.000│   0    │   75.000 │ ✕ │  │
│ └────────────────────┴──────┴──────┴─────────┴────────┴────────┴─────┘  │
│                                              Subtotal : Rp 17.175.000    │
│                                              Diskon   : Rp  1.900.000    │
│                                              DPP      : Rp 15.275.000    │
│                                              PPN 11%  : Rp  1.680.250    │
│                                              TOTAL    : Rp 16.955.250    │
│ Catatan [__________________]            [ Simpan Draft ] [ Ajukan ]      │
└──────────────────────────────────────────────────────────────────────────┘
```
Interaksi penting:
- Pilih **Satuan** → harga & info konversi + cek stok **otomatis** terisi (resolusi harga & UOM).
- Ubah **Qty** → diskon bertingkat dihitung ulang otomatis.
- Indikator stok cukup/tidak per baris.

---

## 4. Purchase Order (PO) — beli ke supplier

```
┌─ Buat Purchase Order ──────────────────────────────────────────────────┐
│ Supplier*[ PT Philips Indonesia ▼ ]  Gudang tujuan*[ Gudang Pusat ▼ ]   │
│ Tgl [16/06/2026]  TOP[30 hari]  Dari PR: [PR-160626-0001 ▼ (opsional)]  │
│ ──────────────────────────────────────────────────────────────────────  │
│ + Produk [ cari _______ ]                                                │
│ ┌────────────────┬──────┬──────┬──────────┬───────┬──────────┐          │
│ │ Produk         │ Qty  │Satuan│ Harga beli│ Disk %│ Subtotal │          │
│ │ PILA HB MV…    │  50  │ DUS  │ 1.500.000 │   0   │75.000.000│          │
│ └────────────────┴──────┴──────┴──────────┴───────┴──────────┘          │
│                              DPP 75.000.000 · PPN 8.250.000 · Tot 83,25jt│
│                                       [ Simpan Draft ] [ Ajukan/Approve ]│
└──────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Penerimaan Barang (Goods Receipt) — stok bertambah

```
┌─ Penerimaan Barang — dari PO-160626-0001 ──────────────────────────────┐
│ Supplier: PT Philips   Gudang: Gudang Pusat   Tgl terima:[16/06 14:00]  │
│ ┌────────────────┬─────────┬───────────┬──────────────┐                 │
│ │ Produk         │ Dipesan │ Sdh diterima│ Terima skrg │                 │
│ │ PILA HB MV…    │ 50 DUS  │   30 DUS    │ [ 20 ] DUS  │                 │
│ └────────────────┴─────────┴───────────┴──────────────┘                 │
│ Catatan [_______]                          [ Simpan Penerimaan ]         │
│ ⓘ Stok bertambah otomatis (×144 → PCS) & HPP rata-rata diperbarui.       │
└──────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Daftar Stok per Gudang + Kartu Stok

```
┌─ Stok ──────────────────────────────────────────────────────────────────┐
│ [Gudang: Pusat ▼] [Brand:▼]  ⚠️ Tampilkan hanya menipis [ ]  Search[____]│
│ ┌────────────────┬──────────┬──────────┬──────────┬──────────┐           │
│ │ Produk         │ Stok(PCS)│ Min      │ HPP rata │ Status   │           │
│ │ PILA HB MV…    │  4.880   │ 500      │ 10.416   │ ✅ aman   │           │
│ │ Lampu LED X    │     90   │ 100      │ 11.200   │ ⚠️ menipis│ [kartu]   │
│ └────────────────┴──────────┴──────────┴──────────┴──────────┘           │
└──────────────────────────────────────────────────────────────────────────┘

  ── Kartu Stok (klik "kartu") ──────────────────────────────
  │ Tgl     Ref            Masuk  Keluar  Saldo   HPP        │
  │ 02/06   GRN-…0001      +1.440         5.000   10.416     │
  │ 05/06   DO-…0007              -120    4.880   10.416     │
  └────────────────────────────────────────────────────────────
```

---

## 7. Laporan (pola umum) & Piutang/Hutang

```
┌─ Pencapaian Sales ─────────────────────────────────────────────────────┐
│ Filter:[01/06–30/06] [Wilayah:▼]                          [⬇ Excel][⬇PDF]│
│ ┌────┬─────────┬──────────────┬───── Kunjungan ─────┬──── Order ────┐    │
│ │ #  │ Sales   │ Total Jual   │ Toko │ WA           │ Toko │ WA     │    │
│ │ 1  │ Wildan  │ Rp 382 jt    │  68  │  2           │  12  │ 37     │    │
│ └────┴─────────┴──────────────┴──────┴──────────────┴──────┴────────┘    │
└──────────────────────────────────────────────────────────────────────────┘

┌─ Piutang (AR) / Hutang (AP) ───────────────────────────────────────────┐
│ Tab: [ Piutang Toko ] [ Hutang Supplier ]    🔴 jatuh tempo ≤ 7 hari: 4 │
│ ┌─────────┬───────────────┬──────────┬──────────┬──────────┬─────────┐  │
│ │ No INV  │ Toko          │ Total    │ Dibayar  │ Sisa     │ J.Tempo │  │
│ │ INV-…001│ MEKAR JAYA    │ 16.955.250│ 5.000.000│11.955.250│ 02/07 🔴│  │
│ └─────────┴───────────────┴──────────┴──────────┴──────────┴─────────┘  │
│                                                      [ + Catat Bayar ]   │
└──────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Master Produk (dengan Multi-Satuan & Harga)

```
┌─ Edit Produk: PILA HB MV 3.7K ─────────────────────────────────────────┐
│ Kode[PILA-001] Nama[PILA HB MV 3.7K…] Brand[Pila▼] Kategori[Lampu▼]     │
│ Satuan dasar: PCS                                                        │
│ ── Satuan & Konversi ──────────────────────────────────────────────────  │
│ ┌────────┬──────────────┬─────────┬─────────────┬──────────┐            │
│ │ Satuan │ = brp PCS    │ Barcode │ Harga beli  │ Harga jual│           │
│ │ PCS    │ 1 (dasar)    │ 899…01  │   10.500    │  15.000   │           │
│ │ PACK   │ 12           │ 899…12  │  120.000    │ 168.000   │           │
│ │ DUS    │ 144          │ 899…44  │1.500.000    │1.900.000  │           │
│ └────────┴──────────────┴─────────┴─────────────┴──────────┘ [+ Satuan] │
│ ── Harga per Price Level (opsional) ──                                   │
│ │ Satuan PCS →  RETAIL 15.000 │ GROSIR 13.500 │ VIP 13.000 │            │
│ └──────────────────────────────────────────────────────────────────────  │
│                                            [ Batal ]   [ Simpan ]         │
└──────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Tampilan Mobile / PWA (Sales lapangan)

```
┌──────────────┐   Prioritas layar kecil untuk SALES:
│ DistroHub  ☰ │   • Tombol besar: "Check-in Kunjungan", "Buat Order"
│──────────────│   • Kamera + GPS langsung
│ 📍 Check-in   │   • Mode offline: order/kunjungan tersimpan lokal,
│ 🛒 Buat Order │     badge "2 menunggu sinkron"
│ 📋 Order Saya │   • Sinkron otomatis saat online
│ 🎯 Target Saya│
│──────────────│
│ ⟳ 2 menunggu  │
│   sinkron     │
└──────────────┘
```

---

## 10. Catatan Desain
- **Konsisten** dengan pola DataTable di seluruh modul (filter tanggal, search, export).
- Warna status: hijau=approved/aman, kuning=pending/menipis, merah=rejected/jatuh tempo.
- Form kompleks (Order/PO) pakai Livewire agar kalkulasi (UOM, harga, diskon, pajak) **real-time** tanpa reload.
- Aksesibilitas: label jelas, tombol aksi utama menonjol, konfirmasi untuk aksi merusak (hapus/batal).
- Wireframe ini low-fidelity; desain visual (warna brand, logo) menyusul di fase UI.
