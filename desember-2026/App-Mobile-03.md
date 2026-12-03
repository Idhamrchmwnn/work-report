# 📝 Daily Work Report - Idham (2026-12-03)

---

## 📅 Laporan Harian - 3 Desember 2026

---

## 🌿 Branch: `issue-9` — [ Update ] Clean code & Clean Architecture

### 📌 Informasi Issue

- **Nomor Issue**: #9
- **Judul Issue**: [ Update ] Clean code & Clean Architecture
- **Status Branch**: `Belum di-merge` (sudah di-push ke `origin/issue-9`, issue masih OPEN)

### 📅 Rincian Commit

#### [b77e05e] - software testing dan cd pipeline #9 - 3 Des 2026 15:13

- **Komponen yang Berubah** (85 file, +10.511 / −184 baris):
  - `test/flutter_test_config.dart` [NEW]
  - `test/helpers/*` [NEW] (`fake_backend`, `fake_dio_adapter`, `fake_path_provider`, `fake_services`, `fake_url_launcher`, `fixtures`, `pump_app`, `storage_mock`, `test_data`, `event_recorder`)
  - `test/fixtures/*.json` + `README.md` [NEW] (invoice, payment channel, produk, langganan, tiket)
  - `test/unit/models/*` [NEW] (10 file)
  - `test/unit/config/*`, `test/unit/utils/*` [NEW] (4 file)
  - `test/unit/services/*` [NEW] (12 file)
  - `test/unit/providers/*` [NEW] (9 file)
  - `test/widget/*` [NEW] (auth, home, profile, service, ticket, transaction, widgets, app lifecycle)
  - `test/dio_provider_test.dart` → dipindah ke `test/unit/config/dio_provider_test.dart`
  - `lib/services/pdf_formatters.dart` [NEW]
  - `lib/services/pdf_service.dart`
  - `lib/services/auth_service.dart`
  - `lib/services/version_service.dart`
  - `lib/services/invoice_api_service.dart`
  - `lib/services/auth_event_service.dart`
  - `lib/services/account_storage_service.dart`
  - `lib/screens/home/banner/banner_provider.dart`
  - `lib/screens/transaction/invoice_detail_screen.dart`
  - `lib/providers/transaction_provider.dart`
  - `lib/utils/image_type_utils.dart`
  - `pubspec.yaml`, `pubspec.lock`
- **Deskripsi Perubahan & Fungsi**:
  - **Test suite lengkap** sesuai rencana di `work-report/todo-list/00-unit-test.md`: unit test untuk model, config, utils, service, dan provider Riverpod, plus widget test untuk hampir semua layar (login, registrasi, splash, home, profil, ganti password, pusat bantuan, layanan, tiket, transaksi, metode pembayaran, pembayaran sukses, dialog update).
  - **Hasil**: `flutter test` → **547 lulus, 19 di-skip**. Ke-19 test yang di-skip sengaja ditandai ⚠: test itu menangkap bug yang sudah ditemukan tetapi belum diperbaiki (mis. B1 `badgeColor` "Populer"/"Popular", B2 error di `ServiceState` tidak bisa dihapus, B3 nomor identitas tidak tersamarkan, B4 `formatBytes` membagi dengan nol).
  - **Infrastruktur test**: backend palsu berbasis adapter Dio (tanpa koneksi ke server), mock secure storage, path_provider dan url_launcher, fixture JSON, dan helper `pumpApp`. `flutter_test_config.dart` memuat font Roboto asli supaya deteksi overflow mendekati tampilan di HP, dan membuat tap yang meleset dari widget menggagalkan test.
  - **Refactor kecil agar kode bisa dites** (perilaku aplikasi tidak berubah):
    - `AuthService`, `VersionService`, dan `BannerNotifier` menerima `Dio`/storage lewat constructor (opsional) sehingga bisa diganti versi palsu di test.
    - `DateTime.now()` diganti `clock.now()` di `transaction_provider` dan `auth_event_service` agar logika per bulan dan cooldown popup sesi bisa dites dengan waktu palsu.
    - Fungsi format PDF (mata uang, tanggal, label metode pembayaran) dipisah ke `pdf_formatters.dart` sehingga bisa dites tanpa package `pdf`.
    - Logika penggabungan item invoice dipisah menjadi fungsi `aggregateItems()` di `invoice_detail_screen.dart`.
    - `formatBytes` dan `handleDioError` di `InvoiceApiService` dijadikan static publik.
    - `image_type_utils.dart` menyediakan hook `@visibleForTesting` untuk Dio dan cache SVG.
  - **Perbaikan bug**: `clearAllAccounts` di `AccountStorageService` menghapus key sambil meng-iterasi map yang sama (bisa memicu `ConcurrentModificationError`); sekarang iterasi memakai salinan list.
  - **Dependency baru**: `clock`, `mocktail`, `fake_async`, `path_provider_platform_interface`, `plugin_platform_interface`, `url_launcher_platform_interface`.

#### [6230139] - build release dan ci action #9 - 3 Des 2026 13:35

- **Komponen yang Berubah**:
  - `.github/workflows/ci.yml` [NEW]
  - `android/app/build.gradle.kts`
  - `README.md`
- **Deskripsi Perubahan & Fungsi**:
  - **GitHub Actions CI**: berjalan di setiap pull request dan setiap push ke `main`. Job `check` menjalankan `flutter pub get --enforce-lockfile`, `flutter analyze`, dan `flutter test`. Setelah lulus, job `build-android` membangun `flutter build apk --debug`. Versi Flutter dikunci di 3.41.2, run lama dibatalkan otomatis saat ada push baru, dan tidak ada secret yang dibutuhkan.
  - **Validasi signing Android**:
    - `flutter build appbundle --release` sekarang **gagal dengan pesan jelas** jika `android/key.properties` tidak ada. Sebelumnya AAB diam-diam ditandatangani kunci debug dan baru ketahuan saat ditolak Play Console.
    - Jika `key.properties` ada tetapi isinya tidak lengkap atau file keystore tidak ditemukan, semua build rilis gagal dan menyebutkan apa yang kurang.
    - `flutter run --release` dan APK rilis tanpa keystore tetap jalan dengan debug signing, khusus untuk tes lokal.
  - README diperbarui dengan aturan build rilis dan penjelasan CI.

---

## 📢 Ringkasan Dampak Perubahan & Fungsionalitas Baru

| Issue | Judul                                      | Dampak Utama                                                                                                                       |
| ----- | ------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------- |
| #9    | [ Update ] Clean code & Clean Architecture | 547 test otomatis (unit + widget), CI GitHub Actions di setiap PR, build AAB rilis tidak bisa lagi lolos tanpa keystore produksi    |

### Kemampuan Baru Pengguna/Admin

- Tim developer bisa menjalankan `flutter test` untuk mengecek hampir seluruh model, service, provider, dan layar dalam ±1,5 menit.
- Setiap pull request otomatis dicek (analyze, test, build APK) oleh GitHub Actions sebelum di-merge.

### Bug Fix / Solusi Masalah

- `AccountStorageService.clearAllAccounts` tidak lagi mengubah map yang sedang di-iterasi.
- AAB rilis tidak bisa lagi dibuat dengan debug signing secara tidak sengaja.
- 19 bug yang sudah ada kini terdokumentasi sebagai test ⚠ yang di-skip. Bug-bug ini **belum diperbaiki**; test-nya tinggal diaktifkan saat perbaikan dikerjakan.

### Menu/Fitur Baru

- Tidak ada menu baru untuk pengguna akhir. Perubahan hari ini berupa test otomatis, CI, dan refactor kecil agar kode bisa dites.

---

## 📖 Informasi & Tutorial Singkat Fitur Utama

- **Penjelasan Fitur**: Test suite dibagi menjadi `test/unit/` (model, config, utils, service, provider) dan `test/widget/` (layar dan widget). Semua panggilan API diarahkan ke backend palsu (`test/helpers/fake_backend.dart`) dengan data dari `test/fixtures/`, sehingga test tidak butuh internet atau server. CI di `.github/workflows/ci.yml` menjalankan test yang sama di setiap PR.
- **Langkah Penggunaan (Tutorial)**:
  1. Jalankan semua test: `flutter test`. Hasil yang diharapkan: `+547 ~19: All tests passed!`.
  2. Jalankan satu kelompok saja: `flutter test test/unit/services` atau `flutter test test/widget/auth`.
  3. Lihat bug yang belum diperbaiki: `flutter test --run-skipped`. Ke-19 test ⚠ akan gagal; daftar bugnya ada di `work-report/todo-list/00-unit-test.md` bagian 2.
  4. Setelah membuka PR, cek tab **Actions** / status check di GitHub. PR siap di-merge jika job "Analyze & test" dan "Build APK (debug)" hijau.
