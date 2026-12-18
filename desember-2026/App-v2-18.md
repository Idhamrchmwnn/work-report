# 📝 Daily Work Report - Idham (2026-12-18)

Hari ini fokus melanjutkan **#638 — menu Pengaturan > Developer > Impor Data**:

- Branch `issue-638` di-rebase ke `master` terbaru (`7680fa6f`). Isinya sudah memuat #636 dan #638 versi kemarin yang digabung Dedy S.N Putra.
- Ditambahkan jenis impor kedua, **Pelanggan & Layanan Internal**.
- Template Excel kini disajikan dari server, berupa berkas desain tim.
- Skrip CLI impor dari #636 dihapus karena seluruh fungsinya sudah ada di menu.
- Sore hari: impor dibuat **semua atau tidak sama sekali**. Bila satu baris gagal disimpan, semua data yang sempat dibuat pada impor itu dihapus lagi.
- Semua perubahan digabung menjadi satu commit `resolve #638` dan di-push ke origin.

---

## 🌿 Branch: `issue-638`

### 📌 Informasi Issue

- **Issue:** #638 — *Implementasi Menu Import Pelanggan di Pengaturan Pengembang* (status: OPEN)
- **Commit akhir:** `b0395e95` — `resolve #638` (amend 18:18), berbasis `master` `7680fa6f`
- **Perubahan hari ini** (dibanding hasil rebase pagi `2a949ae8`): 32 berkas, +3.590 / −2.022
  - Sekitar 1.600 baris yang terhapus berasal dari skrip CLI #636 beserta test-nya.

### 📅 Rincian Commit

| Waktu | Commit | Keterangan |
|---|---|---|
| 15:08 | `2a949ae8` | Rebase `resolve #638` versi kemarin malam ke `master` `7680fa6f` (tanpa konflik). Versi kemarin malam adalah `f22eedb7`, di-commit ulang oleh Dedy pukul 20:43. |
| 15:33 | `a84a44a1` | `resolve #638`: tambah jenis impor **Pelanggan & Layanan Internal** (18 berkas, +2.563 / −50) |
| 17:17 | `599d543f` | Kedua commit digabung jadi satu `resolve #638` di atas `master`, lalu di-push paksa. Isinya: template Excel dari server, `safeErrorMeta`, perbaikan NPWP, dan penghapusan skrip CLI. |
| 18:18 | `b0395e95` | Amend `resolve #638` lalu di-push paksa (12 berkas, +468 / −55). Isinya: pembatalan menyeluruh bila satu baris gagal, username untuk pelanggan bisnis, dan deteksi duplikat yang lebih jelas. |

#### Rincian per berkas — Backend

- **`services/dataImport/internalCustomerServiceImport.service.js`** (baru, 1.255 baris): impor Pelanggan & Layanan Internal. Satu baris = satu layanan; baris dengan ID Sementara yang sama = satu pelanggan.
  - **Jenis pelanggan dan layanan:**
    - "Pelanggan" = `Customer` dengan `pid: 'master'`, hanya untuk Broadband.
    - "Pelanggan Bisnis" = `Partner` dengan `reseller: false`, hanya untuk Internet Dedicated atau Akses Data.
    - Konten Premium ditolak.
  - **Pelanggan yang sudah ada dipakai ulang.** Pelanggan reguler dicocokkan dari HP + KTP; pelanggan bisnis dari NPWP. Bila namanya berbeda dari data lama, barisnya diberi status `review` (`existingNameDiffers`).
  - **Akun RADIUS dan IP:**
    - Akun RADIUS hanya dibuat bila kolom Username diisi. Broadband tanpa Username hanya membuat pelanggannya, dengan peringatan `noAccount`.
    - IP Static harus berada di IP Pool radius **internal**. IP dicadangkan lewat `syncStaticIpReservation` **sebelum** akun ditulis, dan dilepas bila penyimpanan gagal.
  - **Semua atau tidak sama sekali (amend 18:18):** setiap dokumen yang dibuat dicatat (`track`).
    - Bila satu baris gagal disimpan, proses berhenti. Lalu `rollbackCreated` menghapus permanen, dengan urutan terbalik, semua yang sempat dibuat: akun, cadangan IP, target trafik broadband (termasuk RRD-nya), cache RADIUS, layanan, dan pelanggan.
    - Baris lain ditandai `importCanceled`, dan hasilnya membawa `rollback: { failed_row, not_removed }`.
    - Sebelumnya hanya baris yang gagal yang dibersihkan, sementara baris lain tetap tersimpan.
  - **Username pelanggan bisnis (amend):** pelanggan bisnis kini selalu diberi username otomatis, seperti form web. Indeks `username_1` di database lama tidak sparse, jadi pelanggan bisnis kedua tanpa username ditolak sebagai duplikat.
  - **Pratinjau** juga menjalankan validasi model layanan dan akun (`checkServiceModel`) dengan data yang sama persis dengan yang disimpan (`buildAccountData` / `buildDedicatedData`).
  - **Batasan:** tagihan otomatis tidak dinyalakan dan tiket tidak ditautkan. Status aktif hanya bila Tanggal Aktif diisi.
- **`utils/dataImport/internalCustomerServiceRow.js`** (baru, 436 baris): definisi kolom template dan validasi per baris.
  - Angka bernotasi ilmiah (`6.28E12`) dikembalikan ke teks lewat `expandNumberText`.
  - Tanggal boleh `DD-MM-YYYY` atau nomor seri Excel.
  - Kolom pelanggan pada baris lanjutan wajib sama dengan baris utama (`findGroupMismatch`).
- **`services/dataImport/idCounter.service.js`** (baru): memeriksa penghitung ID `identitycounters` untuk Customer, Partner, Dedicated, dan RadAuth.
  - Penghitung yang tertinggal dinaikkan dengan `$max` (hanya menaikkan).
  - Bila masih bentrok, impor dibatalkan sebelum ada data yang ditulis.
- **`utils/dataImport/safeErrorMeta.js`** (baru): metadata log galat tanpa pesan galat, hanya nama/kode dan bingkai stack. Alasannya, pesan galat database bisa memuat nilai sel (`dup key: { username: "..." }`). Dipakai di semua log galat impor.
- **`services/dataImport.service.js`:**
  - Registry `IMPORT_TYPES` ditambah `internal_customer_service`.
  - Tiap jenis kini punya `templateFile` dan nama unduhan yang diterjemahkan.
  - Fungsi baru `getDataImportTemplateFile`.
- **`controllers/dataImport.controller.js` + `routes/dataImport.route.js`:** endpoint baru `GET /data-import/template/:type` (`protectedDeveloper`, dengan Swagger). Swagger `type` yang lain diberi `enum` dan field `service_id`.
- **`data/dataImportTemplates/customer_partner.xlsx` dan `internal_customer_service.xlsx`** (baru): berkas template desain tim, berisi sheet Data + Petunjuk, dropdown, dan kolom teks. Baris datanya kosong.
- **`services/dataImport/customerPartnerImport.service.js`:**
  - NPWP dibandingkan berdasarkan **angkanya** (`npwpKey`). Data lama bertanda hubung atau titik (mis. `12.345.678-9...`) kini ikut terdeteksi sebagai duplikat.
  - `loadExistingCustomers` diekspor supaya dipakai ulang impor internal.
  - **Semua atau tidak sama sekali (amend):** satu baris gagal disimpan = pelanggan yang sudah dibuat pada eksekusi itu dihapus permanen (`rollbackCreated`), dan baris lain ditandai `importCanceled`.
- **`utils/dataImport/describeSaveError.js`** (baru, amend): pemetaan galat simpan ke `{ code, params }`, dipakai bersama kedua jenis impor.
  - Duplicate key yang dibungkus Mongoose (`cause.code === 11000`, dari skema `unique: [true, 'PESAN']`) kini dilaporkan sebagai `saveDuplicate` beserta nama field-nya.
  - Sebelumnya galat seperti itu hanya dilaporkan sebagai `saveFailed`, tanpa keterangan.
- **`services/dataImport.service.js` (amend):** riwayat impor yang dibatalkan dicatat `failed` (bukan `done`) dan dilog `warn`.
- **`models/dataImport.model.js`:** enum `type` ditambah `internal_customer_service`.
- **Locale `id` / `en`:** nama berkas template, dan pesan `counterCollision` dibuat umum (tidak hanya "ID pelanggan").
- **Dihapus:** `scripts/importCustomerPartner.js`, `scripts/lib/confirm.js`, `scripts/lib/customerPartnerImportRow.js`, `scripts/lib/xlsxReader.js` (skrip CLI #636). Seluruh fungsinya sudah ada di menu.
- **`AGENTS.md`:** aturan impor dipindah ke §2.A.45. Isinya kini memuat jenis impor internal, template dari server, dan `safeErrorMeta`.

#### Rincian per berkas — Frontend

- **`dataImport/templateExport.js`:** template tidak lagi disusun di browser dengan SheetJS. Berkas diunduh dari `GET /data-import/template/:type`, dan nama berkas diambil dari `Content-Disposition`.
- **`dataImport/utils.js`:**
  - Ditambah `SERVICE_IMPORT_TYPES`.
  - `describeRow` dan `buildReportCsv` kini tahu jenis impor, sehingga teks "sudah ada" berbeda untuk pelanggan dan layanan.
  - Ditambah kode masalah baru untuk impor internal.
  - Penyusun template versi browser dihapus.
- **`dataImport/DataImportTab.jsx`:**
  - Info "tagihan otomatis tidak dinyalakan" untuk jenis impor berlayanan.
  - Peringatan penghitung versi umum bila `max_used` tidak tersedia.
  - Info "kota dilewati" hanya muncul bila `cities_filled === false`.
- **`dataImport/ResultTable.jsx`:** menampilkan ID layanan/akun (`service_id`) di bawah ID pelanggan.
- **`DataImportTab.jsx` + `utils.js` (amend):**
  - Pemberitahuan merah "Impor dibatalkan karena baris N gagal disimpan".
  - Bila ada data yang gagal dihapus lagi, muncul pesan agar menghubungi developer (`rollbackIncomplete`).
  - Ditambah kode masalah `importCanceled` beserta aksinya.
- **i18n `id` / `en`** (±113 baris per bahasa): label jenis impor internal, kode masalah dan aksi baru, info tagihan, dan label ID layanan.

#### Rincian per berkas — Test

- **`test/integration/dataImportInternalCustomerService.test.js`** (baru, 16 test). Mencakup:
  - pelanggan baru dan pelanggan lama yang dipakai ulang;
  - satu pelanggan dengan banyak layanan;
  - akun RADIUS dan IP Static;
  - pembersihan bila gagal di tengah;
  - unggah ulang yang dilewati;
  - jenis layanan yang ditolak;
  - (amend) satu baris gagal → pelanggan, layanan, akun, IP, dan target trafik yang sudah dibuat ikut dihapus;
  - (amend) pelanggan bisnis selalu diberi username.
- **`test/unit/dataImportInternalRow.test.js`** (baru, 12 test): validasi baris, notasi ilmiah, tanggal, dan ketidaksamaan kolom pelanggan antarbaris.
- **`test/integration/dataImportTemplateFile.test.js`** (baru, 8 test): judul kolom di berkas template dikunci terhadap definisi kolom, berkas tidak berisi baris data, dan endpoint template.
- **`test/integration/dataImportCustomerPartner.test.js`:** tambah kasus NPWP bertanda hubung. Amend menambah kasus pembatalan menyeluruh dan duplicate key yang dibungkus Mongoose (total 12 test).
- **`dataImport/utils.test.js`** (frontend): disesuaikan dengan teks per jenis impor.
- **Dihapus:** `test/unit/importCustomerPartnerCli.test.js` dan `importCustomerPartnerRow.test.js`, ikut skrip CLI.

**Hasil test (dijalankan ulang saat menyusun laporan):**
- Backend, 6 berkas impor: **68 lulus**.
- Frontend `utils.test.js`: **10 lulus**.

### 🔁 Sebelum → Sesudah

| Aspek | Sebelum | Sesudah |
|---|---|---|
| Jenis impor | Hanya Pelanggan Mitra/POP | + **Pelanggan & Layanan Internal**: pelanggan reguler + Broadband, pelanggan bisnis + Dedicated / Akses Data, akun RADIUS opsional |
| Template Excel | Disusun di browser oleh SheetJS (polos, tanpa dropdown) | Berkas desain tim diunduh dari server (`GET /data-import/template/:type`). Judul kolom dikunci test. |
| Pembanding NPWP | Teks persis: `12.345...` ≠ `12345...` | Berdasarkan angka (`npwpKey`): data lama berformat ikut terdeteksi duplikat |
| Log galat impor | `err.message` + `stack` (bisa memuat nilai sel / data pribadi) | `safeErrorMeta`: nama/kode + bingkai stack saja |
| Penghitung ID | Hanya ID pelanggan | Customer, Partner, Dedicated, dan RadAuth (`idCounter.service.js`) |
| Satu baris gagal saat disimpan | Baris lain tetap tersimpan (impor setengah jadi) | **Semua atau tidak sama sekali**: semua data eksekusi itu dihapus lagi (termasuk akun, IP, target trafik), dan baris lain `importCanceled` |
| Galat duplikat dari skema Mongoose | `saveFailed` tanpa keterangan | `saveDuplicate` + nama field |
| Pelanggan bisnis kedua tanpa username | Ditolak duplikat `username_1` | Username dibuat otomatis seperti form web |
| Skrip CLI `importCustomerPartner.js` | Ada (dari #636) | Dihapus; impor hanya lewat menu |

### 📊 Ringkasan Hari Ini

| Issue | Commit | Berkas | Test |
|---|---|---|---|
| #638 Menu Impor Data (lanjutan) | `b0395e95` `resolve #638` | 32 berkas, +3.590 / −2.022 (dibanding hasil rebase) | 68 backend + 10 frontend lulus |

### ⚠️ Catatan

- **Status `master`:** Dedy S.N Putra kemarin malam (17 Des) menggabungkan #636 (`f9f2c340`, `edee5836`), #638 versi awal (`1439d05a`), dan #631, lalu `update changelog` (`7680fa6f`).
  - `issue-638` sudah berbasis `7680fa6f`, jadi saat ini **tidak perlu rebase**.
- **Sudah satu commit:** branch `issue-638` sudah berupa satu commit `resolve #638` dan siap dibuat PR.
- **Penghapusan skrip CLI yang sudah ada di `master`:** skrip CLI #636 sudah masuk `master`, dan PR ini menghapusnya. Pastikan tim tidak lagi memakai skrip itu di server.
- **Belum dicakup:** impor internal tidak menyalakan tagihan otomatis, tidak menautkan tiket, dan tidak menerima Konten Premium (keputusan produk).
- **Hapus permanen saat pembatalan:** data yang dibatalkan dihapus permanen (bukan soft delete), karena soft delete tetap mengunci HP/KTP/username/nama unik dan unggah ulang akan gagal.
- **Pembatalan bisa tidak tuntas:** bila ada dokumen yang gagal dihapus (`not_removed` > 0), UI meminta admin menghubungi developer. Detail kegagalannya ada di log `error`, tanpa isi baris.
