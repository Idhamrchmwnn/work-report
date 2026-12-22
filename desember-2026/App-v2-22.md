# 📝 Daily Work Report - Idham (2026-12-22)

- Hari ini mengerjakan dua issue: **#647** (halaman massal "Atur Pelaporan" faktur, dirapikan jadi satu commit dan dibuka PR) dan **#653** (kolom Alamat IP di daftar Broadband, selesai dan dibuka PR).
- Kedua branch berbasis master terbaru `df186179` (sudah memuat #644, #645, dan #649).

---

## 📅 Laporan Harian - 22 Desember 2026

---

## 🌿 Branch: `issue-653` — Req Kolom Ip Address di halaman daftar broadband

### 📌 Informasi Issue

| Item | Isi |
|---|---|
| Issue | #653 — Req Kolom Ip Address di halaman daftar broadband |
| Status issue | OPEN |
| Status branch | Belum di-merge, PR #654 (OPEN) |
| Commit | `e293e32f` `resolve #653` (17:01) |
| Basis | `df186179` (master) |
| Status push | Sudah di-push, `origin/issue-653` sinkron |

### 📅 Rincian Commit

#### [e293e32f] - resolve #653 - 22 Des 2026 17:01

- **Komponen yang Berubah**:
  - `frontend/src/app/pages/services/broadband/schema/columns.jsx`
- **Deskripsi Perubahan & Fungsi**:
  - **`frontend/src/app/pages/services/broadband/schema/columns.jsx`**:
    - Kolom baru **Alamat IP** (`id: 'last_ip'`) di tabel Layanan > Broadband, diletakkan sesudah kolom Konektivitas dan sebelum Profil.
    - Isinya `last_ip` akun RADIUS, yaitu IP yang diberikan ke sesi PPPoE terakhir (`Framed-IP-Address`). Nilai ini ditulis radiusd saat login/Accounting-Start, jadi untuk akun IP statis isinya sama dengan `ip_static`.
    - Kolom tampil secara bawaan (`visible: true`), memakai `NormalTextCell`, dan bisa difilter teks (`filter: 'text'`).
    - Label memakai key i18n yang sudah ada (`data.ip_address` = "Alamat IP"), jadi tidak ada key terjemahan baru.
    - Backend tidak diubah: `last_ip` sudah termasuk daftar `AUTHENTICATION_NON_SENSITIVE` di `backend/src/services/radiusAuthentication.service.js`, sehingga field ini sudah dikirim endpoint daftar dan bisa dipakai untuk filter/pencarian.

**Hasil pemeriksaan:** ESLint pada `columns.jsx` lulus. Perubahan ini tidak punya test otomatis (definisi kolom tabel).

### 🔁 Sebelum → Sesudah

| Sebelum | Sesudah |
|---|---|
| Admin harus membuka detail akun untuk melihat IP pelanggan | IP sesi terakhir tampil langsung di daftar Broadband |
| Tidak bisa mencari akun berdasarkan IP dari tabel | Kolom Alamat IP bisa difilter teks |

---

## 🌿 Branch: `issue-647` — Implementasi Bulk Input untuk Pelaporan Invoice

### 📌 Informasi Issue

| Item | Isi |
|---|---|
| Issue | #647 — Implementasi Bulk Input untuk Pelaporan Invoice |
| Status issue | OPEN |
| Status branch | Belum di-merge, PR #652 (OPEN) |
| Commit | `9b1123de` `resolve #647` (16:34) |
| Basis | `df186179` (master) |
| Total perubahan | 41 berkas, +6.499 / −378 |

### 📅 Rincian Commit

#### [9b1123de] - resolve #647 - 22 Des 2026 16:34

- **Komponen yang Berubah**: sama dengan dua commit `save #647` kemarin (`00fbbe3c`, `feeb308a`). Rincian per berkas sudah ditulis di laporan 21 Desember (`App-v2-21.md`).
- **Deskripsi Perubahan & Fungsi**:
  - Dua commit `save #647` digabung menjadi satu commit `resolve #647` dan dipindah ke atas master terbaru `df186179`, sesuai aturan 1 commit per PR.
  - Isi kode tidak berubah dari commit `feeb308a` kemarin. Berkas-berkas #647 juga tidak disentuh #644, #645, maupun #649, jadi pemindahan ke master terbaru berjalan tanpa konflik.
  - PR #652 dibuka untuk ditinjau.

---

## 📢 Ringkasan Dampak Perubahan & Fungsionalitas Baru

| Issue | Judul | Dampak Utama |
| ----- | ----- | ------------ |
| #653 | Req Kolom Ip Address di halaman daftar broadband | Kolom Alamat IP (IP sesi PPPoE terakhir) di daftar Broadband, bisa difilter |
| #647 | Implementasi Bulk Input untuk Pelaporan Invoice | Siap ditinjau: satu commit di atas master terbaru, PR #652 |

### Kemampuan Baru Pengguna/Admin

- Admin dapat melihat dan mencari IP pelanggan PPPoE langsung dari tabel Broadband tanpa membuka detail akun.

### Bug Fix / Solusi Masalah

- Tidak ada perbaikan bug hari ini.

### Menu/Fitur Baru

- Kolom baru "Alamat IP" di Layanan > Broadband. Tidak ada menu baru.

---

## 📖 Informasi & Tutorial Singkat Fitur Utama

- **Penjelasan Fitur**: Kolom Alamat IP menampilkan IP yang terakhir diberikan ke sesi PPPoE akun. Nilainya diperbarui radiusd setiap kali pelanggan login. Akun yang belum pernah login tampil kosong, dan akun yang sedang offline tetap menampilkan IP sesi terakhirnya.
- **Langkah Penggunaan (Tutorial)**:
  1. Buka menu Layanan > Broadband.
  2. Lihat kolom "Alamat IP" di sebelah kolom Konektivitas.
  3. Untuk mencari akun berdasarkan IP, isi filter teks pada kolom tersebut (misal `10.10.`).

---

### 📊 Ringkasan Hari Ini

| Issue | Commit | Status | Berkas | Baris |
|---|---|---|---|---|
| #653 | `e293e32f` | Selesai, PR #654 | 1 | +11 |
| #647 | `9b1123de` | Squash + rebase, PR #652 | 41 | +6.499 / −378 |

### ⚠️ Catatan

- `last_ip` adalah IP sesi **terakhir**, bukan jaminan IP saat ini: akun offline tetap menampilkan IP lamanya.
- Kedua PR menunggu review/merge.
