# 📝 Daily Work Report - Idham (2026-11-30)

---

## 📅 Laporan Harian - 30 November 2026

---

## 🌿 Branch: `issue-593` — Pelaporan per Faktur Pelanggan untuk Partner API

### 📌 Informasi Issue

- **Nomor Issue**: #593
- **Judul Issue**: Implementasi Pelaporan per Invoice Pelanggan untuk P-API
- **Tujuan Issue**:
  - Admin bisa memilih faktur mana dari pelanggan/pelanggan bisnis internal yang dikirim ke Aplikasi Pelaporan. Sebelumnya yang bisa dipilih hanya layanannya.
  - Pelanggan yang mulai dilaporkan di tengah jalan tidak membawa faktur bulan-bulan sebelumnya.
- **Status Branch**: `Selesai` (`resolve #593`, `205f0099`, sudah di-push ke `origin/issue-593`, menunggu merge).
  - Pekerjaan 27 November (`save #593` `fbaa5293`) dan dua commit `save` hari ini di-squash menjadi satu commit `resolve #593`.
  - Commit dibuat di atas `132946b1` (`resolve #588`). Sejak itu `master` sudah maju (`resolve #592` dan dua `resolve #595` milik Dedy). Hasil `git merge-tree` terhadap `origin/master`: **tidak ada konflik**.

### 📅 Rincian Commit

#### [205f0099] - resolve #593 - 30 November 2026, 17:09

Gabungan dari commit-commit berikut:

| Commit | Waktu | Isi |
|---|---|---|
| `fbaa5293` save #593 | 27 Nov, 17:04 | Fondasi: dilaporkan di laporan 27 November (`App-v2-27.md`). |
| `b124a6a7` save #593 | 30 Nov, 10:40 | Status pelaporan di tab Tagihan Penjualan, urutan tulis aturan pemilik, label aturan tersimpan di kartu Pelaporan. |
| `a385d5a8` saave #593 | 30 Nov, 15:42 | Drawer "Atur faktur" dirombak (cari, saring, ringkasan, pratinjau dampak); status disederhanakan dengan alasan; aksi massal & tombol ubah di tabel/detail faktur dihapus. |
| (sebelum squash) | 30 Nov, 15:42–17:09 | Penanganan pemilik yang belum tampil dan layanan milik pihak lain; istilah "coret" diganti "dikecualikan"; rapikan ekspor. |

- **Ringkasan hasil akhir #593** (40 berkas, +4.880 / −73):
  - Di atas pelaporan per layanan (`tax_reported`) ada dua lapis tambahan, **hanya untuk faktur pemilik internal**:
    1. **Pengecualian per faktur** (`tax_report_excluded`): faktur tertentu tidak dikirim ke Partner API.
    2. **"Laporkan faktur mulai bulan"** (`tax_report_from`) per layanan atau per pemilik, dihitung saat dibaca. Karena itu faktur bertanggal mundur yang dibuat belakangan ikut tertahan.
  - Satu-satunya tempat mengubah pelaporan per faktur adalah drawer **"Atur faktur pelaporan"**. Tabel faktur, drawer detail faktur, dan tab Tagihan Penjualan hanya menampilkan status beserta alasannya.

- **Sebelum → Sesudah (perubahan hari ini, dibanding keadaan 27 November)**:

  | Area | Sebelum (27 Nov) | Sesudah (30 Nov) |
  |---|---|---|
  | Status pelaporan faktur | Empat nilai: Dilaporkan / Dicoret / Tidak dilaporkan / Tidak berlaku. | Tiga nilai: Dilaporkan / Tidak dilaporkan / Tidak berlaku. Faktur yang dikecualikan admin menjadi "Tidak dilaporkan" dengan alasan; ada empat alasan yang tampil di tooltip (layanan tidak dilaporkan, sebelum bulan mulai X, pemilik belum tampil, dikecualikan admin). |
  | Mengubah pelaporan per faktur | Bisa dari tiga tempat: aksi massal di tabel faktur (`PATCH /finance/invoice/tax-report/batch`), tombol di drawer detail faktur, dan drawer "Atur faktur". | Hanya dari drawer "Atur faktur". Endpoint `batch` dan tombol ubah di tabel/detail dihapus, supaya tidak ada jalur ubah kedua yang aturannya bisa berbeda. |
  | Tab Tagihan Penjualan (detail pelanggan/bisnis) | Tidak ada keterangan pelaporan. | Kolom Pelaporan per faktur, hanya untuk pemilik internal (`attachOwnerInvoiceTaxReportStatus`). `_id` hanya dipakai untuk mencocokkan status, tidak ikut dikirim. Drawer dibuka dari tab ini. |
  | Drawer "Atur faktur" | Daftar faktur dengan centang. | Ditambah pencarian nomor/nama, saringan status, dan ringkasan jumlah faktur per layanan. Pratinjau dampak saat bulan mulai diganti dihitung server (`buckets`). Faktur yang tertahan aturan atau milik pemilik yang belum tampil dikunci beserta keterangannya. |
  | Pemilik yang belum punya layanan dilaporkan | Drawer bisa menampilkan faktur sebagai "Dilaporkan" bila fakturnya merujuk layanan dilaporkan milik pihak lain, padahal tidak ada yang terkirim. | Semua fakturnya "Tidak dilaporkan" (`owner_not_reported`), plus pemberitahuan agar admin melaporkan satu layanan lebih dulu. Syaratnya sama dengan filter Partner API (`isOwnerReported`). |
  | Layanan milik pihak lain yang dirujuk faktur | Baris aturannya tampak bisa diubah, tetapi simpan dijawab 404. | Hanya-baca (`groups[].owned` false), dengan keterangan bahwa aturannya diatur di halaman pemiliknya. |
  | Urutan simpan di kartu Pelaporan | Aturan pemilik bisa tertulis setelah layanannya dilaporkan, sehingga faktur manual lama sempat terbaca Partner API. | Aturan pemilik ditulis **sebelum** layanan dilaporkan, dan hanya untuk pemilik yang baru tampil (simpan tunggal maupun aksi massal). |
  | Pilihan bulan mulai di kartu Pelaporan | Bawaan "mulai bulan ini". Aturan yang sudah tersimpan tidak terlihat. | Bawaan "semua faktur", disembunyikan di balik tautan "Ubah". Aturan tersimpan tampil sebagai label per layanan ("Faktur mulai …") dan info aturan pemilik. Muncul peringatan bila pilihan baru akan menggantikan aturan yang ada. |
  | Istilah | "Coret / dicoret". | "Kecualikan / dikecualikan" di backend, frontend, Swagger, kamus hak akses, dan `AGENTS.md`. |

- **Komponen yang Berubah Hari Ini & Penjelasannya**:

  - **Backend — Service**
    - `backend/src/services/taxReport.service.js`
      - `attachOwnerInvoiceTaxReportStatus` (baru): status pelaporan untuk tab Tagihan Penjualan, hanya pemilik internal. Bila gagal dihitung, tabel tetap dimuat tanpa badge.
      - `explainNotReportedInvoices` (baru): alasan status "Tidak dilaporkan", hanya untuk baris di halaman itu. Urutannya sama dengan drawer: aturan menang atas pilihan per faktur.
      - Data drawer "Atur faktur":
        - menerima `search` (maks. 100 karakter) dan `status` (`reported`/`not_reported`);
        - mengembalikan `buckets` (rekap per layanan, bulan terbit, dan dikecualikan, dengan `held` = tertahan aturan saat ini) untuk ringkasan dan pratinjau dampak;
        - mengembalikan `owner.visible` dari `isOwnerReported`, dengan syarat yang sama dengan `getReportedInternalCustomerIds`/`getReportedInternalBusinessIds`.
      - `classifyOwnerInvoice` dan `ownerStatusClause` mengenali pemilik yang belum tampil (semua faktur `owner_not_reported`).
      - Aturan pemilik ditulis sebelum `tax_reported: true` di layanan.
      - `setInvoiceTaxReportBatch` dihapus. Signature `buildInternalCustomerInvoiceFilter`/`buildInternalBusinessInvoiceFilter` disederhanakan.
      - Konstanta yang tidak dipakai di luar berkas tidak lagi diekspor (`INVOICE_TAX_REPORT_STATUSES`, `parseReportFromInput`, `MAX_REPORT_MONTHS_AHEAD`).
  - **Backend — Controller & Route**
    - `backend/src/controllers/invoiceTaxReport.controller.js`
      - `GET .../tax-report/:owner_type/:owner_id` memvalidasi `search`/`status` (400 bila tidak sah).
      - `batchInvoiceTaxReport` dihapus.
    - `backend/src/routes/financeInvoice.route.js`
      - Route `PATCH /finance/invoice/tax-report/batch` dihapus.
      - Swagger diperbarui: status tiga nilai + `tax_report_reason`/`tax_report_from`, `buckets`, `owner.visible`, `groups[].owned`.
    - `backend/src/controllers/financeInvoice.controller.js`
      - Daftar faktur di tab Tagihan Penjualan pelanggan/bisnis membawa `tax_report_status` lewat `attachOwnerInvoiceTaxReportStatus`.
      - Swagger kedua endpoint diperbarui.
  - **Backend — Konfigurasi & i18n**
    - `backend/src/config/privilegeDictionary.json`: deskripsi `financeInvoice.changeSensitive` disesuaikan dengan istilah "dikecualikan".
    - `backend/src/locales/{id,en}/translation.json`: key `taxReportBatchUpdated` dihapus bersama endpoint `batch`.
    - `backend/src/models/financeInvoice.model.js`, `backend/src/utils/taxReportMonth.js`: penyesuaian komentar/ekspor.
  - **Frontend**
    - `frontend/src/app/pages/users/components/InvoiceTaxReportDrawer.jsx`
      - Dirombak:
        - pencarian dan saringan status;
        - ringkasan per layanan;
        - pratinjau dampak ganti bulan mulai dari `buckets`;
        - baris terkunci (tertahan aturan atau pemilik belum tampil);
        - baris aturan layanan pihak lain hanya-baca;
        - pemberitahuan pemilik belum tampil.
    - `frontend/src/app/pages/users/components/invoiceTaxReport.js`
      - Logika murni drawer:
        - kapan baris aturan "faktur tanpa layanan" ditampilkan;
        - faktur terkunci;
        - ringkasan dan pratinjau dampak.
    - `frontend/src/app/pages/users/components/TaxReportServicesCard.jsx`
      - Bawaan "semua faktur" di balik tautan "Ubah".
      - Label aturan tersimpan per layanan dan info aturan pemilik.
      - Peringatan bila aturan lama akan diganti.
    - `frontend/src/app/pages/users/customer/profile.jsx`, `business/profile.jsx`
      - Kolom Pelaporan di tab Tagihan Penjualan.
      - `?tab=invoice` membuka tab itu langsung.
    - `frontend/src/app/pages/finance/invoices/InvoiceTaxReportStatus.jsx`, `detail.jsx`, `index.jsx`, `schema/columns.jsx`
      - Badge di detail dan tabel hanya menampilkan status + alasan.
      - Aksi massal, tombol ubah, dan tautan "Atur di halaman pemilik" dihapus.
    - `frontend/src/components/shared/table/rows.jsx`, `status.js`
      - `InvoiceTaxReportStatusCell` menampilkan tooltip alasan (`data-tooltip`).
      - Peta status disesuaikan dengan tiga nilai.
    - `frontend/src/constants/privilegeDescriptions.{id,en}.json`, `frontend/src/i18n/locales/{id,en}/translations.json`
      - Teks alasan, ringkasan drawer, label aturan, dan pemberitahuan pemilik belum tampil.
  - **Dokumentasi**
    - `AGENTS.md`: butir §9 "Pelaporan per FAKTUR ke Partner API" diperbarui. Isinya kini menyebut drawer sebagai satu-satunya jalur ubah, alasan status, `owner.visible`, `groups[].owned`, `buckets`, urutan tulis aturan pemilik, dan tab Tagihan Penjualan.
  - **Test**
    - `backend/test/integration/invoiceTaxReport.test.js`: 17 → 23 test.
      - Ditambahkan:
        - aturan pemilik ditulis sebelum layanan (tunggal dan massal);
        - status gagal dihitung tidak menggagalkan tabel;
        - tab Tagihan Penjualan hanya untuk pelanggan internal dan tanpa `_id`;
        - drawer: cari, saring, dan rekap bucket;
        - alasan "Tidak dilaporkan" di tabel dan detail;
        - pemilik belum tampil.
      - Dihapus: test aksi massal tabel faktur, mengikuti endpoint-nya.
    - `frontend/src/app/pages/users/components/invoiceTaxReport.test.js`: 4 → 7 test.
      - Ditambahkan: baris aturan faktur tanpa layanan, faktur terkunci, serta ringkasan & pratinjau dampak.

---

## 📊 Ringkasan Hari Ini

| Issue | Commit | Pekerjaan |
|---|---|---|
| #593 | `205f0099` resolve #593 (squash `fbaa5293`, `b124a6a7`, `a385d5a8`) | Penyelesaian pelaporan per faktur ke Partner API:<br>• Status disederhanakan menjadi tiga nilai dengan alasan di tooltip.<br>• Drawer "Atur faktur" menjadi satu-satunya jalur ubah, dengan cari, saring, ringkasan, dan pratinjau dampak; aksi massal tabel dihapus.<br>• Kolom Pelaporan di tab Tagihan Penjualan.<br>• Pemilik yang belum tampil dan layanan milik pihak lain ditangani dengan benar.<br>• Aturan pemilik ditulis sebelum layanan.<br>• Test: backend 23, frontend 7 (+9 hari ini, total 30 untuk #593). |

> Catatan merge: `master` bertambah `resolve #592` (27 November 18:51) dan dua `resolve #595` (30 November 06:49 dan 14:51), semuanya milik Dedy S.N Putra. `resolve #593` belum berada di atasnya, tetapi `git merge-tree` tidak menemukan konflik.
>
> Catatan: tidak ada commit pada 28–29 November, jadi tidak ada laporan untuk tanggal itu.
