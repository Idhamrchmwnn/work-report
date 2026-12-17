# 📝 Daily Work Report - Idham (2026-12-17)

Hari ini ada dua issue tentang impor data **Pelanggan Mitra/POP** dari Excel:

- **#636** membuat skrip baris perintah (CLI) untuk impor.
- **#638** memindahkan impor itu ke menu **Pengaturan > Developer > Impor Data** supaya bisa dijalankan dari aplikasi.

Kedua branch berbasis `master` terbaru (`13d7c16c`, resolve #633) dan sudah di-push ke origin.

---

## 🌿 Branch: `issue-636`

### 📌 Informasi Issue

- **Issue:** #636 — *[ Import ] Pelanggan Mitra / Pop* (body issue kosong)
- **Commit:** `777545ec` — `resolve #636` (15:09)
- **Perubahan:** 4 berkas baru, +1.502 / −0
- **Tujuan:** mengimpor data pelanggan milik POP dari template Excel `Template_Import_Pelanggan_Mitra`:
  - sheet "Data";
  - judul kolom di baris 2;
  - data mulai baris 3.
- Setiap baris diperiksa dengan aturan yang sama dengan form Pelanggan Mitra.

### 📅 Rincian Commit

| Waktu | Commit | Keterangan |
|---|---|---|
| 15:09 | `777545ec` resolve #636 | Skrip impor Pelanggan Mitra (dry-run bawaan) + pembaca .xlsx + test |

#### Rincian per berkas — Backend

- **`backend/scripts/importCustomerPartner.js`** (baru, 960 baris) — skrip CLI.
  - **Bawaannya DRY-RUN.** Semua baris diperiksa seperti impor sungguhan, tetapi tidak ada yang ditulis.
  - Hasil per baris ditulis ke `<nama berkas>-hasil.csv`, berisi kolom Status, Tindakan (saran perbaikan), dan Catatan.
  - Opsi:
    - `--apply` (menyimpan);
    - `--admin <admin_id>` (pembuat);
    - `--skip-city` (tidak mengisi kota/provinsi dari koordinat lewat Mapbox);
    - `--allow-same-name <baris|all>` (meloloskan baris PERIKSA);
    - `--sync-counter` (menaikkan penghitung ID pelanggan yang tertinggal; hanya menaikkan).
  - **Pemeriksaan POP:**
    - ada dan belum dihapus, termasuk flag lama `'true'`/`1`;
    - `reseller: true`;
    - Nama POP wajib cocok dengan ID POP, supaya pelanggan tidak masuk ke POP yang salah;
    - POP nonaktif hanya diberi peringatan.
  - **Pemeriksaan keunikan:**
    - HP, KTP, NPWP, dan email dicek di dalam berkas dan di database, termasuk data terhapus dan nilai tersimpan berformat (spasi/tanda baca);
    - baris yang sudah pernah diimpor (HP + KTP + POP sama) dilewati, jadi skrip aman dijalankan ulang;
    - nama yang sama di POP yang sama berstatus PERIKSA dan tidak diimpor tanpa `--allow-same-name`.
  - Sebelum menyimpan, ID pelanggan yang akan dibagikan penghitung dicek tidak bentrok dengan data yang ada.
  - Satu baris yang gagal tidak menghentikan baris lain.
  - Nama dikapitalkan, HP disimpan berbentuk `62…`, username dibuat otomatis, dan password acak diisi hook model.
  - Tiket pemasangan sengaja tidak ditautkan.
- **`backend/scripts/lib/customerPartnerImportRow.js`** (baru) — logika murni per baris:
  - daftar kolom template, `checkHeader`, `validateRowFields`;
  - normalisasi nama POP, email, dan nama (`normalizePopName`, `emailKey`, `nameKey`);
  - pembuat username;
  - HP/KTP sementara (`0800…`/`00…`) beserta pendeteksinya.
- **`backend/scripts/lib/xlsxReader.js`** (baru) — pembaca .xlsx tanpa dependensi baru: membaca ZIP lalu XML sheet dan shared strings.

#### Rincian per berkas — Test

- **`backend/test/unit/importCustomerPartnerRow.test.js`** (baru): judul kolom, validasi field, normalisasi, username, dan HP/KTP sementara.
- **Hasil:** `npx vitest run test/unit/importCustomerPartnerRow.test.js` → **11 test lulus**.

### 🔁 Sebelum → Sesudah

| Aspek | Sebelum | Sesudah |
|---|---|---|
| Memasukkan pelanggan POP dalam jumlah banyak | Diketik satu per satu lewat form | Satu berkas Excel lewat skrip |
| Uji coba sebelum menyimpan | — | Dry-run bawaan + laporan CSV per baris |
| Salah POP | — | Ditolak bila Nama POP tidak cocok dengan ID POP |
| Data ganda | — | HP/KTP/NPWP/email dicek di berkas & database; baris yang sudah ada dilewati |
| Penghitung ID tertinggal | ID bentrok saat simpan | Dicek dulu; `--sync-counter` menaikkannya |

---

## 🌿 Branch: `issue-638`

### 📌 Informasi Issue

- **Issue:** #638 — *Implementasi Menu Import Pelanggan di Pengaturan Pengembang*
- **Commit:** `66580f22` — `save #638` (15:36, **masih WIP**)
- **Perubahan:** 23 berkas, +3.753 / −1
- **Tujuan:** impor dari #636 bisa dijalankan dari aplikasi, khusus developer.
  - Admin mengunggah Excel, melihat pratinjau per baris, memilih baris PERIKSA yang diizinkan, lalu menjalankan impor.
  - Menu ini juga disiapkan untuk jenis impor lain.

### 📅 Rincian Commit

| Waktu | Commit | Keterangan |
|---|---|---|
| 15:36 | `66580f22` save #638 | Menu Impor Data (backend + frontend + test), masih `save` |

#### Rincian per berkas — Backend

- **`backend/src/routes/dataImport.route.js`** (baru) dan **`app.js`**
  - Lima endpoint `protectedDeveloper` (tanpa key privilege), terdokumentasi Swagger:
    - `GET /data-import/type-list`
    - `POST /data-import/preview`
    - `POST /data-import/run`
    - `GET /data-import/job/:job_id`
    - `GET /data-import/history`
- **`backend/src/controllers/dataImport.controller.js`** (baru): parsing unggahan dan `allow_rows`, lalu meneruskan ke service. Galat dipetakan ke status HTTP (400 berkas rusak, 409 impor lain sedang berjalan).
- **`backend/src/services/dataImport.service.js`** (baru)
  - Registri `IMPORT_TYPES`: tiap jenis punya `template`, `plan` (pratinjau, tidak menulis), dan `apply`. Jenis baru cukup menambah entri di sini, tanpa menu baru.
  - Batas berkas 10 MB.
  - Hanya satu impor berjalan pada satu waktu (`runCronJob` bernama `data-import`, permintaan kedua dijawab 409). Impor yang lebih dari 20 detik menjadi job latar, ditanyakan lewat `/data-import/job/:job_id`.
  - Riwayat impor tidak menyimpan isi baris.
- **`backend/src/services/dataImport/customerPartnerImport.service.js`** (baru): logika skrip #636 dipindah menjadi service.
  - `apply` menjalankan ulang seluruh pemeriksaan `plan` dari awal; hasil pratinjau dari klien tidak dipercaya.
  - Hanya baris `ready`, atau baris `review` yang ada di `allow_rows`, yang disimpan.
  - Penghitung ID dinaikkan otomatis (`$max`); bila masih bentrok, impor dibatalkan 409 sebelum ada data yang ditulis.
- **`backend/src/utils/dataImport/customerPartnerRow.js`** (baru): logika per baris. Masalah dikirim sebagai `{ code, params }` agar diterjemahkan di frontend.
- **`backend/src/utils/xlsxReader.js`** (baru): versi aplikasi dari pembaca .xlsx.
  - Batas dekompresi anti zip-bomb: 40 MB per entri, 80 MB total.
  - Kolom di luar batas diabaikan.
  - Kerusakan berkas menjadi `XlsxReadError` (400).
- **`backend/src/models/dataImport.model.js`** (baru): koleksi `data_imports` (jenis, nama berkas, jumlah per status, admin, status `running|done|failed`).
- **`backend/src/locales/{id,en}/translation.json`**: 15 key baru.
- **`AGENTS.md`**: aturan baru §2.A butir 44 (Impor data Excel).

#### Rincian per berkas — Frontend

- **`frontend/src/app/navigation/developerTabs.js`** dan **`Developer.jsx`**: tab baru "Impor Data" di grup bersama Database Tools dan Perbaikan Data.
- **`developer/dataImport/DataImportTab.jsx`** (baru)
  - Alur: pilih jenis → unduh template → unggah berkas → pratinjau → centang baris PERIKSA yang diizinkan → konfirmasi `ConfirmModal` → jalankan.
  - Status job ditampilkan, dan laporan hasil bisa diunduh.
- **`ResultTable.jsx`** (baru): tabel hasil per baris (status, masalah, tindakan).
- **`HistoryList.jsx`** (baru): riwayat impor.
- **`templateExport.js`** (baru): menyusun template Excel (sheet Data + Petunjuk) dari definisi kolom backend.
- **`utils.js`** (baru): menerjemahkan kode masalah/tindakan (`settings.developer.dataImport.issue|action.*`).
- **`frontend/src/i18n/locales/{id,en}/translations.json`**: 157 baris key baru per bahasa.

#### Rincian per berkas — Test

- **`backend/test/integration/dataImportCustomerPartner.test.js`** (baru): pratinjau tidak menulis apa pun, apply menyimpan baris sah, baris yang sudah ada dilewati, `allow_rows`, dan POP tidak cocok.
- **`backend/test/unit/dataImportCustomerPartnerRow.test.js`** (baru): validasi dan normalisasi per baris.
- **`frontend/.../dataImport/utils.test.js`** (baru): terjemahan kode masalah/tindakan.
- **Hasil:**
  - backend `npx vitest run test/integration/dataImportCustomerPartner.test.js test/unit/dataImportCustomerPartnerRow.test.js` → **2 berkas, 22 test lulus**;
  - frontend `npx vitest run .../dataImport/utils.test.js` → **6 test lulus**.

### 🔁 Sebelum → Sesudah

| Aspek | Sebelum (setelah #636) | Sesudah |
|---|---|---|
| Cara menjalankan impor | Skrip CLI di server + akses `.env` | Menu Pengaturan > Developer > Impor Data |
| Pratinjau | Berkas CSV di server | Tabel per baris di layar |
| Meloloskan baris PERIKSA | `--allow-same-name 25,140` | Centang baris di pratinjau |
| Impor bersamaan | Tidak dijaga | Hanya satu (409), impor panjang jadi job latar |
| Jejak impor | Tidak ada | Riwayat `data_imports` (tanpa isi baris) |
| Berkas berbahaya (zip-bomb) | — | Batas dekompresi, ditolak 400 |

---

### 📊 Ringkasan Hari Ini

| Issue | Branch | Commit | Berkas | Baris | Test |
|---|---|---|---|---|---|
| #636 Skrip impor Pelanggan Mitra/POP | `issue-636` | `777545ec` resolve | 4 | +1.502 / −0 | 11 lulus |
| #638 Menu Impor Data (Developer) | `issue-638` | `66580f22` save (WIP) | 23 | +3.753 / −1 | 22 + 6 lulus |
| **Total** | | **2 commit** | **27** | **+5.255 / −1** | **39 lulus** |

### ⚠️ Catatan

- **#638 masih `save`**, jadi perlu di-squash menjadi `resolve #638` sebelum PR.
- Logika #638 menyalin skrip #636 ke `src/` sebagai service. Bila #638 dirilis, skrip CLI #636 bisa dipertahankan sebagai cadangan, atau dihapus agar tidak ada dua salinan aturan.
- Impor sengaja **tidak** membuat tiket pemasangan maupun layanan/akun PPPoE. Pelanggan & Layanan Internal belum didukung.
- Body kedua issue di GitHub singkat/kosong; cakupan diambil dari judul issue dan kode.
- Dedy S.N Putra sudah me-merge #632 (`dfd67fe0`, `0f12b797`) dan #633 (`db232cda`, `13d7c16c`) ke `master` hari ini.
