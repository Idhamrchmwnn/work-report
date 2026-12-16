# 📝 Daily Work Report - Idham (2026-12-16)

Hari ini ada dua issue, masing-masing di branch sendiri. Keduanya berbasis `master` terbaru (`c9aad67a`, resolve #629) dan sudah di-push ke origin.

---

## 🌿 Branch: `issue-632`

### 📌 Informasi Issue

- **Issue:** #632 — *Reactivated tagihan yang dibatalkan gagal*
- **Commit:** `0d20381f` — `resolve #632` (dibuat 15:34, di-amend 16:51)
- **Perubahan:** 8 berkas, +365 / −31
- **Masalah:** tombol "Aktifkan Ulang" pada faktur yang dibatalkan gagal (500). UI memanggil `PATCH /finance/invoice/:invoice_id/reactivate` **tanpa body**. Express v5 lalu memberi `req.body` bernilai `undefined`, dan controller membaca `req.body.reason` sehingga melempar TypeError. Saat menelusuri jalur ini ditemukan juga tiga celah lain di `reactivateInvoice`, dan ketiganya ikut diperbaiki.

### 📅 Rincian Commit

| Waktu | Commit | Keterangan |
|---|---|---|
| 15:34 (amend 16:51) | `0d20381f` resolve #632 | Perbaikan reaktivasi faktur + pengamanan periode tertutup + test |

#### Rincian per berkas — Backend

- **`backend/src/utils/invoiceReasonInput.js`** (baru)
  - `readInvoiceReason(body)` dan konstanta `INVOICE_REASON_MAX_LENGTH` (500).
  - Ini satu aturan alasan opsional untuk web dan Partner API:
    - tidak dikirim = sah;
    - selain string ≤ 500 karakter = tidak sah;
    - hasilnya di-trim.
  - Aman untuk `body` yang `undefined`. Objek seperti `{ "$gt": "" }` ditolak. Sebelumnya nilai seperti itu membuat entri riwayat hilang diam-diam dan memicu alert Telegram.
- **`backend/src/controllers/financeInvoice.controller.js`**
  - `financeInvoiceReactivate` memakai `readInvoiceReason`: alasan tidak sah dijawab 400 `global.invalidData`.
  - Request tanpa body sekarang berhasil.
- **`backend/src/controllers/partnerApiInvoice.controller.js`**
  - `readReason` lokal (dan `REASON_MAX_LENGTH`) diganti `readInvoiceReason`, supaya aturan Partner API dan web tidak bisa berbeda.
- **`backend/src/services/financeInvoice.service.js`** (`reactivateInvoice`)
  - Status dan tanggal faktur dibaca **ulang dari database**, bukan dari dokumen kiriman pemanggil. Dokumen itu bisa dimuat dengan proyeksi tanpa `date`, dan `assertPeriodOpen(undefined)` lalu memakai tanggal hari ini sehingga lolos (fail-open).
  - Status diperiksa lebih dulu: faktur yang belum batal dijawab 409 `INVOICE_NOT_REACTIVATABLE` dengan alasan sebenarnya.
  - Ada penolakan baru: faktur yang tanggalnya berada di **periode yang sudah Tutup Buku** ditolak lewat `assertPeriodOpen` (422 `PERIOD_LOCKED`) sebelum klaim. Alasannya, reaktivasi menulis ulang jurnal penerbitan pada tanggal faktur.
  - Hasil klaim kini ikut memilih `customer` dan `partner`. Tanpa keduanya, baris Piutang pada jurnal penerbitan ulang tercatat tanpa pelanggan/mitra.
  - `logger.error` untuk jurnal yang gagal dirapikan ke format terstruktur (`[financeInvoice.service.reactivateInvoice]` + `error`, `stack`, `invoice_id`).
- **`backend/src/routes/financeInvoice.route.js`**
  - Swagger reaktivasi dilengkapi:
    - syarat (status `canceled`, `paid_total` 0, periode belum Tutup Buku);
    - body opsional (`reason` maks. 500);
    - contoh `invoice_id`;
    - skema respons 200;
    - kode galat 400/401/403/404/409/422.

#### Rincian per berkas — Frontend

- **`frontend/src/app/pages/finance/invoices/detail.jsx`**
  - `PATCH .../reactivate` kini mengirim body `{}`. Backend sudah aman tanpa body; ini lapisan tambahan supaya klien dan server konsisten.

#### Rincian per berkas — Test

- **`backend/test/integration/financeInvoice.reactivate.test.js`** (+205): 8 kasus baru.
  - Regresi: jurnal penerbitan ulang tetap tertaut ke pelanggan.
  - Periode Tutup Buku: faktur tetap batal dan tidak ada jurnal baru.
  - Faktur belum batal di periode tertutup dijawab 409, bukan "periode terkunci".
  - Regresi: dokumen pemanggil tanpa `date` tetap ditolak.
  - Controller:
    - PATCH tanpa body berhasil (bukan 500);
    - alasan dicatat di riwayat;
    - periode tertutup → 422;
    - faktur tidak batal → 409.
- **`backend/test/unit/invoiceReasonInput.test.js`** (baru): body tidak ada, trim, batas panjang, dan tipe non-string.
- **Hasil:** `npx vitest run test/integration/financeInvoice.reactivate.test.js test/unit/invoiceReasonInput.test.js` → **2 berkas, 29 test lulus**.

### 🔁 Sebelum → Sesudah

| Aspek | Sebelum | Sesudah |
|---|---|---|
| Aktifkan ulang dari UI (tanpa body) | 500, TypeError `req.body.reason` | Berhasil, faktur kembali `unpaid` |
| Alasan berupa objek/array | Lolos; riwayat hilang diam-diam + alert Telegram | 400 `global.invalidData` (web & Partner API) |
| Faktur di periode Tutup Buku | Diaktifkan; jurnal ditulis ke periode tertutup | 422 `PERIOD_LOCKED`, faktur tetap batal |
| Tanggal untuk cek periode | Dari dokumen pemanggil (bisa kosong → hari ini) | Dibaca ulang dari database |
| Faktur belum batal + periode tertutup | Jawaban tergantung urutan cek | 409 `INVOICE_NOT_REACTIVATABLE` |
| Baris Piutang jurnal ulang | Tanpa pelanggan/mitra | Tertaut ke `customer`/`partner` faktur |
| Aturan alasan | Dua salinan (web tidak divalidasi) | Satu util `readInvoiceReason` |

---

## 🌿 Branch: `issue-633`

### 📌 Informasi Issue

- **Issue:** #633 — *Tambahkan catatan penolakan cuti dan izin*
- **Commit:** `2f742df5` — `resolve #633` (17:21)
- **Perubahan:** 16 berkas, +434 / −20
- **Tujuan:** saat HRD menolak hari pada pengajuan izin/cuti, HRD wajib menulis catatan penolakan. Karyawan bisa membaca catatan itu di riwayat Telegram Mini App.

### 📅 Rincian Commit

| Waktu | Commit | Keterangan |
|---|---|---|
| 17:21 | `2f742df5` resolve #633 | Catatan penolakan izin/cuti (backend, web HRD, Mini App) + test |

#### Rincian per berkas — Backend

- **`backend/src/constants/attendance.constant.js`** (baru)
  - `ATTENDANCE_REJECT_REASON_MAX_LENGTH = 500`, dipakai bersama controller dan model.
- **Model `attendancePermitRequest.model.js` & `attendanceAbsenceRequest.model.js`** (induk pengajuan)
  - Field baru `reject_reason` (String, `maxlength` 500): satu catatan per pengajuan.
- **Model `attendancePermit.model.js` & `attendanceAbsence.model.js`** (dokumen harian)
  - Field `reject_reason` yang sama. Isinya salinan catatan induk, hanya pada hari yang ditolak, karena riwayat Mini App membaca dokumen harian.
- **`backend/src/controllers/attendance.controller.js`**
  - Helper `readRejectReason`: bukan teks atau > 500 karakter = tidak valid; kosong = `''`.
  - `createReviewHandler` membaca `reject_reason`. Ia juga aman terhadap `req.body` yang `undefined` (Express v5).
  - Ada hari ditolak tanpa catatan → 400 `attendance.rejectReasonRequired`. Kode service `REJECT_REASON_REQUIRED` dipetakan ke 400 yang sama.
- **`backend/src/services/attendance.service.js`**
  - `applyRequestReview` menerima `rejectReason` dan memeriksa ulang aturan "wajib bila ada penolakan" sebelum membaca/menulis apa pun.
  - Klaim atomik induk menulis catatan baru bila ada penolakan, dan meng-`$unset` catatan lama bila semua hari akhirnya disetujui. Keduanya memakai `runValidators: true` supaya batas panjang model berlaku.
  - Dokumen harian:
    - hari ditolak mendapat salinan catatan;
    - hari yang disetujui meng-`$unset` catatan lama.
  - `reject_reason` ditambahkan ke:
    - proyeksi riwayat karyawan (`userPermissionHistory`, `userPaidLeaveHistory`);
    - datatable izin/cuti;
    - respons induk.
- **`backend/src/routes/attendance.route.js`**
  - Swagger: `reject_reason` (maks. 500, wajib bila ada hari `rejected`) di body kedua endpoint review.
  - Respons riwayat harian memuat `reject_reason`, dan keterangan 400 diperbarui.
- **`backend/src/locales/{id,en}/translation.json`**: key `attendance.rejectReasonRequired`.

#### Rincian per berkas — Frontend (web HRD)

- **`frontend/src/app/pages/activities/components/AttendanceRequestDetailModal.jsx`**
  - `Textarea` "Catatan Penolakan" muncul begitu ada hari yang ditolak (maks. 500).
  - Catatan tersimpan dimuat ulang tiap modal dibuka.
  - Pesan wajib baru tampil setelah kolom disentuh, sementara tombol Simpan terkunci selama catatan kosong.
  - Mengubah catatan saja juga dihitung sebagai perubahan.
  - `reject_reason` hanya dikirim bila ada penolakan.
- **`frontend/src/i18n/locales/{id,en}/translations.json`**: `attendance.rejectReason`, `rejectReasonPlaceholder`, `rejectReasonHint`, `rejectReasonRequired`.

#### Rincian per berkas — Telegram Mini App

- **`telegram-apps/src/pages/attendance/Permit.jsx` & `Absence.jsx`**
  - Kotak merah "Catatan penolakan" tampil pada item riwayat berstatus `rejected` yang punya `reject_reason`.

#### Rincian per berkas — Test

- **`backend/test/integration/attendanceRequestReview.test.js`** (+213): blok baru `catatan penolakan`.
  - Catatan tersimpan di induk dan hanya di hari yang ditolak.
  - Penolakan tanpa catatan ditolak tanpa mengubah apa pun.
  - Catatan lama dihapus saat keputusan dibalik menjadi disetujui semua.
  - Model menolak catatan > 500 karakter walau controller dilewati.
  - Controller:
    - 400 bila ada hari ditolak tanpa catatan;
    - 400 (bukan 500) untuk request tanpa body;
    - catatan disimpan dalam keadaan sudah di-trim.
- **Hasil:** `npx vitest run test/integration/attendanceRequestReview.test.js` → **19 test lulus**.

### 🔁 Sebelum → Sesudah

| Aspek | Sebelum | Sesudah |
|---|---|---|
| Menolak hari izin/cuti | Tanpa keterangan apa pun | Catatan penolakan wajib (maks. 500) |
| Karyawan tahu alasan ditolak | Tidak | Catatan tampil di riwayat Telegram Mini App |
| Keputusan dibalik jadi disetujui | — | Catatan lama dihapus dari induk & hari harian |
| Review tanpa body | Berisiko TypeError | 400 dengan pesan i18n |
| Batas panjang | — | Controller + validator model (`runValidators`) |

---

### 📊 Ringkasan Hari Ini

| Issue | Branch | Commit | Berkas | Baris | Test |
|---|---|---|---|---|---|
| #632 Reaktivasi tagihan batal gagal | `issue-632` | `0d20381f` | 8 | +365 / −31 | 29 lulus (2 berkas) |
| #633 Catatan penolakan cuti & izin | `issue-633` | `2f742df5` | 16 | +434 / −20 | 19 lulus (1 berkas) |
| **Total** | | **2 commit** | **24** | **+799 / −51** | **48 lulus** |

### ⚠️ Catatan

- **#632:** faktur di periode yang sudah Tutup Buku kini **tidak bisa** diaktifkan ulang (422). Bila dibutuhkan, faktur baru harus dibuat di periode berjalan. Ini perubahan perilaku yang perlu diketahui tim Keuangan.
- **#633:** catatan penolakan disimpan satu per pengajuan, lalu disalin ke tiap hari yang ditolak. Pengajuan yang ditolak sebelum fitur ini rilis tidak punya catatan.
- Body kedua issue di GitHub kosong; cakupan diambil dari judul issue dan penelusuran kode.
- Sejak laporan terakhir, Dedy S.N Putra sudah me-merge #627 (`30288806`) dan #629 (`c9aad67a`) ke `master`.
- Kedua branch berbasis `c9aad67a` (master terbaru) dan masing-masing satu commit, jadi siap dibuka PR tanpa rebase.
