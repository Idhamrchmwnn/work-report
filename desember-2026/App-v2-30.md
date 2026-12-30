# 📝 Daily Work Report - Idham (2026-12-30)

- Hari ini mengerjakan **#674** (Perbaikan bulan Faktur Berulang), lanjutan dari fitur Faktur Berulang (#656). Pekerjaannya selesai dalam satu commit `resolve #674` dan dibuka sebagai PR #675.
- Perubahan utama:
  - jadwal boleh dimulai dari bulan lampau, dan faktur bulan itu terbit bertanggal bulan aslinya;
  - pemilih bulan baru (`MonthPicker`) menggantikan dropdown bulan;
  - pratinjau dan detail jadwal kini menandai bulan yang akan dilewati beserta nomor faktur penyebabnya;
  - pemeriksaan "sudah ditagih" ikut memperhitungkan paket multi-bulan;
  - peringatan dampak faktur mundur (isolir dan tagihan otomatis yang tertahan).

---

## 📅 Laporan Harian - 30 Desember 2026

---

## 🌿 Branch: `issue-674` — Perbaikan bulan Faktur Berulang

### 📌 Informasi Issue

| Item | Isi |
|---|---|
| Issue | #674 — Perbaikan bulan Faktur Berulang (label enhancement) |
| Latar belakang | Sebelumnya bulan mulai jadwal tidak boleh sebelum bulan berjalan, sehingga tagihan bulan yang sudah lewat harus dibuat manual satu per satu. Pemeriksaan "sudah ditagih" juga hanya melihat faktur yang terbit di bulan yang sama, sehingga paket multi-bulan bisa tertagih ganda |
| Commit hari ini | `6b765010` `resolve #674` (15:15) |
| Basis | `1a3c270e` (`resolve #670`, master terbaru) |
| Total perubahan | 23 berkas, +1.615 / −294 |
| Pull Request | #675 `resolve #674`, OPEN, MERGEABLE (head `6b765010`) |
| Status push | `origin/issue-674` sinkron |

### 📅 Rincian Commit

#### [6b765010] - resolve #674 - 30 Des 2026 15:15 (23 berkas, +1.615 / −294)

#### Rincian per berkas — Backend

- **`backend/src/models/financeInvoiceRecurring.model.js`**
  - Field baru `backdate_before`: bulan berjalan saat bulan mulai lampau dipilih. Bulan sebelum nilai ini adalah bulan mundur. Kosong berarti jadwal tidak punya bulan mundur.
  - Entri `skipped[]` kini menyimpan `invoice_id`, yaitu nomor faktur lain yang sudah menagih bulan itu.
- **`backend/src/models/financeInvoice.model.js`**
  - Indeks baru `{ ref_auth: 1, date: -1 }`, supaya pemeriksaan "sudah ditagih" per akun tidak memindai seluruh koleksi faktur.
- **`backend/src/utils/invoiceRecurringSchedule.js`**
  - `isBackdatedMonth`: menentukan apakah sebuah bulan adalah bulan mundur.
  - `resolveBackdateBefore`: menghitung nilai `backdate_before` dari bulan mulai.
  - `scheduledDates`: tanggal terbit dan jatuh tempo persis menurut jadwal.
  - `plannedDates`: satu aturan tanggal untuk generator, pratinjau, dan detail. Bulan mendatang dan bulan mundur memakai tanggal terjadwal; bulan berjalan atau yang terlewat memakai tanggal hari itu.
  - `cycleStartMonth`: bulan pertama siklus paket multi-bulan, dihitung dari bulan aktivasi akun (sama dengan tagihan otomatis).
- **`backend/src/services/financeInvoiceRecurring.service.js`**
  - Validasi "bulan mulai tidak boleh lampau" (`startMonthPast`) dihapus.
  - `findOtherBillingInvoice` menggantikan pemeriksaan lama dan mengembalikan nomor faktur penyebab. Selain faktur yang terbit di bulan yang sama, ia juga mengenali paket multi-bulan dari bulan sebelumnya: faktur yang periodenya (`billing_period_*`) memuat seluruh bulan itu, atau tagihan paket tanpa periode di siklus yang sama.
  - Pratinjau (buat dan ubah) memakai `buildPreviewMonths`. Tiap bulan membawa `backdated`, `skip_reason`, dan `skip_invoice_id`. Bulan dengan periode keuangan tertutup ditandai `PERIOD_LOCKED`.
  - `billable_months` dan `grand_total` kini hanya menghitung bulan yang benar-benar akan ditagih.
  - `findBackdatedImpact` menghitung dampak faktur mundur yang langsung menunggak:
    - `isolation`: akun tertaut akan terisolir, mengikuti `auto_disable` dan ambang akun yang sama dengan `runInvoiceFreeze`;
    - `held_accounts`: jumlah akun mitra yang tagihan otomatisnya dilewati selama faktur itu belum lunas.
  - Buat jadwal menyimpan `backdate_before`. Ubah bulan mulai memasang ulang atau membuangnya.
  - Detail jadwal:
    - tanggal rencana memakai `plannedDates`;
    - bulan mendatang dan bulan tertunda yang sudah ditagih faktur lain ditandai "akan dilewati";
    - `backdate_before` tidak ikut dikirim ke UI.
  - Pratinjau ubah dan buat kini dibungkus `try-catch`, jadi galat database dicatat ke log dan tidak bocor ke pengguna.
- **`backend/src/services/financeInvoiceRecurringRun.service.js`**
  - Logika satu bulan dipindah ke `processMonth`.
  - Semua bulan mundur terbit dalam SATU jalan job, dengan tanggal terbit dan jatuh tempo aslinya, dan tidak ditahan tunggakan. Bulan biasa tetap satu per jalan.
  - Jadwal dibaca ulang tiap bulan, jadi ubahan admin di tengah proses langsung berlaku untuk bulan sisanya.
  - `isStillDue` kini juga mensyaratkan `__v`, sehingga isi lama jadwal (harga, item) tidak pernah diterbitkan setelah admin mengubahnya.
  - Bulan yang dilewati karena sudah ditagih mencatat nomor faktur penyebab.
  - "Terbitkan sekarang" pada bulan mundur memakai tanggal asli dan tidak ditolak karena tunggakan.
- **`backend/src/services/invoiceFreeze.service.js`**
  - `countOverdueForAuth` di-export untuk perhitungan dampak isolir.
- **`backend/src/routes/financeInvoiceRecurring.route.js`**
  - Swagger: `start_month` boleh bulan lampau; respons pratinjau dan detail mendokumentasikan `backdated`, `skip_reason`, `skip_invoice_id`, `billable_months`, dan `backdated_impact`.
- **`backend/src/locales/{id,en}/translation.json`**
  - Key `finance.invoiceRecurring.startMonthPast` dihapus karena tidak dipakai lagi.
- **`AGENTS.md`**
  - Aturan §2.A.46 diperbarui: bulan mundur, `backdate_before`, cakupan paket multi-bulan, `plannedDates`, dan `backdated_impact`.

#### Rincian per berkas — Frontend

- **`frontend/src/components/shared/form/MonthPicker.jsx`** (baru)
  - Pemilih bulan reusable berbasis Popover Headless UI: kisi 12 bulan dengan navigasi tahun, nilai `YYYY-MM`, batas `min`/`max`, serta penanda bulan terpilih dan bulan berjalan.
- **`frontend/src/components/shared/form/monthPickerGrid.js`** (baru)
  - Logika murni pemilih bulan: `yearOfMonth`, `buildYearMonths`, `isYearSelectable`. Rentang tahun 2000–2099, sama dengan batas backend.
- **`frontend/src/app/pages/finance/invoiceRecurring/InvoiceRecurringDrawer.jsx`**
  - Dropdown bulan mulai/akhir diganti `MonthPicker`. Bulan mulai bebas dipilih, termasuk bulan lampau.
  - Bulan akhir dibatasi maksimal 24 bulan dari bulan mulai. Bulan akhir disesuaikan otomatis hanya bila rentangnya menjadi tidak sah.
- **`frontend/src/app/pages/finance/invoiceRecurring/RecurringMonthCards.jsx`**
  - Badge "Tanggal mundur" untuk bulan mundur.
  - Badge "Akan dilewati" untuk bulan yang akan dilewati.
  - Teks "Sudah ditagih pada faktur …" dan tombol untuk membuka faktur penyebabnya.
- **`frontend/src/app/pages/finance/invoiceRecurring/RecurringPreview.jsx`**
  - Total memakai `billable_months`.
  - Kotak peringatan bulan mundur menampilkan:
    - jumlah faktur bulan lampau yang akan terbit;
    - peringatan bila jatuh temponya sudah lewat;
    - peringatan isolir;
    - jumlah akun yang tagihan otomatisnya tertahan;
    - peringatan bila jadwal tidak ditautkan ke akun.
- **`frontend/src/app/pages/finance/invoiceRecurring/utils.js`**
  - Fungsi baru `maxEndMonth`, `clampEndMonth`, `summarizeBackdated`, dan warna status `willSkip`.
- **`frontend/src/i18n/locales/{id,en}/translations.json`**
  - Key baru: `backdatedBadge`, `backdatedNotice`, `backdatedOverdue`, `backdatedIsolation`, `backdatedHeldAuto`, `backdatedUnlinked`, `timelineState.willSkip`, dan `billedByInvoice`.
  - Teks `skipReason.already_billed` dirapikan.

#### Rincian per berkas — Test

- **`backend/test/integration/financeInvoiceRecurring.service.test.js`** (+306 baris). Test baru:
  - bulan lampau boleh dipilih dan ditandai mundur;
  - penanda `backdate_before` ikut berubah saat bulan mulai diganti;
  - pratinjau memakai tanggal asli dan tidak menghitung bulan tutup buku atau yang sudah ditagih;
  - dampak isolir dan tagihan otomatis yang tertahan;
  - galat database tidak bocor;
  - detail tidak mengirim `backdate_before`;
  - bulan berjalan dan bulan depan yang tercakup paket ditandai beserta nomor fakturnya.
- **`backend/test/integration/financeInvoiceRecurringRun.test.js`** (+233 baris). Kelompok test baru "bulan mundur":
  - semua bulan lampau terbit sekali jalan walau pelanggan menunggak;
  - bulan akhir lampau membuat jadwal langsung selesai;
  - bulan tutup buku dilewati;
  - jadwal lama tanpa penanda tetap satu bulan per jalan;
  - "Terbitkan sekarang" memakai tanggal asli;
  - paket multi-bulan, dengan dan tanpa periode;
  - perubahan harga di tengah proses berlaku untuk bulan sisanya.
- **`frontend/.../RecurringMonthCards.test.jsx`**: nomor faktur penyebab tampil pada bulan yang dilewati.
- **`frontend/.../utils.test.js`**: `clampEndMonth` dan `summarizeBackdated`.
- **`frontend/src/components/shared/form/monthPickerGrid.test.js`** (baru): penanda bulan, batas, navigasi tahun, dan input tidak sah.

### 🧪 Hasil Test

Dijalankan pada commit `6b765010`.

| Pengujian | Hasil |
|---|---|
| Backend vitest, 10 berkas (Faktur Berulang service/run/extras/controller, susulan tagihan otomatis, unit jadwal & input, `i18nKeyCoverage`) | ✅ 151 lulus |
| Frontend vitest (`invoiceRecurring/*`, `monthPickerGrid`, `translations.coverage`) | ✅ 55 lulus |
| ESLint backend & frontend (berkas yang diubah) | ✅ Bersih |

### 🔁 Sebelum → Sesudah

| Aspek | Sebelum | Sesudah |
|---|---|---|
| Bulan mulai jadwal | Hanya bulan berjalan atau sesudahnya | Boleh bulan lampau; fakturnya terbit bertanggal bulan aslinya |
| Pemilih bulan | Dropdown 24 bulan dari bulan berjalan | `MonthPicker` dengan kisi bulan dan navigasi tahun |
| Faktur bulan lampau | Dibuat manual satu per satu | Terbit sekaligus pada job harian berikutnya |
| Tunggakan pada bulan mundur | (tidak ada bulan mundur) | Tidak menahan; bulan berjalan dan sesudahnya tetap menunggu pelunasan |
| Pemeriksaan "sudah ditagih" | Hanya faktur yang terbit di bulan yang sama | Juga paket multi-bulan dari bulan sebelumnya |
| Bulan yang dilewati | Alasan saja | Alasan + nomor faktur penyebab yang bisa dibuka |
| Pratinjau | Semua bulan dihitung ke total | Bulan yang akan dilewati ditandai dan tidak dihitung |
| Dampak faktur mundur | Tidak terlihat | Peringatan isolir dan tagihan otomatis yang tertahan |
| Ubahan admin saat job berjalan | Isi lama bisa ikut terbit | Dicegah lewat syarat `__v` dan pembacaan ulang per bulan |

---

## 📢 Ringkasan Dampak Perubahan & Fungsionalitas Baru

- Admin bisa menagihkan bulan-bulan yang terlewat lewat satu jadwal tanpa membuat faktur manual, dan laporan keuangan tetap mencatat faktur itu di bulan aslinya.
- Risiko tagihan ganda berkurang karena paket multi-bulan kini dikenali.

### Kemampuan Baru Pengguna/Admin

- Memilih bulan mulai/akhir yang sudah lewat saat membuat atau mengubah jadwal.
- Melihat bulan mana yang terbit bertanggal mundur dan mana yang akan dilewati, sebelum menyimpan.
- Membuka faktur yang menyebabkan sebuah bulan dilewati langsung dari kartu bulan.
- Melihat peringatan bila faktur mundur akan langsung menunggak, mengisolir akun, atau menahan tagihan otomatis.

### Bug Fix / Solusi Masalah

- Paket multi-bulan yang sudah menagih beberapa bulan ke depan tidak lagi ditagih ulang oleh Faktur Berulang.
- Total pratinjau tidak lagi menghitung bulan yang sebenarnya akan dilewati.
- Harga atau item yang diubah admin saat job sedang berjalan tidak lagi terbit dengan nilai lama.
- Galat database pada pratinjau tidak lagi tampil mentah ke pengguna.

### Menu/Fitur Baru

- Komponen `MonthPicker` (pemilih bulan) di `components/shared/form`, dapat dipakai halaman lain.

---

## 📖 Informasi & Tutorial Singkat Fitur Utama

**Menagihkan bulan yang sudah lewat lewat Faktur Berulang**

1. Buka **Keuangan > Faktur Berulang**, lalu buat jadwal baru.
2. Pilih bulan mulai yang sudah lewat lewat pemilih bulan (gunakan panah tahun bila perlu).
3. Periksa pratinjau:
   - bulan berbadge **"Tanggal mundur"** terbit bertanggal bulan aslinya;
   - bulan berbadge **"Akan dilewati"** tidak ditagih, dan nomor faktur penyebabnya bisa dibuka;
   - baca kotak peringatan kuning tentang jatuh tempo yang sudah lewat, isolir, dan tagihan otomatis.
4. Simpan. Semua faktur bulan lampau terbit sekaligus pada proses harian berikutnya (01.15 WIB), atau langsung lewat tombol **Terbitkan sekarang**.

---

### 📊 Ringkasan Hari Ini

| Item | Jumlah |
|---|---|
| Issue dikerjakan | 1 (#674) |
| Commit | 1 (`resolve #674`) |
| Berkas diubah | 23 (+1.615 / −294) |
| Pull Request | #675 (OPEN, MERGEABLE) |
| Test lulus | 206 (backend 151, frontend 55) |

### ⚠️ Catatan

- Jadwal lama (tanpa `backdate_before`) tidak berubah perilakunya: bulan yang terlewat karena ditunda atau dijeda tetap terbit satu per jalan bertanggal hari itu.
- Jadwal tanpa akun layanan tidak bisa diperiksa tagihan gandanya. Admin perlu memastikan bulan lampau itu belum pernah ditagih, dan UI menampilkan peringatan untuk ini.
- Indeks baru `{ ref_auth: 1, date: -1 }` pada koleksi faktur dibangun otomatis oleh Mongoose saat backend start.
