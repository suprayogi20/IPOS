# Dokumentasi DistroHub — Distribution Management System

Cetak biru aplikasi distribusi terpadu (Purchasing + Inventory multi-gudang + Sales) untuk distributor
produk kelistrikan. Stack: **Laravel 11 + MySQL 8 + Livewire + Tailwind CSS**.

## Daftar Dokumen

| File | Isi | Status |
|------|-----|--------|
| [`01-rancangan-aplikasi.md`](01-rancangan-aplikasi.md) | Rancangan utama: latar belakang, modul & fitur, arsitektur, ERD ringkas, roadmap, keputusan | ✅ Draft v2 |
| [`02-skema-database.md`](02-skema-database.md) | Skema database detail (±38 tabel) siap-migration + diagram ERD (Mermaid) | ✅ |
| [`03-aturan-bisnis.md`](03-aturan-bisnis.md) | Logika kritis: konversi UOM, resolusi harga, diskon tier, PPN, HPP rata-rata, posting stok, state machine, penomoran | ✅ |
| [`04-matriks-hak-akses.md`](04-matriks-hak-akses.md) | Matriks RBAC (role × permission) + aturan data-scope | ✅ |
| [`05-wireframe-ui.md`](05-wireframe-ui.md) | Wireframe low-fidelity halaman kunci (dashboard, order, PO, GRN, stok, laporan, mobile/PWA) | ✅ |
| [`06-data-awal-seed.md`](06-data-awal-seed.md) | Data master awal/seed: roles, users, units, price levels, brands, region, settings, demo | ✅ |
| [`07-standar-teknis.md`](07-standar-teknis.md) | Konvensi kode, struktur folder, service inti, testing, deploy + **breakdown task per fase** | ✅ |
| [`presentasi-rancangan.html`](presentasi-rancangan.html) | Presentasi (buka di browser) — navigasi panah/klik, F = fullscreen | ✅ |

## Status Keputusan (ringkas)
- ✅ Laravel 11 + MySQL · rancang lengkap dulu
- ✅ Purchasing disatukan dengan sales (siklus beli–stok–jual)
- ✅ Multi-gudang + transfer antar-gudang
- ✅ Multi-satuan (UOM) + harga per satuan + harga per pelanggan + diskon bertingkat
- ✅ PPN aktif (default 11%, dapat diubah di Pengaturan, tidak editable per transaksi) · HPP rata-rata bergerak
- ✅ Stok tidak boleh minus · Approval bertingkat (multi-level) per nilai dokumen, pembuat tak boleh approve sendiri
- ✅ Reservasi stok: tidak (potong saat surat jalan) · Diskon tier + override manual (audit), tak ditumpuk
- ✅ Role Finance & batasan gudang per petugas ditunda (MVP) · Notifikasi email + in-app dulu (WA fase lanjut)

## Pertanyaan Terbuka (sisa — operasional, tidak menghambat development)
Semua keputusan yang memengaruhi struktur data & logika inti sudah final. Sisa:
1. Nama final aplikasi (kerja: DistroHub)
2. Hosting (VPS / shared / cloud)
3. Impor data lama (produk/toko/sales/supplier)

## Langkah Berikutnya (sebelum eksekusi development)
1. ✅ Skema DB detail + ERD — **selesai**
2. ✅ Aturan bisnis & state machine — **selesai**
3. ✅ Matriks hak akses (RBAC) — **selesai**
4. ✅ Wireframe/mockup UI halaman kunci — **selesai**
5. ✅ Data master awal (seed) — **selesai**
6. ✅ Standar teknis & struktur proyek + breakdown task per fase — **selesai**
7. ⬜ **Mulai Fase 0** (setup Laravel, DB, auth, RBAC, layout) ← semua prasyarat siap

> **Catatan:** Seluruh artefak pra-development sudah lengkap. Tinggal jawab pertanyaan terbuka
> (stok minus, PPN editable, approval bertingkat) lalu eksekusi bisa dimulai.
