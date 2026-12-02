# 📝 Daily Work Report - Idham (2026-12-02)

---

## 📅 Laporan Harian - 2 Desember 2026

---

## 🌿 Branch: `issue-606` — Membedakan Mitra dan Pelanggan Bisnis di Kolom Jenis Tagihan Penjualan

### 📌 Informasi Issue

- **Nomor Issue**: #606
- **Judul Issue**: Penyesuaian perbedaan Mitra dan Pelanggan Bisnis pada kolom Jenis Tagihan Penjualan
- **Tujuan Issue**:
  - Kolom "Jenis Tagihan" di Keuangan > Tagihan Penjualan membedakan Mitra dari Pelanggan Bisnis, dan Pelanggan dari Pelanggan Mitra.
  - Filter dan urutan kolom itu mengikuti jenis yang tampil.
- **Status Branch**: `Selesai` (`resolve #606`, `118bda54`, sudah di-push ke `origin/issue-606`, menunggu merge).
  - Dua commit `save #606` (`9c55178f` 15:19, `16c1a30d` 17:03) di-squash menjadi `resolve #606` pukul 17:03.
  - Commit berada di atas `master` terbaru (`8c91e716`) dan tidak berkonflik.

### 📅 Rincian Commit

#### [118bda54] - resolve #606 - 2 Desember 2026, 17:03

12 berkas, +612 / −6.

- **Latar belakang**: `type` faktur yang tersimpan hanya `general | customer | partner | userhsa`, padahal ada dua pasang penerima yang berbagi satu `type`:
  - `type: 'customer'`: pelanggan reguler **dan** pelanggan mitra (`Customer.partner` terisi);
  - `type: 'partner'`: mitra **dan** pelanggan bisnis (`Partner.reseller === false`, definisi yang sama dengan modul Pelanggan Bisnis).

- **Sebelum → Sesudah**:

  | Area | Sebelum | Sesudah |
  |---|---|---|
  | Kolom & badge "Jenis Tagihan" | Menampilkan `type` mentah: faktur pelanggan bisnis tampil sebagai "Mitra", dan faktur pelanggan mitra tampil sebagai "Pelanggan". | Enam jenis tampilan: Umum, Pelanggan, **Pelanggan Mitra**, Mitra, **Pelanggan Bisnis**, dan User HSA. Jenisnya diturunkan dari relasi yang ter-populate (`resolveInvoiceTypeKey`). Drawer detail faktur memakai aturan yang sama. |
  | Filter kolom Jenis | Hanya mengenal `type` tersimpan, jadi memilih "Mitra" ikut memunculkan faktur pelanggan bisnis. | Backend menerjemahkan pilihan menjadi klausa query (`applyInvoiceTypeTableParams`). Nilai di luar daftar dibuang; filter tanpa nilai yang sah menghasilkan daftar kosong, bukan diam-diam semua faktur. |
  | Urutan kolom Jenis | Mengikuti `type` tersimpan, sehingga pasangan yang berbagi `type` tercampur. | Mengikuti jenis tampilan lewat `sortBuckets`, dengan pola kolom turunan yang sama seperti kolom Pelaporan. Hanya berlaku sebagai urutan pertama. Faktur ber-`type` di luar enum (data lama) masuk kelompok terakhir, jadi tidak hilang dari daftar. |
  | Filter kolom Penerima | Satu sumber pencarian `/partner/user-select-all` yang mencampur mitra dan pelanggan bisnis. | Pelanggan, Mitra (`/partner/user-select`), dan Pelanggan Bisnis (`/business/user-select`) dicari terpisah dengan label masing-masing. |

- **Komponen yang Berubah & Penjelasannya**:

  - **Backend**
    - `backend/src/services/financeInvoice.service.js`
      - `INVOICE_TYPE_FILTER_VALUES`: daftar dan urutan jenis tampilan.
      - `findDisplayedCustomerPartnerIds`: pelanggan yang tampil sebagai pelanggan mitra, yaitu pelanggan belum terhapus yang mitranya masih ada.
      - `findDisplayedBusinessIds`: penerima dengan `reseller: false`.
      - Aturan untuk data terhapus sama dengan tampilan: populate tidak memuat dokumen yang di-soft-delete, jadi penerima/mitra terhapus jatuh ke jenis dasarnya (`customer`/`partner`).
      - Cache daftar `_id` di memori (`getInvoiceTypeIndex`):
        - TTL 60 detik; permintaan bersamaan berbagi satu muatan;
        - muatan yang gagal tidak ikut disimpan;
        - pola sama dengan `getTaxReportStatusIndex`.
        - Batasnya, perubahan pemilik/`reseller` baru terlihat di filter dan urutan paling lambat setelah TTL. Badge per baris tetap selalu akurat karena tidak memakai cache ini.
      - `applyInvoiceTypeTableParams`:
        - membuang kolom `type` dari `columnFilters`/`sorting`;
        - memilih satu pasangan utuh (mis. Pelanggan + Pelanggan Mitra) cukup memakai `type`-nya tanpa memuat daftar `_id`;
        - pilihan sebagian memakai `$in`/`$nin` daftar `_id`, digabung `$or`.
      - Bila Jenis menjadi urutan pertama, urutan Pelaporan sesudahnya dibuang, supaya tidak naik menjadi urutan pertama setelah kolom Jenis dikeluarkan dari `sorting`.
  - **Frontend**
    - `frontend/src/app/pages/finance/invoices/utils/invoiceType.js` (baru)
      - `resolveInvoiceTypeKey`, dengan aturan yang wajib sama dengan backend.
    - `frontend/src/app/pages/finance/invoices/schema/columns.jsx`
      - Kolom Jenis memakai `resolveInvoiceTypeKey`.
      - Filter Penerima memakai sumber `customer`, `partnerReseller`, dan `business`.
    - `frontend/src/app/pages/finance/invoices/detail.jsx`: badge jenis di drawer detail mengikuti aturan yang sama.
    - `frontend/src/components/shared/table/status.js`: opsi badge/filter baru `customer_partner` (Pelanggan Mitra) dan `business` (Pelanggan Bisnis).
    - `frontend/src/components/shared/table/autocompleteUtils.js`: sumber pencarian `partnerReseller` dan `business`. Keduanya tetap `partyType: 'partner'` karena tersimpan di field `partner` yang sama.
    - `frontend/src/i18n/locales/{id,en}/translations.json`: `finance.invoice.type.customerPartner` dan `finance.invoice.type.business`.
  - **Test**
    - `backend/test/integration/financeInvoice.typeFilter.test.js` (baru), 8 test:
      - `customer` vs `customer_partner` (hanya mitra yang masih ada);
      - `partner` vs `business`, termasuk penerima yang sudah terhapus;
      - gabungan nilai filter memakai OR;
      - dasar aturan populate data terhapus;
      - urutan mengikuti jenis tampilan;
      - urutan Jenis sebagai urutan kedua diabaikan;
      - cache: TTL dan permintaan bersamaan;
      - nilai tak dikenal menghasilkan daftar kosong, dan tanpa filter tampil semua faktur.
    - `frontend/src/app/pages/finance/invoices/utils/invoiceType.test.js` (baru), 4 test:
      - pembeda mitra/bisnis lewat `reseller`;
      - pembeda pelanggan/pelanggan mitra;
      - relasi tidak ter-populate jatuh ke jenis dasar;
      - setiap jenis punya opsi badge/filter.
    - `frontend/src/components/shared/table/TextAutocompleteFilter.test.jsx`, `allAutocompleteColumns.test.jsx`: harapan sumber pencarian Penerima disesuaikan menjadi tiga.
    - Total: **12 test baru** (8 backend + 4 frontend).

---

## 📊 Ringkasan Hari Ini

| Issue | Commit | Pekerjaan |
|---|---|---|
| #606 | `118bda54` resolve #606 (squash 2 `save #606`) | Kolom Jenis Tagihan Penjualan membedakan Pelanggan Mitra dan Pelanggan Bisnis. Badge, filter, dan urutannya memakai satu aturan di frontend dan backend. Filter Penerima mencari Mitra dan Pelanggan Bisnis secara terpisah. +12 test. |

> Catatan merge: `resolve #602` (1 Desember) belum di-merge ke `master`. Tidak ada commit baru di `master` sejak `8c91e716` (1 Desember 18:11).
>
> Catatan branch: `issue-606` sudah berupa satu commit `resolve #606` di atas `master` terbaru.
>
> Catatan nama berkas: laporan ini disimpan sebagai `App-v2-2026-12-02.md`, bukan `App-v2-02.md`, supaya tidak menimpa laporan 2 November.
