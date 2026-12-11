# 📝 Daily Work Report - Idham (2026-12-11)

---

## 📅 Laporan Harian - 11 Desember 2026

---

## 🌿 Branch: `issue-19` — [Fix Bug] Token login & Pembersihan Kode Mati

### 📌 Informasi Issue

- **Nomor Issue**: #19
- **Judul Issue**: [Fix Bug] Token login & Pembersihan Kode Mati
- **Status Branch**: `Sudah di-merge` (PR #20, merge commit `b22c9f5` — "resolve #19", 11 Des 2026 16:35; issue CLOSED)
- **Latar Belakang**: Issue ini menindaklanjuti dua temuan di `work-report/todo-list/00-audit-perbaikan-proyek.md`: (1) token login pengguna ikut tercetak utuh di log debug, dan (2) masih ada ±4.100 baris kode mati (file yang hampir seluruhnya dikomentari atau layar yang tidak pernah dipanggil) yang menyulitkan pencarian kode dan berisiko di-uncomment dalam keadaan rusak (poin 4 audit).

### 📅 Rincian Commit

#### [7f92ed6] - hapus kode mati #19 - 11 Des 2026 15:29

- **Komponen yang Berubah**:
  - `lib/screens/service/screen_subscription_detail.dart` (dihapus, 1.516 baris)
  - `lib/screens/service/screen_allservice.dart` (dihapus, 1.226 baris)
  - `lib/screens/transaction/widgets/credit_card_external_browser_screen.dart` (dihapus, 636 baris)
  - `lib/widgets/update_dialog.dart` (dihapus, 364 baris)
  - `lib/screens/service/screen_service_history.dart` (dihapus, 350 baris)
  - `lib/screens/home/screen_home.dart`
- **Deskripsi Perubahan & Fungsi**:
  - **Lima file kode mati dihapus (−4.098 baris)**, sesuai poin 4.1 audit:

    | File | Kondisi sebelum dihapus |
    | ---- | ----------------------- |
    | `screen_subscription_detail.dart` | 95% isinya komentar kode |
    | `screen_allservice.dart` | 96% isinya komentar kode |
    | `update_dialog.dart` | 96% komentar, sudah digantikan `fullscreen_update_dialog.dart` |
    | `screen_service_history.dart` | 97% isinya komentar kode |
    | `credit_card_external_browser_screen.dart` | Tidak dipanggil dari mana pun; pembayaran kartu kredit memakai `CreditCardWebViewScreen`. Layar ini juga menganggap pembayaran berhasil hanya dari jawaban pengguna (bug B14 di `00-unit-test.md`) |

  - Kode yang dikomentari tidak ikut dikompilasi, jadi tidak ikut diperbarui saat API atau model berubah. Jika suatu saat di-uncomment, hampir pasti langsung error. Hasil `grep` juga jadi penuh hasil palsu. Riwayat kelima file tetap ada di git (`git log -- <file>`) jika suatu saat dibutuhkan.
  - Sudah dicek tidak ada file di `lib/` maupun `test/` yang meng-import kelima file tersebut sebelum dihapus.
  - Sisa komentar `// SubscriptionDetailScreen(...)` di `_buildServiceCard` (`screen_home.dart`) ikut dirapikan. Kartu layanan di Beranda tetap membuka `ServiceScreen` seperti sebelumnya.
  - **Belum dikerjakan (ditunda)**: poin 4.2 audit, yaitu alur registrasi (`RegistrationFlow` + 5 layar, `location_picker_*`, `location_utils.dart`) dan plugin yang hanya dipakai registrasi (`google_maps_flutter`, `geolocator`, `geocoding`, `image_picker`). Registrasi **dipertahankan dulu** sampai ada keputusan product soal aktivasinya.

#### [26c314c] - sembunyikan token dari log #19 - 11 Des 2026 14:02

- **Komponen yang Berubah**:
  - `lib/common/app_logger.dart`
  - `lib/providers/user_provider.dart`
  - `lib/services/user_service.dart`
  - `lib/services/invoice_api_service.dart`
  - `test/helpers/log_recorder.dart` [NEW]
  - `test/unit/providers/user_provider_test.dart`
  - `test/unit/services/user_service_test.dart`
  - `test/unit/services/invoice_api_service_test.dart`
- **Deskripsi Perubahan & Fungsi**:
  - **Bug token login tercetak di log**:
    - *Sebelum*: tiga tempat mencetak token login utuh ke log debug: `UserService.getUserProfile` ("...with token: $token"), `UserProfileNotifier.getUserProfile`, dan `autoUserProfileProvider`. Selain itu `LogInterceptor` di `InvoiceApiService` mencetak semua header request, termasuk header `authorization` yang berisi token.
    - *Risiko*: log memang mati di release build, tetapi di build debug/profile log ini sering ikut tersalin ke screenshot, chat, atau laporan bug. Siapa pun yang memegang token bisa memakai akun pengguna tersebut sampai token kedaluwarsa.
    - *Sesudah*: yang dicatat hanya **panjang token** (`token length: 128`), sama seperti pola yang sudah dipakai di `auth_service.dart`. `LogInterceptor` invoice memakai `requestHeader: false`; URL, status, dan header response tetap dicatat untuk debugging.
  - **Aturan logging** ditambahkan sebagai komentar di `app_logger.dart`: jangan pernah me-log token (termasuk header `authorization`), password, nomor identitas (NIK/KTP), atau data kartu.
  - **Pengaman lewat test**:
    - `app_logger.dart` punya hook `debugLogListener` (khusus test, `@visibleForTesting`) yang menerima setiap pesan `logDebug`/`logWarning`/`logError`.
    - Helper baru `test/helpers/log_recorder.dart`: `rekamLog()` merekam semua log selama satu test, dan matcher `tidakMemuat(rahasia)` gagal jika ada log yang memuat teks rahasia.
    - Test baru (sesuai plan `00-unit-test.md` bagian 12.3):
      - `LOG-01`: `UserService.getUserProfile` tidak mencetak token.
      - `LOG-02`: header request `InvoiceApiService` tidak tercetak di log.
      - `LOG-03`: `UserProfileNotifier` tidak mencetak token.
      - `LOG-04`: `autoUserProfileProvider` tidak mencetak token.
    - Jika di masa depan ada yang menambahkan log berisi token di jalur ini, test langsung gagal di CI.

---

## 📢 Ringkasan Dampak Perubahan & Fungsionalitas Baru

| Issue | Judul                                         | Dampak Utama                                                                                              |
| ----- | --------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| #19   | [Fix Bug] Token login & Pembersihan Kode Mati | Token login tidak lagi tercetak di log (dijaga 4 test baru), 5 file kode mati (−4.098 baris) dihapus        |

### Kemampuan Baru Pengguna/Admin

- Tidak ada kemampuan baru untuk pengguna akhir. Bagi tim developer, log debug sekarang aman dibagikan (screenshot / laporan bug) tanpa membocorkan token login.
- Kode lebih ringkas: hasil pencarian kode tidak lagi tercampur ribuan baris komentar dari layar lama.

### Bug Fix / Solusi Masalah

- Token login tercetak utuh di log debug (3 lokasi + header request invoice): diperbaiki.
- Layar `credit_card_external_browser_screen.dart` yang menganggap pembayaran berhasil dari jawaban pengguna saja (B14) sudah tidak ada lagi di kode, sehingga tidak mungkin tersambung kembali tanpa sengaja.

### Hasil Pengujian

- `flutter test` di `main` setelah merge: **585 lulus, 11 di-skip** (sebelumnya 581 lulus, 11 di-skip). Tambahan 4 test `LOG-01`..`LOG-04`. Ke-11 test yang di-skip masih bug lama yang belum diperbaiki.
- CI PR #20 lulus sebelum merge: job "Analyze & test" (format, analyze, test, coverage) 4m4s dan "Build APK (debug)" 6m7s.
- `flutter analyze` di CI bersih setelah penghapusan, yang memastikan tidak ada import ke file yang dihapus.

### Menu/Fitur Baru

- Tidak ada menu baru. Semua layar yang bisa dibuka dari aplikasi tetap sama.

### ⚠️ Tindak Lanjut

- **Keputusan product soal registrasi** (poin 4.2 audit): aktifkan dalam waktu dekat, atau hapus beserta 4 plugin yang hanya dipakai registrasi. Selama belum diputuskan, kriteria selesai poin 4 ("setiap layar bisa dicapai" dan "tidak ada plugin yang tidak terpakai") belum terpenuhi.
- **Token yang mungkin sudah bocor**: jika ada log debug lama (screenshot, chat, tiket bug) yang memuat token, token itu tetap berlaku sampai kedaluwarsa atau pengguna logout. Untuk akun tim/tester yang pernah dipakai debugging, cukup logout lalu login ulang.

---

## 📖 Informasi & Tutorial Singkat Fitur Utama

- **Penjelasan Fitur**: Pengaman log sensitif. Semua log aplikasi melewati `logDebug`/`logWarning`/`logError` di `lib/common/app_logger.dart`. Di test, `rekamLog()` menangkap semua pesan itu, sehingga test bisa memastikan token atau data rahasia lain tidak pernah ikut tercetak.
- **Langkah Penggunaan (Tutorial)** — menambah test untuk log baru yang menyentuh data sensitif:
  1. Import helper: `import '../../helpers/log_recorder.dart';`
  2. Di awal test, mulai rekam: `final log = rekamLog();`
  3. Jalankan kode yang ingin dicek, mis. `await service.getUserProfile('token-rahasia');`
  4. Pastikan log tidak bocor: `expect(log, isNotEmpty);` lalu `expect(log, tidakMemuat('token-rahasia'));`
  5. Jalankan `flutter test test/unit/services/user_service_test.dart`. Listener dilepas otomatis setelah test selesai.
- **Aturan saat menulis log baru**: jangan cetak token, password, NIK/KTP, atau data kartu. Jika perlu tahu token ada atau tidak, cetak panjangnya saja: `logDebug('token length: ${token.length}')`.
