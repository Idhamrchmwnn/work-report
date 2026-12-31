# 📝 Daily Work Report - Idham (2026-12-31)

## 📅 Laporan Harian - 31 Desember 2026

---

## 🌿 Branch: `issue-25` → `main` (MERGED)

### 📌 Informasi Issue

- **Nomor:** #25
- **Judul:** [Fix Bug] Verifikasi Status Pembayaran Kartu Kredit
- **Status Branch:** **Merged** lewat PR #26 "Resolve 25" (31 Des, 17:54). Issue #25 ditutup.
- **Latar Belakang:** Poin 12 audit, dikerjakan 29 Desember (lihat `App-Mobile-29.md`): dialog "Pembayaran Berhasil" kartu kredit sekarang hanya muncul setelah server menyatakan invoice lunas.

### 📅 Rincian Commit

#### [08e4da2] - resolve #25 - 31 Desember 2026, 17:54

Merge commit PR #26, berisi `61ae721` verifikasi status kartu kredit #25 (tidak berubah sejak 29 Des).

**CI PR #26:** ✅ Analyze & test (5m2s), ✅ Build APK debug (7m45s). CI di `main` setelah merge: ✅ sukses (12m54s).

Catatan: CI `main` untuk merge #22 (29 Des) yang kemarin masih berjalan juga sudah selesai dengan ✅ sukses (13m16s).

---

## 🌿 Branch: `issue-27`

### 📌 Informasi Issue

- **Nomor:** #27
- **Judul:** [ Update ] Konfigurasi platform Android & persiapan rilis iOS
- **Status Branch:** Sudah di-push ke `origin/issue-27`, dibuat di atas `main` terbaru (`08e4da2`). **PR #28 "Resolve 27" sudah dibuat** (OPEN), CI-nya lulus.
- **Latar Belakang:** Dua poin audit (`work-report/todo-list/00-audit-perbaikan-proyek.md`):
  - **Poin 14 – Intent filter menangkap semua link web** (prioritas tinggi). `AndroidManifest.xml` berisi intent filter `VIEW` + `BROWSABLE` untuk `http`/`https` **tanpa `android:host`**, sehingga GoRingnet bisa muncul di pilihan "Buka dengan" untuk link web apa pun. Tidak ada kode di `lib/` yang menangani deep link, dan `autoVerify` tidak berguna tanpa host.
  - **Poin 15 – iOS belum siap rilis.** Bundle ID masih `com.example.ringnetApp`, belum ada privacy manifest, tombol update selalu membuka Play Store, dan nama aplikasi berbeda (`MyRingnet` di iOS, `GoRingnet` di Android).

---

### 📅 Rincian Commit

#### [1623b15] - hapus intent filter web #27 - 31 Desember 2026, 18:15

##### Komponen yang Berubah

| File | Perubahan |
|---|---|
| `android/app/src/main/AndroidManifest.xml` | Intent filter `http`/`https` dengan `autoVerify="true"` dihapus (−8 baris) |

##### Deskripsi

- Intent filter `MAIN`/`LAUNCHER` dan blok `<queries>` (dipakai untuk membuka WhatsApp, email, telepon, dan Play Store) **tidak diubah**.
- Manifest gabungan build debug sudah dicek: tidak ada komponen lain, termasuk dari plugin, yang mendaftar sebagai pembuka link web.
- Jika deep link dibutuhkan nanti, tambahkan lagi dengan `android:host` milik RingNet, `assetlinks.json` di server, dan kode penanganannya.

---

#### [efa3f63] - persiapan rilis ios #27 - 31 Desember 2026, 18:15

**Ukuran:** 9 file berubah, +143 / −16 baris.

##### Komponen yang Berubah

| File | Perubahan |
|---|---|
| `ios/Runner.xcodeproj/project.pbxproj` | Bundle ID `com.example.ringnetApp` → **`com.ringnet.myringnet`** (sama dengan Android) di Debug/Release/Profile, termasuk target `RunnerTests`; `PrivacyInfo.xcprivacy` didaftarkan ke resource target Runner |
| `ios/Runner/PrivacyInfo.xcprivacy` **[NEW]** | Privacy manifest aplikasi |
| `ios/Runner/Info.plist` | `CFBundleDisplayName`: `MyRingnet` → **`GoRingnet`** |
| `ios/Runner/Assets.xcassets/.../Icon-App-1024x1024@1x.png` | Kanal alfa dihapus (gambar tidak berubah) |
| `pubspec.yaml` | `remove_alpha_ios: true` di `flutter_launcher_icons`, supaya ikon yang dibuat ulang tetap tanpa alfa |
| `lib/config/api_config.dart` | Bagian baru "TOKO APLIKASI": `playStoreUrl`, `appStoreId` (masih kosong), `getAppStoreUrl()` |
| `lib/widgets/fullscreen_update_dialog.dart` | `_openPlayStore()` → `_openStore()`: App Store di iOS, Play Store di platform lain |
| `README.md` | Catatan bundle ID, `appStoreId`, dan kapan privacy manifest perlu diperbarui |
| `test/widget/widgets/fullscreen_update_dialog_test.dart` | W-UPD-06, W-UPD-07 |

##### Deskripsi

**Privacy manifest** (`PrivacyInfo.xcprivacy`), wajib untuk aplikasi baru di App Store:

| Data | Terhubung ke pengguna | Tracking | Tujuan | Sumber |
|---|---|---|---|---|
| User ID | Ya | Tidak | App functionality | Username saat login |
| Email | Ya | Tidak | App functionality | Ganti email di profil |
| Riwayat pembelian | Ya | Tidak | App functionality | Pembayaran tagihan, ganti paket |
| Crash data | Tidak | Tidak | App functionality | Laporan crash ke Sentry (data pelanggan disamarkan) |

`NSPrivacyTracking = false`, tanpa tracking domain. Kode native aplikasi (`AppDelegate`) tidak memakai *required reason API*; plugin membawa manifest sendiri dan digabungkan Xcode. Jika alur registrasi diaktifkan, manifest perlu ditambah nama, telepon, alamat, lokasi, dan foto identitas.

**Tombol "Download Update":**

| Platform | Sebelum | Sesudah |
|---|---|---|
| Android | Play Store | Play Store (URL dari `ApiConfig.playStoreUrl`) |
| iOS, `appStoreId` kosong | Play Store (tidak bisa dibuka di iPhone) | Pencarian App Store "GoRingnet" |
| iOS, `appStoreId` terisi | – | `https://apps.apple.com/app/id<appStoreId>` |

**Temuan tambahan:** ikon 1024 px punya kanal alfa, yang akan ditolak App Store saat upload. Sudah dihapus, dan `remove_alpha_ios: true` ditambahkan supaya tidak muncul lagi saat ikon dibuat ulang.

**Tidak dikerjakan:** API key Maps iOS (`AppDelegate.swift`) tetap placeholder, karena Maps hanya dipakai alur registrasi yang belum aktif (poin 1.1).

---

## 📢 Ringkasan

| Item | Hasil |
|---|---|
| PR di-merge hari ini | 1 (#26 untuk issue #25) |
| PR baru | #28 (issue #27), CI lulus |
| Issue ditutup | #25 |
| Commit baru | 2 (`1623b15`, `efa3f63`) |
| File berubah (issue #27) | 10 (+143 / −24) |
| File baru | `ios/Runner/PrivacyInfo.xcprivacy` |
| Test baru | W-UPD-06, W-UPD-07 |
| Poin audit | 12 → masuk `main`; 14 & 15 → **Sebagian** (kode selesai, menunggu uji HP / App Store Connect) |

### ✨ Kemampuan Baru

- **Tombol update di iOS membuka App Store**, tidak lagi Play Store.
- **Privacy manifest iOS** sebagai syarat upload ke App Store.
- **URL toko aplikasi terpusat** di `ApiConfig`.

### 🐛 Bug Fix

1. **GoRingnet ditawarkan sebagai pembuka semua link web di Android** (poin 14). Intent filter tanpa host dihapus.
2. **Tombol update di iPhone membuka Play Store.** Sekarang App Store.
3. **Ikon iOS 1024 px memiliki kanal alfa** yang akan ditolak App Store.
4. **Nama aplikasi berbeda di iOS (`MyRingnet`) dan Android (`GoRingnet`).** Sekarang sama-sama `GoRingnet`.

### 🧪 Hasil Pengujian

| Pemeriksaan | Hasil |
|---|---|
| `flutter analyze` (branch `issue-27`) | ✅ No issues found! |
| `flutter test` lokal (branch `issue-27`) | ✅ 653 lulus, 10 di-skip (jalan ulang, ± 1 menit). Lihat catatan di bawah. |
| CI PR #26 (issue #25) | ✅ Analyze & test 5m2s, Build APK 7m45s |
| CI `main` setelah merge #25 | ✅ Sukses (12m54s) |
| CI PR #28 (issue #27) | ✅ Analyze & test 5m4s, Build APK 8m14s |
| Build iOS | ⚠️ Belum diuji: Xcode tidak terpasang di mesin developer |

Catatan: pada percobaan pertama `flutter test` lokal butuh 24 menit (biasanya ± 1 menit) dan melaporkan 3 test gagal. Saat itu beban mesin tinggi (load average ± 6). Jalan ulang lulus semua, dan CI PR #28 juga lulus. Test yang gagal tidak teridentifikasi dari output pertama. Ini kedua kalinya terjadi (sebelumnya 28 Des, 1 test), jadi kemungkinan ada test yang sensitif terhadap waktu saat mesin lambat.

Jumlah test: 651 lulus (29 Des) → 653 lulus (+2).

Test baru:

| ID | Skenario |
|---|---|
| W-UPD-06 | Di iOS, tombol "Download Update" membuka URL `https://apps.apple.com/...` |
| W-UPD-07 | `getAppStoreUrl()`: halaman aplikasi jika ID ada, pencarian "GoRingnet" jika kosong |

### 📱 Menu/Fitur Baru

- **iOS:** nama aplikasi di home screen menjadi **GoRingnet**; tombol update membuka App Store.
- **Android:** GoRingnet tidak lagi muncul di pilihan "Buka dengan" saat membuka link web.

---

## ⚠️ Tindak Lanjut

1. **Review dan merge PR #28.**
2. **Uji di HP Android** (kriteria poin 14):
   - Buka link web sembarang dari aplikasi lain → GoRingnet tidak ditawarkan.
   - Dari GoRingnet: WhatsApp, email, telepon, dan tombol update ke Play Store tetap bisa dibuka.
3. **Persiapan App Store** (oleh pemegang akun Apple Developer):
   - Daftarkan bundle ID `com.ringnet.myringnet` dan aplikasi di App Store Connect, lalu isi `ApiConfig.appStoreId`.
   - Samakan isian **App Privacy** di App Store Connect dengan `PrivacyInfo.xcprivacy`.
   - Build dan upload ke TestFlight dari Mac yang ada Xcode (belum pernah diuji).
4. **Endpoint `/version` perlu membedakan platform.** Sekarang iOS dan Android memakai angka versi yang sama, sehingga force update Android ikut mengunci pengguna iOS walau versi iOS-nya belum terbit. Perlu dibahas dengan backend.
5. **Cari test yang tidak stabil.** Sudah dua kali ada test gagal saat mesin sedang berat (28 & 31 Des). Jika muncul lagi, jalankan `flutter test --reporter json` supaya nama test-nya tercatat.
6. Sisa dari hari sebelumnya: Sentry (poin 7), return URL gateway & uji gateway asli (poin 12).

---

## 📖 Informasi & Tutorial

### Setelah aplikasi terdaftar di App Store Connect

```dart
// lib/config/api_config.dart
/// Apple ID aplikasi (angka) dari App Store Connect → App Information.
static const String appStoreId = '1234567890';   // ganti dengan ID asli
```

### Kapan `PrivacyInfo.xcprivacy` perlu diperbarui

- Aplikasi mulai mengumpulkan data baru (mis. registrasi diaktifkan: nama, telepon, alamat, lokasi, foto identitas).
- Menambah SDK analitik atau iklan (cek apakah termasuk tracking).
- Kode native aplikasi mulai memakai *required reason API* (mis. `UserDefaults`, waktu boot sistem).

Setiap perubahan di manifest juga harus diikuti perubahan isian App Privacy di App Store Connect.

### Membuat ulang ikon aplikasi

```bash
dart run flutter_launcher_icons
```

Dengan `remove_alpha_ios: true`, ikon iOS dibuat tanpa kanal alfa.
