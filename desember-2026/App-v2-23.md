# 📝 Daily Work Report - Idham (2026-12-23)

- Hari ini mengerjakan **#656** (Faktur Berulang untuk pelanggan mitra).
- Fitur baru: menu Keuangan > Faktur Berulang. Admin membuat jadwal faktur bulanan untuk satu pelanggan mitra (bulan mulai sampai bulan akhir, item bebas), dan job harian 01.15 WIB menerbitkan fakturnya.

---

## 📅 Laporan Harian - 23 Desember 2026

---

## 🌿 Branch: `issue-656` — Implementasi Jadwal Faktur Berulang untuk pelanggan mitra

### 📌 Informasi Issue

| Item | Isi |
|---|---|
| Issue | #656 — Implementasi Jadwal Faktur Berulang untuk pelanggan mitra |
| Status issue | OPEN |
| Latar belakang | Banyak pelanggan mitra belum punya akun PPPoE, jadi fakturnya dibuat manual tiap bulan. Admin minta faktur berulang yang bisa dijadwalkan (bulan mulai hingga bulan akhir), khusus pelanggan mitra |
| Status branch | Belum di-merge (masih `save #656`) |
| Commit | `110f128e` `save #656` (17:03) |
| Basis | `03816237` (update changelog). Master sudah maju ke `b59b8dd1` (#657, #658) |
| Total perubahan | 54 berkas, +5.145 / −138 |
| Status push | Sudah di-push, `origin/issue-656` sinkron |
| Spec | `docs/superpowers/specs/2026-12-23-recurring-invoice-design.md` |

### 📅 Rincian Commit

#### [110f128e] - save #656 - 23 Des 2026 17:03

#### Rincian per berkas — Backend

- **`models/financeInvoiceRecurring.model.js`** (baru), koleksi `finance_invoice_recurrings`:
  - Satu dokumen = satu jadwal untuk satu pelanggan mitra (`customer`), dengan salinan mitra pemilik (`partner`) dan akun PPPoE opsional (`ref_auth`).
  - Isi faktur: `name` (boleh memuat `%month%`), `item`, pajak (`tax`, `tax_type`, `tax_inclusive`), `messages`, `off_on_expired`.
  - Jadwal: `issue_day` (1-28), `due_days` (0-60), `start_month`, `end_month`, `next_month` (bulan berikutnya yang akan diterbitkan), `deferred_since` (bulan sedang ditunda karena tunggakan).
  - Status `active` / `paused` / `ended` / `stopped`, riwayat bulan yang dilewati (`skipped[]` beserta alasan), penghitung kegagalan beruntun, `pause_reason`, `created_by`/`updated_by`.
  - ID berurutan `recurring_invoice_id` (auto increment), soft delete, indeks `{ status, next_month }` dan `{ customer }`.
- **`models/financeInvoice.model.js`:** field `recurring_invoice` (ref jadwal, indeks sparse) dan `recurring_month` pada faktur, hanya diisi generator.
- **`utils/invoiceRecurringSchedule.js`** (baru), fungsi murni penjadwalan dalam zona WIB (container backend berjalan UTC):
  - `wibToday`, `wibMonthStart`, `scheduledDate`.
  - `resolveIssueDate`: tanggal terjadwal bila masih di bulan yang sama dan tidak ditunda, selain itu hari ini. Faktur tidak pernah bertanggal mundur lintas bulan.
  - `resolveDueDate`: jatuh tempo = yang lebih lambat antara tanggal terbit + `due_days` dan hari ini + 3 hari, supaya faktur susulan tidak langsung lewat jatuh tempo.
  - `renderInvoiceName` mengganti `%month%` dengan nama bulan (id/en), `listMonths` menyusun daftar bulan dalam rentang.
- **`utils/invoiceRecurringInput.js`** (baru): `pickRecurringInput`, daftar-putih + cek tipe body create/update. Field yang diatur server (`next_month`, `status`, `skipped`, `deferred_since`, penghitung) tidak pernah diterima, objek operator Mongo ditolak, dan `customer_id` dari pemilih pelanggan diterima saat membuat.
- **`services/financeInvoiceRecurring.service.js`** (baru), mengelola jadwal:
  - `assertPartnerCustomer`: pelanggan harus pelanggan mitra yang sah (pelanggan dan mitra `reseller` tidak terhapus, memakai `notTruthyFlag('deleted')`). `assertRefAuthOwned`: akun PPPoE harus milik pelanggan itu.
  - `assertLinkedIssueDay`: akun bertagihan otomatis wajib `issue_day` 1 (422 `linkedIssueDayFirst`), karena tanggal lain selalu kalah dari tagihan otomatis.
  - `validateDraft`: rentang maksimal 24 bulan (`MAX_RECURRING_MONTHS`), item dan pajak divalidasi dengan validator faktur yang sama.
  - `previewRecurringInvoice`: daftar bulan beserta tanggal terbit, jatuh tempo, dan total, plus peringatan dampaknya ke tagihan otomatis.
  - `createRecurringInvoice`, `updateRecurringInvoice` (hanya bulan yang belum terbit; bulan mulai terkunci setelah ada bulan diproses; memendekkan bulan akhir sampai bulan yang sedang tertunda = jadwal `ended`).
  - `changeRecurringInvoiceStatus`: aksi `pause` / `resume` / `stop` secara atomik (`stopped` permanen).
  - Ubah dan aksi status memakai penguncian optimistik `__v` (409 bila bentrok).
  - `findListRecurringInvoiceForTable`: kolom turunan `is_deferred` ("Menunggu pelunasan") diterjemahkan menjadi klausa `deferred_since` lalu dibuang dari `columnFilters`.
  - `findRecurringInvoiceDetail`: detail + timeline per bulan (`issued` / `skipped` / `deferred` / `upcoming`).
  - `findInvoiceRecurringOrigin`: asal jadwal sebuah faktur untuk badge di detail faktur.
- **`services/financeInvoiceRecurringRun.service.js`** (baru): `generateDueRecurringInvoices`, generator yang dipanggil job harian:
  - Satu bulan per jadwal per jalan (backlog dikejar harian). Faktur terbit lewat `createNewInvoice` dengan `client_ref` `recurring-invoice:<_id>:<YYYY-MM>`, jadi idempoten. Faktur yang dibatalkan admin tidak diterbitkan ulang.
  - `next_month` dimajukan bersyarat nilai yang dibaca, jadi dua job bersamaan tidak menggandakan faktur.
  - `isCustomerOverdue`: pelanggan yang punya faktur `unpaid` lewat jatuh tempo (akun mana pun) membuat bulan itu DITUNDA (`deferred_since`), bukan dilewati. Bulan itu terbit otomatis setelah lunas.
  - `isAccountBilledElsewhere`: bila akun tertaut sudah ditagih faktur lain bulan itu, bulan dilewati dengan alasan `already_billed`.
  - Kelayakan dicek ulang tiap terbit: bukan pelanggan mitra lagi atau akun hilang = jadwal `paused` dengan alasan. Pelanggan yang dipindah ke mitra lain tetap lanjut dan salinan `partner` diperbarui.
  - Tiga kegagalan tak terduga beruntun = `paused` (`repeatedFailure`). Error keuangan (mis. periode terkunci) = bulan dilewati dengan kode itu sebagai alasan.
  - Batas pengaman 5.000 jadwal per jalan (`warn` bila tercapai). Log hanya satu ringkasan per jalan, tanpa nama, nominal, atau item.
- **`controllers/financeInvoiceRecurring.controller.js`** (baru): handler list, preview, create, detail, update, change-status. `withServiceStatus` menerapkan `statusCode` service dan kode error keuangan ke `res` sebelum dilempar ulang. Id, body, dan `__v` divalidasi lebih dulu (400).
- **`routes/financeInvoiceRecurring.route.js`** (baru), lengkap dengan Swagger. Memakai key faktur yang sudah ada, tanpa key baru:
  - `POST /finance/invoice-recurring/list` (`financeInvoice.list`)
  - `POST /finance/invoice-recurring/preview` dan `/create` (`financeInvoice.create`)
  - `GET /finance/invoice-recurring/read/:recurring_invoice_id` (`financeInvoice.read`)
  - `PATCH /finance/invoice-recurring/update/:recurring_invoice_id` (`financeInvoice.update`)
  - `PATCH /finance/invoice-recurring/change-status/:recurring_invoice_id` (`financeInvoice.changeStatus`)
- **`app.js`:** memasang route baru di `/api/v1`.
- **`controllers/internal.controller.js`, `routes/internal.route.js`:** `POST /internal/cron/invoice-recurring-run`, dibungkus `respondWithCronJob` (job latar bila lebih dari 20 detik). Hasil: `{ checked, issued, deferred, skipped, paused, ended, failed }`.
- **`services/cronSettings.service.js`:** `financeInvoiceRecurringRun` masuk daftar job yang bisa dinyalakan/dimatikan.
- **`services/financeAutoInvoiceSelection.service.js`:** faktur berulang SUSULAN untuk bulan sebelumnya (`recurring_month` < bulan berjalan) tidak dihitung sebagai faktur tanpa akun yang menahan tagihan otomatis. Tanpa ini, melunasi tunggakan bisa menghilangkan tagihan paket bulan berjalan.
- **`services/financeInvoice.service.js`:** `validateInvoiceItems` dan `validateTax` diekspor untuk dipakai ulang. `createNewInvoice` meneruskan `recurring_invoice`/`recurring_month` dari generator.
- **`controllers/financeInvoice.controller.js`, `routes/financeInvoice.route.js`:** detail faktur membawa `recurring_origin` (`recurring_invoice_id` + bulan), didokumentasikan di Swagger.
- **`utils/validation-data.js`:** `cleanFormData` membuang `recurring_invoice` dan `recurring_month`, jadi klien tidak bisa mengisinya.
- **Locale `id`/`en`:** 21 key baru (`finance.invoiceRecurring.*`).
- **`config/privilegeDictionary.json`:** endpoint baru ditambahkan ke `apiEndpoints` key faktur.
- **`data/aiNavigationRoutes.json`:** menu Faktur Berulang ditambahkan ke peta menu AI Agent.
- **`AGENTS.md`:** butir baru §2.A.46 "Faktur berulang pelanggan mitra" berisi aturan keras fitur ini.

#### Rincian per berkas — Cron Worker

- **`jobs/repeatPatterns.js`** (baru): `CURRENT_REPEAT_PATTERNS` dipindah dari `scheduler.js` ke modul murni supaya urutan jadwal bisa diuji. Pola baru `financeInvoiceRecurringRun: '15 1 * * *'`, yaitu sesudah isolir (01.00) dan sebelum tagihan otomatis (01.30).
- **`jobs/scheduler.js`:** mendaftarkan job `financeInvoiceRecurringRun` harian 01.15 dengan retry idempoten.
- **`jobs/processors/financeInvoiceRecurringRun.js`** (baru), **`jobs/worker.js`:** processor yang memanggil backend.
- **`services/api.service.js`:** `triggerFinanceInvoiceRecurringRun` lewat `postLongRunning` (memolling hasil job latar).

#### Rincian per berkas — Frontend

- **`pages/finance/invoiceRecurring/index.jsx`** (baru): halaman Keuangan > Faktur Berulang berisi tabel jadwal dan tombol buat (`financeInvoice.create`).
- **`invoiceRecurring/schema/columns.jsx`** (baru): kolom ID, pelanggan, mitra, nama, total per bulan, bulan mulai, bulan berikutnya, status, filter "Menunggu pelunasan", dan aksi.
- **`invoiceRecurring/InvoiceRecurringDrawer.jsx`** (baru): form buat/ubah jadwal:
  - Pelanggan mitra, akun PPPoE opsional (pemilih akun hanya untuk `broadband.list`), nama, item, pajak, tanggal terbit, jumlah hari jatuh tempo, bulan mulai dan akhir.
  - Mode ubah memuat data dari endpoint detail, pelanggan tidak bisa diganti, dan `__v` dikirim (409 = dimuat ulang).
- **`invoiceRecurring/InvoiceRecurringEditDrawerCell.jsx`** (baru): adaptor drawer untuk `RowActions`.
- **`invoiceRecurring/RecurringPreview.jsx`** (baru): pratinjau dari server berisi daftar bulan, tanggal terbit, jatuh tempo, total, dan dampaknya ke tagihan otomatis.
- **`invoiceRecurring/detail.jsx`** (baru): drawer detail jadwal dengan aksi ubah, jeda, lanjutkan, dan hentikan (`financeInvoice.update` / `changeStatus`), plus tautan ke faktur yang sudah terbit (`financeInvoice.read`).
- **`invoiceRecurring/RecurringTimeline.jsx`** (baru): status tiap bulan, yaitu terbit (dengan status bayar faktur), tertunda karena tunggakan, dilewati beserta alasan, atau akan datang.
- **`invoiceRecurring/schema/invoiceRecurringSchema.js`** (baru): skema Yup form, memakai skema item/pajak faktur yang sama. Batas 24 bulan sama dengan backend.
- **`invoiceRecurring/utils.js`** (baru): logika murni, termasuk `buildRecurringPayload` (tanpa akun, `off_on_expired` selalu false), aksi yang diizinkan per status, key alasan dilewati/jeda, hitung bulan, `wibMonthKeyOf` (bulan tersimpan dibaca tanpa bergantung zona waktu browser), dan `endCutsDeferred` (peringatan bila bulan akhir baru memotong bulan yang sedang tertunda).
- **`pages/finance/invoices/InvoiceItemsField.jsx`:** prop baru `hideDeductions`. Bagian pengurang/fee disembunyikan untuk faktur berulang, yang tidak mendukung fee. Selisih baris besar karena blok yang ada dibungkus kondisi (indentasi), bukan logika baru.
- **`pages/finance/invoices/detail.jsx`:** badge "Dari Faktur Berulang #ID (bulan)" di drawer detail faktur.
- **`navigation/finance.js`, `router/finance/invoiceRecurring.jsx`** (baru), **`router/protected.jsx`:** menu dan route `/finance/invoice-recurring` (`financeInvoice.list`).
- **`components/shared/table/status.js`, `rows.jsx`:** opsi status jadwal dan sel `InvoiceRecurringStatusCell` dengan badge "Menunggu pelunasan".
- **i18n `id`/`en`:** 82 baris key baru (`nav.finance.invoiceRecurring`, `finance.invoiceRecurring.*`).

#### Rincian per berkas — Test

- **`backend/test/integration/financeInvoiceRecurring.service.test.js`** (baru, 22 test): validasi pelanggan mitra, akun, rentang, pratinjau, ubah, aksi status, dan `__v`.
- **`backend/test/integration/financeInvoiceRecurringRun.test.js`** (baru, 16 test): penerbitan, idempotensi, tunggakan ditunda lalu terbit setelah lunas, `already_billed`, jeda otomatis, dan error keuangan.
- **`backend/test/integration/financeInvoiceRecurring.controller.test.js`** (baru, 7 test): status code controller.
- **`backend/test/integration/financeAutoInvoice.catchUp.test.js`** (+29 baris): faktur berulang susulan tidak menahan tagihan otomatis.
- **`backend/test/unit/invoiceRecurringInput.test.js`** (baru, 9 test), **`invoiceRecurringSchedule.test.js`** (baru, 11 test), **`cronSettings.service.test.js`** (disesuaikan dengan job baru).
- **`cron-worker/test/repeatPatterns.test.js`** (baru, 2 test): job 01.15 berjalan sesudah isolir dan sebelum tagihan otomatis.
- **`frontend/.../invoiceRecurring/utils.test.js`** (baru): logika murni halaman.

**Hasil test (dijalankan pada isi commit `110f128e` di salinan terpisah, tanpa perubahan yang belum di-commit)**

| Test | Hasil |
|---|---|
| Backend: 7 berkas test faktur berulang, tagihan otomatis, dan cron settings | ✅ 98 lulus |
| Backend: `i18nKeyCoverage`, `privilegeDictionary` | ✅ 9 lulus |
| Frontend: `invoiceRecurring/utils.test.js` + `translations.coverage.test.js` | ✅ 17 lulus |
| Cron worker: `repeatPatterns.test.js` | ✅ 2 lulus |

### 🔁 Sebelum → Sesudah

| Sebelum | Sesudah |
|---|---|
| Faktur pelanggan mitra tanpa akun PPPoE dibuat manual setiap bulan | Admin membuat satu jadwal (bulan mulai sampai akhir, maks. 24 bulan) dan faktur terbit otomatis 01.15 WIB |
| Tidak ada cara menagih bulanan dengan item bebas | Item, pajak, nama (dengan `%month%`), tanggal terbit, dan jatuh tempo diatur per jadwal |
| — | Pelanggan yang menunggak: bulan berikutnya ditunda dan terbit otomatis setelah lunas |
| — | Akun PPPoE yang ditautkan tidak tertagih dobel oleh tagihan otomatis |

---

## 📢 Ringkasan Dampak Perubahan & Fungsionalitas Baru

| Issue | Judul | Dampak Utama |
| ----- | ----- | ------------ |
| #656 | Implementasi Jadwal Faktur Berulang untuk pelanggan mitra | Menu Faktur Berulang + job harian penerbit faktur pelanggan mitra |

### Kemampuan Baru Pengguna/Admin

- Membuat jadwal faktur bulanan untuk pelanggan mitra dengan pratinjau tanggal terbit, jatuh tempo, dan total sebelum disimpan.
- Menjeda, melanjutkan, atau menghentikan jadwal, serta mengubah bulan yang belum terbit.
- Melihat timeline per bulan (terbit, tertunda, dilewati, akan datang) dan membuka faktur yang sudah terbit.
- Mengenali faktur hasil jadwal lewat badge "Dari Faktur Berulang" di detail faktur.

### Bug Fix / Solusi Masalah

- Tidak ada perbaikan bug pada commit ini.

### Menu/Fitur Baru

- Keuangan > Faktur Berulang (`/finance/invoice-recurring`, hak akses `financeInvoice.list`).
- Job cron-worker `financeInvoiceRecurringRun` (setiap hari 01.15 WIB, bisa dimatikan dari pengaturan Cron Worker).

---

## 📖 Informasi & Tutorial Singkat Fitur Utama

- **Penjelasan Fitur**: Setiap jadwal menerbitkan satu faktur per bulan untuk satu pelanggan mitra. Job 01.15 WIB memeriksa jadwal aktif yang sudah waktunya. Bila pelanggan menunggak, bulan itu ditunda (bukan hilang) dan terbit otomatis setelah tunggakan lunas, bertanggal hari itu dengan jatuh tempo minimal 3 hari. Bila jadwal ditautkan ke akun PPPoE bertagihan otomatis, faktur berulang menggantikan tagihan otomatis bulan itu, sehingga tanggal terbitnya wajib tanggal 1.
- **Langkah Penggunaan (Tutorial)**:
  1. Buka Keuangan > Faktur Berulang, lalu klik tombol buat.
  2. Pilih pelanggan mitra (dan akun PPPoE bila ada), isi nama faktur (boleh memakai `%month%`), item, pajak, tanggal terbit, hari jatuh tempo, serta bulan mulai dan akhir.
  3. Periksa pratinjau bulan, tanggal terbit, jatuh tempo, dan peringatan tagihan otomatis, lalu simpan.
  4. Buka detail jadwal untuk melihat timeline per bulan, atau untuk menjeda, melanjutkan, menghentikan, dan mengubah jadwal.

---

### 📊 Ringkasan Hari Ini

| Issue | Commit | Status |
|---|---|---|---|---|
| #656 | `110f128e` (save) |

### ⚠️ Catatan

- Masih `save #656`. Perlu di-squash menjadi `resolve #656` sebelum PR.
- `issue-656` berbasis `03816237`, sedangkan master sudah memuat #657 dan #658 (`b59b8dd1`). Perlu rebase sebelum PR.
