# 📝 Daily Work Report - Idham (2026-12-07)

---

## 📅 Laporan Harian - 7 Desember 2026

---

## 🌿 Branch: `main` — Perbaikan darurat CI & update GitHub Actions (PR #11)

### 📌 Informasi Issue

- **Nomor Issue**: #11 (PR Dependabot) + commit "urgent fix" langsung di `main`
- **Judul Issue**: ci: bump the actions group across 1 directory with 3 updates
- **Status Branch**: `Sudah di-merge` (merge commit `0177155` — "resolve #11", 7 Des 2026 15:58)

### 📅 Rincian Commit

#### [0177155] - resolve #11 - 7 Des 2026 15:58

- **Komponen yang Berubah**:
  - `.github/workflows/ci.yml`
  - `.github/workflows/release.yml`
- **Deskripsi Perubahan & Fungsi**:
  - Merge PR Dependabot #11 (`5dcdf1b`) yang menaikkan versi action: `actions/checkout` v4 → v7, `actions/setup-java` v4 → v6, `actions/upload-artifact` v4 → v7, di workflow CI dan rilis.

#### [c29917d] - urgent fix - 7 Des 2026 15:16

- **Komponen yang Berubah**:
  - `.github/dependabot.yml`
  - `.github/workflows/ci.yml`
  - `.github/workflows/release.yml`
  - `pubspec.lock`
- **Deskripsi Perubahan & Fungsi**:
  - **Dependabot untuk paket `pub` dimatikan.** Setelah Dependabot aktif, muncul 5 PR update paket (#12–#16: minor-patch group, `flutter_lints` 6, `flutter_riverpod` 3, `flutter_secure_storage` 10, `permission_handler` 13) yang selalu gagal di CI. Penyebabnya: Dependabot membuat `pubspec.lock` dengan Flutter versi terbaru, sedangkan CI memakai Flutter yang dikunci (3.41.2), sehingga `flutter pub get --enforce-lockfile` gagal. Kelima PR tersebut ditutup. Dependabot sekarang hanya memantau versi GitHub Actions (bulanan, maks. 1 PR). Upgrade paket Dart dilakukan manual (`flutter pub outdated` / `flutter pub upgrade`).
  - **Langkah "Kosongkan disk runner"** ditambahkan di job build APK (CI) dan job rilis. Runner `ubuntu-latest` hanya punya ±14 GB kosong dan build Gradle bisa gagal dengan "No space left on device". Langkah ini menghapus tool bawaan yang tidak dipakai (.NET, Haskell, Boost, CodeQL, Swift, dll.) tanpa menyentuh Android SDK.
  - `pubspec.lock` diperbarui: versi paket transitif naik ke patch/minor terbaru yang cocok dengan Flutter proyek.

---

## 🌿 Branch: `issue-9` — [ Update ] Clean code & Clean Architecture

### 📌 Informasi Issue

- **Nomor Issue**: #9
- **Judul Issue**: [ Update ] Clean code & Clean Architecture
- **Status Branch**: `Sudah di-merge` (PR #10, merge commit `0a80ca6` — "resolve #9", 7 Des 2026 14:50; issue CLOSED)

### 📅 Rincian Commit

#### [ddf7ffb] - update ci cd pipeline #9 - 7 Des 2026 14:31

- **Komponen yang Berubah**:
  - `.github/workflows/release.yml` [NEW]
  - `.github/dependabot.yml` [NEW]
  - `tool/check_coverage.sh` [NEW]
  - `.github/workflows/ci.yml`
  - `.gitignore`
  - `README.md`
- **Deskripsi Perubahan & Fungsi**:
  - **Workflow rilis Android otomatis** (`release.yml`), dipicu saat tag `v*` di-push:
    - Mengecek tag sama dengan `version` di `pubspec.yaml`.
    - Menjalankan analyze & test, memasang keystore dari GitHub Secrets, lalu build AAB dengan `--obfuscate`.
    - Mengunggah AAB ke Play Console track **internal**. Promosi ke production tetap manual.
    - AAB, `mapping.txt`, dan `build/symbols` disimpan sebagai artifact 90 hari. Keystore dihapus dari runner setelah selesai.
    - Jika secret Play Console belum diisi, AAB tetap dibuat dan bisa diunggah manual.
  - **CI diperketat**: cek format (`dart format --set-exit-if-changed`), `flutter test --coverage` dengan batas minimal **70%** lewat `tool/check_coverage.sh` (ringkasan coverage per folder), dan laporan `lcov.info` diunggah sebagai artifact. Izin workflow dibatasi `contents: read`. Run di `main` tidak lagi dibatalkan saat ada push baru, supaya setiap commit yang di-merge tetap tervalidasi.
  - **Dependabot** pertama kali dikonfigurasi (GitHub Actions bulanan, paket pub mingguan). Bagian `pub` kemudian dimatikan lewat "urgent fix" di atas.
  - README: panduan rilis otomatis, daftar secret yang perlu diisi (`ANDROID_KEYSTORE_BASE64`, `ANDROID_KEY_PROPERTIES`, `PLAY_SERVICE_ACCOUNT_JSON`), dan perintah pengecekan lokal. Folder `coverage/` masuk `.gitignore`.

#### [ed024f2] - test invoice dan payment #9 - 7 Des 2026 14:31

- **Komponen yang Berubah**:
  - `test/unit/services/invoice_api_service_test.dart` [NEW]
  - `test/widget/transaction/payment_success_screen_test.dart` [NEW]
  - `lib/services/invoice_api_service.dart`
  - `test/helpers/fake_path_provider.dart`
- **Deskripsi Perubahan & Fungsi**:
  - Unit test baru untuk `InvoiceApiService` (download, cache, dan simpan PDF invoice) dan widget test untuk layar Pembayaran Berhasil.
  - `InvoiceApiService` menerima `HttpClientAdapter` palsu khusus test. Pengecekan platform diganti dari `Platform.isAndroid/isIOS` ke `defaultTargetPlatform`, supaya cabang Android dan iOS bisa dites. Perilaku di perangkat tidak berubah.
  - Fake path provider ditambah `getExternalStoragePath`.

#### [d6f7b11] - fix bug #9 - 7 Des 2026 14:31

- **Komponen yang Berubah**:
  - `lib/models/service_model.dart`
  - `lib/providers/transaction_provider.dart`
  - `lib/screens/transaction/payment_success/payment_success_screen.dart`
  - `lib/screens/transaction/screen_alltransaction.dart`
  - Test terkait (`service_model_test`, `service_provider_test`, `transaction_provider_test`, `registration_test`, `screen_service_test`, `screen_transaction_test`)
- **Deskripsi Perubahan & Fungsi**:
  - **B1, badge produk populer**: `badgeColor` mengecek `'Popular'` padahal badge bernilai `'Populer'`, sehingga warnanya selalu `null` dan layar Pilih Paket akan crash (`badgeColor!`). Sekarang cocok.
  - **B2, error layanan tidak bisa dihapus**: `ServiceState.copyWith` memakai `error ?? this.error`, jadi `clearError()` tidak berfungsi dan layar Layanan tetap menampilkan error walau data berhasil dimuat ulang. Sekarang `copyWith(error: null)` benar-benar menghapus error.
  - **Error riwayat transaksi dipisah**: `TransactionState` punya field baru `historyError` khusus untuk gagal memuat semua riwayat. Sebelumnya `copyWith` selalu menghapus `error` saat field lain diubah, dan kegagalan memuat riwayat tidak pernah ditampilkan. Layar Semua Transaksi sekarang menampilkan pesan error riwayat yang benar, termasuk saat token tidak ditemukan.
  - **Overflow di layar Pembayaran Berhasil**: judul "Pembayaran Berhasil" overflow di layar selebar ±390 px; diperbaiki dengan `Flexible`.
  - Test ⚠ yang sebelumnya di-skip untuk bug-bug ini sekarang diaktifkan dan lulus. Hasil `flutter test` di `main`: **576 lulus, 11 di-skip** (sebelumnya 547 lulus, 19 di-skip). Ke-11 test yang masih di-skip adalah bug yang belum diperbaiki.

---

## 📢 Ringkasan Dampak Perubahan & Fungsionalitas Baru

| Issue | Judul                                      | Dampak Utama                                                                                                                        |
| ----- | ------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------- |
| #11   | ci: bump the actions group (+ urgent fix)  | Action CI/rilis versi terbaru, PR Dependabot pub yang selalu gagal dihentikan, build CI tidak lagi kehabisan disk                     |
| #9    | [ Update ] Clean code & Clean Architecture | 4 bug UI/state diperbaiki, test invoice & pembayaran, rilis Android otomatis via tag, CI dengan cek format dan coverage minimal 70%  |

### Kemampuan Baru Pengguna/Admin

- Rilis Android cukup dengan menaikkan `version` di `pubspec.yaml`, merge, lalu push tag `v<versi>`. AAB otomatis dibangun dan diunggah ke track internal Play Console (setelah secret diisi).
- Setiap PR otomatis dicek format, analyze, test, coverage, dan build APK.

### Bug Fix / Solusi Masalah

- Layar Pilih Paket tidak lagi berpotensi crash karena warna badge produk populer.
- Pesan error di layar Layanan hilang setelah data berhasil dimuat ulang.
- Gagal memuat riwayat transaksi sekarang ditampilkan dengan pesan yang benar di layar Semua Transaksi.
- Judul di layar Pembayaran Berhasil tidak lagi overflow di HP berlayar kecil.
- CI tidak lagi gagal karena `pubspec.lock` dari Dependabot atau disk runner yang penuh.

### Menu/Fitur Baru

- Tidak ada menu baru untuk pengguna akhir. Perubahan hari ini berupa perbaikan bug, test, dan pipeline CI/CD.

---

## 📖 Informasi & Tutorial Singkat Fitur Utama

- **Penjelasan Fitur**: Workflow `.github/workflows/release.yml` membangun AAB rilis dan mengunggahnya ke Play Console (track internal) setiap kali tag versi di-push. Rilis tetap keputusan manusia: workflow tidak jalan di setiap merge, dan promosi ke production dilakukan manual di Play Console.
- **Langkah Penggunaan (Tutorial)**:
  1. **Persiapan satu kali** (admin repo): isi secret `ANDROID_KEYSTORE_BASE64`, `ANDROID_KEY_PROPERTIES`, dan `PLAY_SERVICE_ACCOUNT_JSON` di **Settings → Secrets and variables → Actions**, lalu buat environment `production` di **Settings → Environments**.
  2. Naikkan `version` di `pubspec.yaml` (mis. `1.3.0+21`; angka setelah `+` wajib naik), lalu merge ke `main`.
  3. Buat dan push tag: `git tag v1.3.0+21 && git push origin v1.3.0+21`.
  4. Pantau run **Release Android** di tab **Actions**. Setelah selesai, cek build di track internal Play Console, lalu promosikan ke production.
  5. Cek lokal sebelum PR: `dart format lib test`, `flutter analyze`, `flutter test --coverage`, lalu `tool/check_coverage.sh`.
