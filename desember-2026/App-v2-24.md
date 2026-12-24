# 📝 Daily Work Report - Idham (2026-12-24)

- Hari ini melanjutkan dan menuntaskan **#656** (Faktur Berulang untuk pelanggan mitra). Ada dua commit lanjutan (`save #656`) dan satu commit `resolve #656` yang sudah di-rebase ke master dan dibuka sebagai PR #661.
- Fitur tambahan hari ini mencakup:
  - mode jatuh tempo akhir bulan;
  - kartu faktur per bulan beserta pratinjau dokumen faktur;
  - kartu ringkasan di atas tabel;
  - riwayat perubahan jadwal;
  - tombol "Terbitkan sekarang" dan "Salin jadwal";
  - tab Faktur Berulang di detail pelanggan mitra;
  - notifikasi web hasil job.

---

## 📅 Laporan Harian - 24 Desember 2026

---

## 🌿 Branch: `issue-656` — Implementasi Jadwal Faktur Berulang untuk pelanggan mitra

### 📌 Informasi Issue

| Item | Isi |
|---|---|
| Issue | #656 — Implementasi Jadwal Faktur Berulang untuk pelanggan mitra |
| Status issue | OPEN |
| Latar belakang | Lanjutan dari 23 Des. Jadwal faktur berulang sudah jalan, lalu dilengkapi agar admin bisa memantau, mengoreksi, dan menagih lebih awal tanpa menunggu job harian |
| Commit hari ini | `d5cb659e` `save #656` (11:53), `92d9e57a` `save #656` (14:48), `8264c2cd` `resolve #656` (15:34) |
| Basis akhir | `b59b8dd1` (master terbaru, #657). Rebase sudah dilakukan |
| Total #656 (hasil squash) | 64 berkas, +8.529 / −148 |
| Pull Request | #661 `resolve #656`, OPEN, mergeable |
| Status push | `origin/issue-656` sinkron. Salinan sebelum squash disimpan di `backup/issue-656-before-squash` |
| Spec | `docs/superpowers/specs/2026-12-23-recurring-invoice-design.md` |

### 📅 Rincian Commit

#### [d5cb659e] - save #656 - 24 Des 2026 11:53 (26 berkas, +1.118 / −210)

Isinya: mode jatuh tempo, kartu per bulan, dan pratinjau faktur.

#### Rincian per berkas — Backend

- **`utils/invoiceRecurringSchedule.js`**
  - Menambah `DUE_MODES` (`end_of_month` / `days`), `DEFAULT_DUE_MODE` (`end_of_month`), dan `normalizeDueMode`. Jadwal lama tanpa field `due_mode` tetap dibaca `days`, supaya jatuh temponya tidak bergeser diam-diam.
  - Menambah `endOfMonthDate` (hari terakhir bulan, zona WIB) dan `scheduledDueDate` (jatuh tempo sesuai jadwal).
  - `resolveDueDate` kini memakai mode tersebut, dengan batas minimal hari ini + 3 hari.
- **`models/financeInvoiceRecurring.model.js`**
  - Field `due_mode` ditambahkan tanpa default (alasannya sama dengan di atas).
  - Nomor jadwal kini mulai dari `3300000` (tujuh digit seperti nomor faktur, tetapi rentangnya berbeda agar tidak tertukar).
- **`utils/invoiceRecurringInput.js`:** `due_mode` diterima hanya bila nilainya `end_of_month` atau `days`. Nilai lain ditolak 400.
- **`services/financeInvoiceRecurring.service.js`**
  - Jadwal baru tanpa `due_mode` otomatis memakai akhir bulan (`withDefaultDueMode`).
  - Validasi, pratinjau, buat, dan ubah memakai `scheduledDueDate`.
  - Detail jadwal kini mengirim `plan` (nama, tanggal terbit, jatuh tempo) untuk setiap bulan yang belum terbit. Bulan yang sudah lewat atau tertunda dihitung dengan aturan generator (terbit hari ini). Bulan mendatang memakai tanggal terjadwal.
  - Populate pelanggan ditambah `address`/`npwp` untuk keperluan dokumen pratinjau, dan faktur yang sudah terbit kini membawa `name`.
- **`services/financeInvoiceRecurringRun.service.js`:** generator meneruskan `dueMode` saat menghitung jatuh tempo.
- **`routes/financeInvoiceRecurring.route.js`:** dokumentasi Swagger untuk `due_mode`/`due_days` dan `plan` pada timeline. Contoh nama faktur diganti menjadi "Periode %month%".

#### Rincian per berkas — Frontend

- **`invoiceRecurring/RecurringMonthCards.jsx`** (baru)
  - Kartu per bulan menggantikan `RecurringTimeline.jsx` (dihapus).
  - Bulan yang sudah terbit tampil kontras: status bayar, nomor faktur, dan tombol "Lihat faktur".
  - Bulan yang belum terbit tampil abu-abu bergaris putus-putus: nama rencana, tanggal terbit dan jatuh tempo, total, serta tombol "Pratinjau".
  - Bulan tertunda dan bulan yang dilewati diberi keterangan.
- **`invoiceRecurring/RecurringInvoicePreviewModal.jsx`** (baru): modal pratinjau dokumen faktur untuk bulan yang belum terbit. Dokumen dibuat grayscale dan berlabel "Pratinjau" agar tidak disangka faktur sungguhan.
- **`invoices/InvoiceDocument.jsx`:** prop baru `previewLabel` untuk menampilkan label pratinjau pada dokumen.
- **`invoiceRecurring/InvoiceRecurringDrawer.jsx`**
  - Pilihan "Jatuh Tempo" (Akhir bulan / Jumlah hari setelah terbit). Kolom jumlah hari hanya muncul pada mode hari.
  - Pratinjau di form ikut menampilkan nama penerima.
- **`invoiceRecurring/RecurringPreview.jsx`:** pratinjau di form memakai kartu per bulan.
- **`invoiceRecurring/detail.jsx`**
  - Menambah kotak "Bulan berikutnya", baris jatuh tempo sesuai mode, dan jumlah bulan yang sudah terbit.
  - Bulan yang sudah terbit membuka drawer detail faktur; bulan yang belum terbit membuka modal pratinjau.
- **`invoiceRecurring/utils.js`:** menambah `DUE_MODES`, `dueModeOf`, `describeDue`, `customerNameOf`, `isReleased`, `monthCardOf` (total rencana dihitung dengan rumus yang sama dengan faktur), dan `buildPlannedInvoice`.
- **`schema/invoiceRecurringSchema.js`:** `due_mode` wajib diisi, dan `due_days` hanya divalidasi pada mode hari.
- **`schema/columns.jsx`:** kolom Status dipindah ke depan kolom Nama.
- **`index.jsx`:** teks petunjuk halaman dihapus.
- **i18n `id`/`en`:**
  - Key baru: mode jatuh tempo, kartu bulan, dan pratinjau.
  - Key `invoiceStatus` yang tidak terpakai dihapus.
  - Contoh nama faktur diganti menjadi "Periode %month%".

#### [92d9e57a] - save #656 - 24 Des 2026 14:48 (29 berkas, +2.088 / −98)

Isinya: ringkasan, riwayat, terbitkan sekarang, salin jadwal, tab pelanggan, dan notifikasi.

#### Rincian per berkas — Backend

- **`models/financeInvoiceRecurring.model.js`:** sub-dokumen `history[]` (append-only, maks. `HISTORY_LIMIT` 100 entri).
  - Field per entri: `action` (`create`/`update`/`pause`/`resume`/`stop`/`auto_pause`/`issue_now`), `at`, `by`, `fields`, `reason`, `month`.
  - Yang disimpan hanya NAMA field yang berubah, bukan nilainya.
- **`services/financeInvoiceRecurring.service.js`**
  - `historyPush` menulis riwayat di update yang SAMA dengan perubahannya.
  - `changedFields`/`comparable` memastikan simpanan tanpa perubahan tidak tercatat.
  - `updateRecurringInvoice` ditulis ulang lewat `prepareUpdate`, dipakai bersama pratinjau mode ubah (`previewRecurringInvoiceUpdate`).
  - Fungsi baru `findRecurringInvoiceSummary`: jumlah jadwal aktif, dijeda, tertunda, dan segera berakhir, serta total tagihan per bulan.
  - Fungsi baru `findRecurringInvoicesOfCustomer`: daftar jadwal satu pelanggan.
  - Kolom turunan `ending_soon` dan `is_deferred` bisa difilter di tabel.
- **`services/financeInvoiceRecurringRun.service.js`**
  - `buildInvoicePayload` dipakai bersama oleh generator dan "Terbitkan sekarang".
  - `isStillDue` memeriksa ulang status, bulan, dan bulan akhir tepat sebelum faktur terbit.
  - `pause` mencatat riwayat `auto_pause` dan hanya menghitung jadwal yang benar-benar berubah, agar job yang diulang tidak mengirim notifikasi ganda.
  - Fungsi baru `issueRecurringInvoiceNow`: hanya untuk bulan yang sudah tiba. Pelanggan menunggak ditolak 422, akun yang sudah ditagih 409, dan pelanggan yang bukan lagi pelanggan mitra 422.
- **`services/financeInvoiceRecurringNotice.service.js`** (baru): notifikasi web untuk jadwal yang dijeda otomatis atau berakhir. Satu notifikasi per jenis per eksekusi job, isinya hanya jumlah.
- **`controllers/internal.controller.js`:** endpoint cron `invoice-recurring-run` memanggil notifikasi setelah generator selesai (best-effort).
- **`controllers/financeInvoiceRecurring.controller.js` + `routes/financeInvoiceRecurring.route.js`:** empat endpoint baru dengan Swagger, memakai key privilege yang sudah ada:

  | Endpoint | Privilege |
  |---|---|
  | `GET /finance/invoice-recurring/summary` | `financeInvoice.list` |
  | `GET /finance/invoice-recurring/customer/:customer_id` | `financeInvoice.list` |
  | `POST /finance/invoice-recurring/preview/:recurring_invoice_id` | `financeInvoice.update` |
  | `POST /finance/invoice-recurring/issue-now/:recurring_invoice_id` | `financeInvoice.create` |

- **`config/privilegeDictionary.json`:** `apiEndpoints` diperbarui dengan empat endpoint di atas.
- **locales `id`/`en`:** teks notifikasi dan pesan penolakan "Terbitkan sekarang".

#### Rincian per berkas — Frontend

- **`invoiceRecurring/RecurringSummaryCards.jsx`** (baru): kartu Aktif, Menunggu pelunasan, Dijeda, Segera berakhir, dan Tagihan per bulan. Kartu jumlah bisa ditekan untuk menyaring tabel.
- **`invoiceRecurring/RecurringHistory.jsx`** (baru): daftar riwayat perubahan jadwal (siapa, kapan, field apa, alasan jeda).
- **`invoiceRecurring/CustomerRecurringInvoicesTab.jsx`** (baru) + **`users/customer/profile.jsx`:** tab "Faktur Berulang" di detail pelanggan mitra, beserta tombol buat jadwal yang pelanggannya sudah terisi.
- **`invoiceRecurring/detail.jsx`**
  - Tombol "Terbitkan sekarang" dengan konfirmasi (`financeInvoice.create`).
  - Tombol "Salin" untuk membuat jadwal baru dari jadwal ini.
  - Bagian riwayat.
- **`invoiceRecurring/InvoiceRecurringDrawer.jsx`:** mode salin (`copyFrom`) dan pratinjau mode ubah lewat endpoint `preview/:id`.
- **`invoiceRecurring/index.jsx`:** kartu ringkasan dan filter dari `?status=` (tautan notifikasi).
- **`schema/columns.jsx` + `components/shared/table/rows.jsx`:** kolom "Segera berakhir" beserta cell wrapper-nya.
- **`invoiceRecurring/utils.js`:** menambah `isEndingSoon` (aturannya sama dengan backend), `canIssueNow`, `buildCopyDefaults`, `summaryCardFilters`, `statusFiltersFromSearch`, dan `historyEntryMeta`.
- **i18n `id`/`en`:** 58 key baru untuk ringkasan, riwayat, salin, dan terbitkan sekarang.

#### [8264c2cd] - resolve #656 - 24 Des 2026 15:34

Squash ketiga commit `save #656`, rebase ke `b59b8dd1`, lalu PR #661 dibuka. Selain squash, commit ini membawa perbaikan berikut.

#### Rincian per berkas — Backend

- **`services/financeAutoInvoiceSelection.service.js`**
  - Satu klausa `notEarlierRecurringMonth` kini dipakai di `hasUnlinkedInvoice`, `hasInvoiceInRange`, dan `hasInvoiceOverlappingPeriod`.
  - Akibatnya, faktur berulang susulan untuk bulan lalu tidak membuat bulan berjalan dianggap sudah ditagih. Sebelumnya, paket bulan berjalan tidak tertagih siapa pun bila bulan tertunda itu bulan terakhir jadwal.
- **`services/financeInvoiceRecurringRun.service.js`**
  - `advance` mensyaratkan `end_month` yang dibaca. Bila admin memperpanjang rentang di tengah penerbitan, status selesai dihitung ulang sekali dari data terbaru, jadi tidak tertimpa `ended`.
  - Hasil "Terbitkan sekarang" membawa `status` faktur.
- **`services/financeInvoiceRecurring.service.js`**
  - Perbandingan riwayat memakai nilai bawaan item (`discount` 0, `category` `general`) dan mode hari untuk jadwal lama, supaya simpanan tanpa perubahan tidak tercatat.
  - Admin pada riwayat dimuat termasuk yang di-soft-delete. Admin yang sudah tidak ada ditandai `by_unknown` agar tidak terbaca sebagai "Sistem".
- **`controllers/financeInvoiceRecurring.controller.js`**
  - Respons buat/ubah/ubah status dipersempit menjadi `recurring_invoice_id`, `status`, `next_month`, dan `__v` (`toWriteResponse`), sehingga id admin, item, dan `pid` tidak ikut terkirim.
  - Kode pelanggan pada path maks. 64 karakter.
- **`utils/invoiceRecurringInput.js`:** `MAX_CODE_LENGTH` 64 untuk `customer_id` dari body.
- **`routes/financeInvoiceRecurring.route.js`:**
  - Skema `FinanceInvoiceRecurringWriteResult`.
  - Batas 64 karakter.
  - Penjelasan kode 400/422 yang lebih rinci (`PERIOD_LOCKED`, akun bukan milik pelanggan).
- **`AGENTS.md`:** §2.A.46 dilengkapi dengan aturan di atas (`notEarlierRecurringMonth`, syarat `end_month`, `toWriteResponse`, `by_unknown`). Daftar endpoint cron job latar di §2.C.6 ditambah `invoice-recurring-run`.

#### Rincian per berkas — Frontend

- **`invoiceRecurring/index.jsx`**
  - Filter dari kartu ringkasan dan dari notifikasi kini dipasang lewat instance tabel (`mergeCardFilters`), sehingga filter lain yang sedang dipakai admin tetap ada. Sebelumnya tabel di-remount dan filter lain hilang.
  - Sorotan kartu padam saat filternya dihapus dari tabel (`isCardFilterActive`).
- **`invoiceRecurring/detail.jsx` + `utils.js` (`issueNowToast`):** bila faktur bulan itu sudah ada tetapi dibatalkan, yang tampil peringatan, bukan pesan sukses.
- **`invoiceRecurring/RecurringHistory.jsx` + `utils.js` (`historyActorOf`):** label "Admin tidak dikenal" untuk admin yang datanya sudah hilang.
- **`invoiceRecurring/CustomerRecurringInvoicesTab.jsx` + `users/customer/profile.jsx`:** tombol buat disembunyikan untuk pelanggan yang sudah dihapus (`readOnly`).
- **`invoiceRecurring/utils.js`:** fungsi `monthDateOf` yang tidak terpakai dihapus.
- **i18n `id`/`en`:**
  - Key baru `issueNowCanceled` dan `history.unknownAdmin`.
  - Teks notifikasi jadwal berakhir diperjelas.

#### Rincian per berkas — Test

- **`test/unit/invoiceRecurringSchedule.test.js`, `invoiceRecurringInput.test.js`:** mode jatuh tempo, akhir bulan WIB, dan validasi `due_mode` serta batas kode pelanggan.
- **`test/integration/financeInvoiceRecurring.service.test.js`, `financeInvoiceRecurringRun.test.js`:** jatuh tempo akhir bulan, `plan` per bulan, dan jadwal lama tanpa `due_mode`.
- **`test/integration/financeInvoiceRecurring.extras.test.js`** (baru): ringkasan, `ending_soon`/`is_deferred`, riwayat, pratinjau mode ubah, terbitkan sekarang beserta penolakannya, notifikasi, perpanjangan rentang di tengah penerbitan, susulan bulan terakhir, dan admin terhapus pada riwayat.
- **`test/integration/financeInvoiceRecurring.controller.test.js`:** respons tulis minimal dan batas panjang kode pelanggan.
- **`test/unit/financeNotificationI18n.test.js`:** key notifikasi baru terdaftar di backend dan frontend.
- **Frontend `RecurringMonthCards.test.jsx`** (baru) dan **`utils.test.js`:** kartu bulan, gabungan filter kartu, toast terbitkan sekarang, dan pelaku riwayat.

### 🧪 Hasil Test

Test dijalankan pada `8264c2cd` di worktree sementara.

| Test | Hasil |
|---|---|
| Backend: 9 berkas test faktur berulang, tagihan otomatis, cron settings, dan notifikasi | ✅ lulus |
| Backend: `i18nKeyCoverage` | ✅ lulus |
| Backend: `privilegeDictionary` | ⚠️ 1 gagal (`broadband.list`). Sudah gagal di master `b59b8dd1`, bukan dari #656 |
| Backend total (11 berkas) | 171 lulus, 1 gagal (di atas) |
| Frontend: `invoiceRecurring/*` + `translations.coverage.test.js` | ✅ 44 lulus |
| Frontend: ESLint berkas faktur berulang, `InvoiceDocument`, `profile`, `rows` | ✅ bersih |
| Cron worker: `repeatPatterns.test.js` | ✅ 2 lulus |

### 🔁 Sebelum → Sesudah

| Sebelum | Sesudah |
|---|---|
| Jatuh tempo hanya "N hari setelah terbit" | Bisa "Akhir bulan" (bawaan jadwal baru). Jadwal lama tetap N hari |
| Detail jadwal berupa timeline teks | Kartu per bulan: yang terbit berwarna, yang belum terbit abu-abu dan bisa dipratinjau sebagai dokumen faktur |
| Tidak ada gambaran keseluruhan jadwal | Kartu ringkasan (aktif, menunggu pelunasan, dijeda, segera berakhir, tagihan per bulan) yang bisa menyaring tabel |
| Faktur hanya terbit lewat job 01.15 WIB | Tombol "Terbitkan sekarang" untuk bulan yang sudah tiba |
| Jadwal baru selalu diisi dari nol | Tombol "Salin" dari jadwal yang ada |
| Tidak diketahui siapa mengubah jadwal | Riwayat perubahan (admin/sistem, waktu, field yang berubah) |
| Jadwal pelanggan hanya terlihat di menu Keuangan | Tab Faktur Berulang di detail pelanggan mitra |
| Jadwal dijeda otomatis atau berakhir tanpa kabar | Notifikasi web berisi jumlah jadwal, dengan tautan ke daftar yang sudah tersaring |
| Faktur susulan bulan terakhir membuat paket bulan berjalan tidak tertagih | Faktur susulan tidak dihitung sebagai tagihan bulan berjalan |

---

## 📢 Ringkasan Dampak Perubahan & Fungsionalitas Baru

| Issue | Judul | Dampak Utama |
| ----- | ----- | ------------ |
| #656 | Implementasi Jadwal Faktur Berulang untuk pelanggan mitra | Faktur Berulang lengkap: pemantauan, koreksi, penerbitan manual, notifikasi; PR #661 dibuka |

### Kemampuan Baru Pengguna/Admin

- Memilih jatuh tempo akhir bulan atau N hari setelah terbit.
- Melihat dan mempratinjau dokumen faktur setiap bulan yang belum terbit.
- Menyaring tabel lewat kartu ringkasan tanpa kehilangan filter lain.
- Menerbitkan faktur bulan berjalan lebih awal, dan menyalin jadwal untuk perpanjangan.
- Melihat riwayat perubahan jadwal.
- Membuat dan melihat jadwal langsung dari detail pelanggan mitra.

### Bug Fix / Solusi Masalah

- Faktur susulan untuk bulan terakhir jadwal tidak lagi membuat tagihan otomatis bulan berjalan terlewat.
- Perpanjangan rentang jadwal saat generator sedang menerbitkan tidak lagi tertimpa status `ended`.
- Simpan tanpa perubahan pada jadwal lama tidak lagi tercatat di riwayat.
- Respons aksi tulis tidak lagi membawa data yang tidak perlu (id admin, item, `pid`).

### Menu/Fitur Baru

- Kartu ringkasan, riwayat, "Terbitkan sekarang", dan "Salin" di Keuangan > Faktur Berulang.
- Tab "Faktur Berulang" di detail pelanggan mitra.
- Notifikasi web "Faktur berulang dijeda otomatis" dan "Faktur berulang berakhir".

---

## 📖 Informasi & Tutorial Singkat Fitur Utama

- **Penjelasan Fitur:** Detail jadwal menampilkan satu kartu per bulan.
  - Bulan yang sudah terbit dapat dibuka sebagai faktur.
  - Bulan yang belum terbit dapat dipratinjau sebagai dokumen abu-abu berlabel "Pratinjau". Nomor faktur dan link pembayaran baru ada saat terbit.
  - "Terbitkan sekarang" memakai aturan yang sama dengan job. Kondisi yang biasanya ditunda atau dilewati job (pelanggan menunggak, akun sudah ditagih) ditolak dengan pesan, bukan dipaksakan.
- **Langkah Penggunaan (Tutorial):**
  1. Buka Keuangan > Faktur Berulang. Tekan kartu ringkasan (mis. "Segera berakhir") untuk menyaring tabel.
  2. Buka detail jadwal untuk melihat kartu per bulan. Tekan "Pratinjau" pada bulan yang belum terbit untuk melihat dokumennya.
  3. Untuk menagih bulan berjalan lebih awal, tekan "Terbitkan sekarang" lalu konfirmasi.
  4. Untuk memperpanjang jadwal yang berakhir, tekan "Salin", sesuaikan rentang bulan, lalu simpan.
  5. Dari detail pelanggan mitra, buka tab "Faktur Berulang" untuk melihat atau membuat jadwal pelanggan itu.

---

### 📊 Ringkasan Hari Ini

| Issue | Commit | Status |
|---|---|---|
| #656 | `d5cb659e` (save), `92d9e57a` (save), `8264c2cd` (resolve) | Di-squash dan di-rebase ke master, PR #661 OPEN |

### ⚠️ Catatan

- PR #661 menunggu review dan merge.
- Test `privilegeDictionary` (`broadband.list` di `apiEndpoints`) sudah gagal di master sebelum #656. Perlu `npm run gd` di luar issue ini.
