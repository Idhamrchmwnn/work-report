# 📝 Daily Work Report - Idham (2026-12-21)

- Hari ini mengerjakan dua issue: **#645** (skrip impor titik ODP/ODC Ringnet ke modul Sites, sudah selesai dan sudah di-merge) dan **#647** (halaman massal "Atur Pelaporan" faktur, masih berjalan).
- Pagi hari branch `issue-638` di-rebase ke `origin/master` (`c93cc3a7`). Hasilnya identik dengan master karena #638 sudah di-merge Dedy pada 19 Desember.
- #647 masih berupa dua commit `save #647` dan belum di-squash menjadi `resolve #647`.

---

## 🌿 Branch: `issue-645`

### 📌 Informasi Issue

| Item | Isi |
|---|---|
| Issue | #645 — Import ODP ODC Ringnet |
| Status issue | CLOSED |
| Commit | `3788fab9` `resolve #645` (12:27) |
| Basis | `c93cc3a7` (master saat itu) |
| Merge ke master | `a3aa8af3` oleh Dedy S.N Putra, 16:02 |

### 📅 Rincian Commit

| Waktu | Commit | Keterangan |
|---|---|---|
| 12:27 | `3788fab9` `resolve #645` | Skrip baru `backend/scripts/importLocationPoints.js` (+289 baris) |

#### Rincian per berkas — Backend

- **`backend/scripts/importLocationPoints.js`** (baru):
  - Mengimpor titik ODC/ODP/POP/closure/BTS dari ekspor daftar Google Maps (JSON `{ list, pins: [{ no, nama, catatan, alamat, lat, lng }] }`) ke modul Sites (koleksi `locations_pop`).
  - Nama site diambil dari kolom `catatan`. Kolom `nama` di ekspor Google biasanya "Pin dipasang"/"Dropped pin" atau nama tempat, bukan nama perangkat.
  - `classifyPin` menebak jenis dari teks catatan, dengan urutan tetap:
    - ODC.
    - ODP, termasuk salah ketik `OPD` dan rasio splitter di awal nama seperti `1:8`.
    - POP di awal teks.
    - Closure (`Jointer`, termasuk variasi salah ketik "clousure" dan `JB`).
    - POP di tengah teks.
    - BTS.
  - Titik tanpa catatan atau berjenis tak dikenal dilewati.
  - Nama ganda di dalam berkas diberi akhiran " (2)", " (3)", dst.
  - Skrip aman dijalankan ulang:
    - Nama yang sudah ada di database dilewati, tanpa membedakan huruf besar/kecil.
    - Titik yang sudah pernah diimpor dikenali dari penanda `[import-odp:<list>#<no>]` di `notes` dan dilewati.
  - Bawaan dry-run, tidak menulis apa pun. Opsi yang tersedia:
    - `--apply` untuk menyimpan.
    - `--file` untuk memilih berkas sumber.
    - `--report` untuk menulis laporan JSON siap/dilewati.
  - Sebelum menulis, skrip memeriksa rentang `maps_id` baru terhadap penghitung `identitycounters` (`LocationPOP.maps_id_num`). Bila bentrok, `--apply` dibatalkan.
  - Model Mongoose baru diimpor saat `--apply`, supaya hook model mengisi `location`. Peralatan fiber (`fiber_equipments`) tidak dibuat.

**Hasil test:** skrip ini tidak punya test otomatis. Pemeriksaannya lewat mode dry-run.

### 🔁 Sebelum → Sesudah

| Sebelum | Sesudah |
|---|---|
| Titik ODP/ODC Ringnet hanya ada di daftar Google Maps | Dapat diimpor ke Sites dengan dry-run lebih dulu, jenis ditebak otomatis, dan aman diulang |
| Menjalankan impor dua kali berisiko menggandakan site | Nama yang sudah ada dan penanda impor dilewati |

---

## 🌿 Branch: `issue-647`

### 📌 Informasi Issue

| Item | Isi |
|---|---|
| Issue | #647 — Implementasi Bulk Input untuk Pelaporan Invoice |
| Status issue | OPEN |
| Tujuan | Admin bisa mengatur pelaporan faktur banyak pelanggan sekaligus |
| Commit | `00fbbe3c` `save #647` (13:59), `feeb308a` `save #647` (20:10) |
| Basis | `c93cc3a7`. Master sudah maju ke `df186179` |
| Total perubahan | 42 berkas, +5.907 / −366 |
| Status push | Sudah di-push, `origin/issue-647` sinkron |

### 📅 Rincian Commit

| Waktu | Commit | Keterangan |
|---|---|---|
| 13:59 | `00fbbe3c` `save #647` | Halaman massal "Atur Pelaporan" (backend + frontend + test), 27 berkas, +4.277 / −51 |
| 20:10 | `feeb308a` `save #647` | Bulan **akhir** pelaporan (`tax_report_until`) di semua jalur, perbaikan drawer dan halaman massal, 33 berkas, +1.810 / −495 |

#### Rincian per berkas — Backend

- **`routes/customer.route.js`, `routes/business.route.js`:**
  - `POST /customer|business/tax-report/bulk/read` dan `PATCH /customer|business/tax-report/bulk/update`.
  - Hak akses `customer.changeSensitive` / `business.changeSensitive`, lengkap dengan Swagger.
- **`routes/financeInvoice.route.js`:**
  - `GET /finance/invoice/tax-report/:owner_type/:owner_id/invoice` (`financeInvoice.changeSensitive`).
  - Mengembalikan daftar faktur satu pemilik untuk halaman massal.
- **`controllers/taxReportBulk.controller.js`** (baru):
  - Factory `makeBulkReadHandler` / `makeBulkUpdateHandler` per jenis pemilik.
  - Validasi ketat body:
    - Id wajib string ObjectId.
    - Daftar dibatasi jumlahnya.
    - Bulan berformat `YYYY-MM`.
    - Rentang terbalik dalam satu body ditolak 422.
  - Bagian faktur/bulan mulai wajib `financeInvoice.changeSensitive`, dan ditolak 403 sebelum apa pun ditulis.
- **`controllers/invoiceTaxReport.controller.js`:**
  - Handler `listOwnerInvoiceForBulk`.
  - `PATCH .../from` kini menerima `report_until`.
- **`services/taxReport.service.js`** (+650, lalu dirombak ±775 baris):
  - `findBulkTaxReportOwners` membaca maksimal 50 pemilik beserta layanan, aturan, dan versi `fingerprint` per pemilik.
  - `setBulkTaxReport` menyimpan per pemilik dengan urutan yang sama dengan jalur tunggal: kecualikan → aturan pemilik → layanan + aturannya dalam satu update → laporkan lagi. Bentrok versi satu pemilik tidak menggagalkan pemilik lain.
  - Commit kedua menambah bulan akhir:
    - `groupByReportFrom(..., 'tax_report_until')`, `afterEndDate`, dan `ruleHold`.
    - Alasan `after_end` diletakkan sesudah `before_start`.
    - Faktur yang merujuk beberapa layanan memakai bulan mulai terbaru dan bulan akhir terawal.
  - `reportFromUpdate` menulis dan menghapus `tax_report_from` maupun `tax_report_until`. Aturan dedicated disalin ke akun PPPoE tertautnya.
- **`utils/taxReportMonth.js`:** `nextReportMonth`. Bulan akhir bersifat inklusif, jadi faktur terbit sejak awal bulan berikutnya tertahan.
- **Model `customer`, `partner`, `radiusAuthentication`, `productDataAccess`:** field `tax_report_until`.
- **`utils/validation-data.js`:** `cleanFormData` membuang `tax_report_until`.
- **`controllers/partnerApiInvoice.controller.js`:** admin p-api yang membuat faktur internal sesudah bulan akhir ditolak 422 `finance.invoice.afterTaxReportEnd`.
- **`controllers/financeInvoice.controller.js`:** kolom `tax_report_until` ikut dikirim untuk tooltip.
- **Locale `id`/`en`:** key baru, termasuk `afterTaxReportEnd` dan pesan rentang terbalik.
- **`config/privilegeDictionary.json`:** endpoint baru ditambahkan ke `apiEndpoints`.
- **`AGENTS.md`:** butir "Pelaporan per FAKTUR" diperbarui dengan halaman massal dan bulan akhir.

#### Rincian per berkas — Frontend

- **`pages/users/taxReportBulk/index.jsx`** (baru), dibuka dari `customer|business/taxReportBulk.jsx` dan route `/users/customer|business/tax-report?id=..`:
  - Halaman "Atur Pelaporan" untuk maksimal 50 pemilik.
  - Simpan per pemilik, dengan ringkasan hasil per pemilik.
- **`taxReportBulk/OwnerCard.jsx`:** kartu per pemilik berisi layanan yang dilaporkan, bulan mulai/akhir per layanan dan pemilik, serta pratinjau dampak.
- **`taxReportBulk/OwnerInvoiceList.jsx`:** daftar faktur per pemilik untuk mengecualikan dan melaporkan lagi.
- **`taxReportBulk/bulkLogic.js`:**
  - Logika murni, termasuk `classifyInvoice` yang wajib mengikuti urutan alasan `explainNotReportedInvoices`.
  - Penyusun payload berisi selisih saja.
  - `BULK_MAX_OWNERS`.
- **`components/TaxReportBatchModal.jsx`:** tombol "Atur Pelaporan" dari modal aksi massal tabel. Tombol nonaktif disertai peringatan bila jumlah pilihan melebihi batas.
- **`components/taxReportConfig.js`:** `buildBulkPageUrl`.
- **`components/InvoiceTaxReportDrawer.jsx`, `TaxReportServicesCard.jsx`, `invoiceTaxReport.js`:**
  - Drawer bisa mengatur bulan akhir.
  - Kartu Pelaporan menghapus bulan akhir saat melaporkan lagi.
- **`finance/invoices/InvoiceTaxReportStatus.jsx`, `detail.jsx`, `shared/table/rows.jsx`:** tooltip alasan `after_end` menampilkan bulan akhir.
- **i18n `id`/`en`:** key `finance.invoice.taxReport.bulk.*` dan bulan akhir.

#### Rincian per berkas — Test

- **`backend/test/integration/taxReportBulk.test.js`** (baru, 13 test) menguji:
  - Bulan mulai berbeda per pelanggan/layanan.
  - Urutan tulis per pemilik.
  - Melaporkan lagi faktur.
  - Pelanggan bisnis + PPPoE tertaut.
  - Rentang bulan akhir.
  - Rentang terbalik.
  - Hasil yang sama dengan drawer dan Partner API.
- **`backend/test/integration/invoiceTaxReport.test.js`** (+232 baris): kasus bulan akhir.
- **`frontend/.../bulkLogic.test.js`** (baru), **`invoiceTaxReport.test.js`**, **`taxReportConfig.test.js`**: kasus baru.

**Hasil test (dijalankan ulang saat menyusun laporan)**

| Test | Hasil |
|---|---|
| Backend `taxReportBulk.test.js` | ✅ 13 lulus |
| Backend `invoiceTaxReport.test.js` | ✅ 28 lulus |
| Frontend `bulkLogic`, `invoiceTaxReport`, `taxReportConfig` | ✅ 28 lulus (3 berkas) |

### 🔁 Sebelum → Sesudah

| Sebelum | Sesudah |
|---|---|
| Aturan pelaporan per faktur hanya bisa diatur satu pemilik per drawer | Halaman "Atur Pelaporan" mengatur sampai 50 pelanggan/bisnis sekaligus, dibuka dari aksi massal tabel |
| Aksi massal tabel hanya melaporkan atau membatalkan semua layanan | Bisa juga mengatur layanan, bulan mulai, dan faktur per data |
| Pelaporan hanya punya bulan mulai (`tax_report_from`) | Ada bulan akhir (`tax_report_until`, inklusif) di layanan dan pemilik. Faktur sesudahnya tertahan dengan alasan `after_end` |
| Partner API menerima faktur internal di luar rentang pelaporan | Ditolak 422 `afterTaxReportEnd`, supaya faktur tidak "hilang" bagi pembuatnya |

---

### 📊 Ringkasan Hari Ini

| Issue | Commit | Status | Berkas | Baris |
|---|---|---|---|---|
| #645 | `3788fab9` | Selesai, di-merge (`a3aa8af3`) | 1 | +289 |
| #647 | `00fbbe3c`, `feeb308a` (save) | Dalam pengerjaan | 42 | +5.907 / −366 |

### ⚠️ Catatan

- #647 masih dua commit `save #647` dan perlu di-squash menjadi `resolve #647` sebelum PR.
- `issue-647` berbasis `c93cc3a7`, sedangkan master sudah memuat #644, #645, dan #649 (`df186179`). Perlu rebase sebelum PR.
- Merge oleh Dedy S.N Putra:
  - 19 Des: #641 (`b9637b85`) dan #638 (`7eab3d1d`, `c93cc3a7`).
  - 21 Des: #644 (`48c2c92d`, `11ca53b2`), #645 (`a3aa8af3`), dan #649 (`34619943`, `df186179`).
- Skrip #645 belum punya test otomatis. Sebelum `--apply` di produksi, pastikan `MONGODB_*` menunjuk database yang benar dan jalankan dry-run dulu.
