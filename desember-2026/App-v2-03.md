# 📝 Daily Work Report - Idham (2026-12-03)

---

## 📅 Laporan Harian - 3 Desember 2026

---

## 🌿 Branch: `issue-612` — Nomor Telepon Kantor untuk Pelanggan Bisnis dan Mitra

### 📌 Informasi Issue

- **Nomor Issue**: #612
- **Judul Issue**: [Fix Bug] Penyesuaian Nomor Telepon untuk Pelanggan bisnis dan Mitra
- **Tujuan Issue**:
  - Nomor kantor (mis. `021-385 4848`) bisa diinput di form Pelanggan Bisnis dan Mitra.
  - Format nomor telepon di kedua form diseragamkan.
- **Status Branch**: `Selesai` (`resolve #612`, `ae2e4896`, sudah di-push ke `origin/issue-612`, menunggu merge).
  - Branch dibuat dari `master` terbaru (`061585fd`, `resolve #610`), jadi tidak ada konflik.

### 📅 Rincian Commit

#### [ae2e4896] - resolve #612 - 3 Desember 2026, 15:52

11 berkas, +206 / −18 (semuanya frontend).

- **Latar belakang**:
  - Skema form menerima nomor hanya bila cocok `^[1-9][0-9]{9,14}$` (10-16 digit tanpa pemisah). Nomor kantor Jakarta `213854848` hanya 9 digit, dan penulisan sehari-hari seperti `021-385 4848` atau `(021) 3854848` ditolak.
  - Saat data dibuka untuk diubah, `normalizePhoneNumber` mengambil deret angka mulai dari angka `8` pertama. Nomor HP aman, tetapi nomor kantor terpotong: `62213854848` tampil sebagai `854848`.
  - Form ubah (satuan dan massal) tidak memakai skema Yup, jadi isian apa pun langsung digabung dengan kode negara.

#### Rincian per berkas

**Utilitas baru: `frontend/src/utils/phoneInput.js`**

- `normalizePhoneInput(value, dialCode)` merapikan isian kolom nomor menjadi digit saja, tanpa 0 di depan dan tanpa kode negara.
  - Contoh: `021-385 4848`, `(021) 3854848`, dan `+62 21 3854848` semuanya menjadi `213854848`.
  - Kode negara hanya dibuang bila ditulis dengan `+`. Awalan `62` tanpa `+` dibiarkan, karena kode area 0620-0629 (mis. Pematang Siantar `0622`) yang diketik tanpa 0 juga diawali `62`.
- `PHONE_INPUT_PATTERN` menerima 8-15 digit tanpa 0 di depan, berlaku untuk nomor HP maupun nomor kantor/rumah.
- `isValidPhoneInput(value, dialCode)` hanya menerima angka dan tanda baca penulisan nomor (spasi, `-`, `.`, `(`, `)`, `+`).
  - Huruf (`ext 12`), `/`, dan `,` ditolak, karena kalau digabung akan menjadi deret angka yang salah (mis. `021-3854848/49`).

**`frontend/src/utils/formatNumber.js` — `normalizePhoneNumber`** (pengisi awal kolom nomor)

- Tidak lagi mencari angka `8` pertama. Fungsi ini hanya membuang non-digit, membuang kode negara `62` bila nomor tidak diawali 0, lalu membuang nol di depan.
- Fungsi ini dipakai komponen bersama `InputPhoneNumber` (`FormInput.jsx`). Karena itu perbaikannya ikut berlaku di 13 form:
  - Pelanggan, Pelanggan Bisnis, Mitra, Admin, dan Karyawan (buat & ubah);
  - Vendor (buat & ubah);
  - Pengaturan Umum.
- Hasil untuk nomor HP tetap sama. Yang berubah hanya nomor non-HP, yang sebelumnya terpotong.

**Skema Yup: `users/business/schema/createShema.js` dan `users/partner/schema/createShema.js`**

- `.matches(/^[1-9][0-9]{9,14}$/)` diganti `.test('is-valid-phone', ...)` yang memanggil `isValidPhoneInput(value, this.parent.dialCode)`.
- Pesan galatnya tetap `form.invalidFormat`, jadi tidak ada key i18n baru.

**Form buat: `users/business/create.jsx` dan `users/partner/create.jsx`**

- Saat submit, nomor dirapikan dulu: `dialCode + normalizePhoneInput(phone, dialCode)`. Sebelumnya isian digabung apa adanya, tanda baca ikut.

**Form ubah dan ubah massal: `users/business/edit.jsx`, `editBatch.jsx`, `users/partner/edit.jsx`, `editBatch.jsx`**

- Sebelum submit, nomor diperiksa dengan `isValidPhoneInput`. Bila tidak sah, kolom diberi galat lewat `setError('phone', ...)` dan permintaan tidak dikirim.
  - Tanpa pemeriksaan ini, isian seperti `abc` akan tersimpan sebagai kode negara saja.
- Nomor juga dirapikan dengan `normalizePhoneInput`, sama seperti di form buat.

**Test: `frontend/src/utils/phoneInput.test.js`** (berkas baru, 32 kasus)

- `normalizePhoneInput`: 12 penulisan nomor ditambah satu kasus nilai kosong.
- `isValidPhoneInput`: 6 bentuk diterima, 6 bentuk ditolak.
- `normalizePhoneNumber`: 7 nomor tersimpan dengan hasil isian awalnya.

### 🔁 Sebelum → Sesudah

| Kasus | Sebelum | Sesudah |
|---|---|---|
| Input `021-385 4848` di form Pelanggan Bisnis/Mitra | Ditolak (format tidak valid) | Diterima, tersimpan `+62213854848` |
| Input `(021) 3854848` / `+62 21 3854848` | Ditolak | Diterima, hasilnya sama |
| Input `0812-3456-7890` | Ditolak (ada tanda `-`) | Diterima, tersimpan `+6281234567890` |
| Membuka form ubah untuk nomor tersimpan `62213854848` | Kolom berisi `854848` (terpotong) | Kolom berisi `213854848` |
| Isian `abc` di form ubah | Tersimpan sebagai kode negara saja | Ditolak dengan pesan format tidak valid |
| Isian `021-3854848 ext 12` / `021-3854848/49` | Ditolak (dan bila lolos lewat form ubah, digit tergabung salah) | Ditolak |
| Nomor HP `6281234567890` di form ubah | Kolom `81234567890` | Tetap `81234567890` |

### 📊 Ringkasan Hari Ini

- 1 issue selesai (#612): 11 berkas frontend, +206 / −18, 32 kasus test baru (semua lulus).
- Merge oleh Dedy S.N Putra pagi ini: `resolve #602` (09:12-09:13) dan `resolve #606` (09:43) sudah masuk `master`.

### ⚠️ Catatan

- Backend tidak diubah. Nomor yang tersimpan sebelum perbaikan ini (masih membawa tanda baca atau nomor kantor yang terpotong) tidak dirapikan otomatis. Nomor itu baru terbetulkan saat datanya dibuka lalu disimpan ulang.
- Perubahan `normalizePhoneNumber` berlaku di 13 form yang memakai `InputPhoneNumber`, bukan hanya Pelanggan Bisnis dan Mitra. Form selain keduanya hanya terdampak pada isian awal, sedangkan validasinya tidak berubah.
