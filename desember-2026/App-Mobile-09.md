# 📝 Daily Work Report - Idham (2026-12-09)

---

## 📅 Laporan Harian - 9 Desember 2026

---

## 🌿 Branch: `issue-17` — Fix Bug QR Code & Update Configuration Ios Android

### 📌 Informasi Issue

- **Nomor Issue**: #17
- **Judul Issue**: Fix Bug QR Code & Update Configuration Ios Android
- **Status Branch**: `Sudah di-merge` (PR #18, merge commit `2d9ca25` — "resolve #17", 9 Des 2026 14:52; issue CLOSED)
- **Latar Belakang**: Issue ini menggabungkan tiga pekerjaan: (1) bug unduh QR pembayaran yang dilaporkan tidak muncul di galeri, (2) perapian konfigurasi Android & iOS (izin, API key, keamanan koneksi), dan (3) upgrade dependency mayor yang sebelumnya diajukan Dependabot (PR #12–#16) tetapi ditutup karena gagal di CI. Upgrade kali ini dikerjakan manual dengan Flutter versi proyek.

### 📅 Rincian Commit

#### [cc30445] - riverpod 3 #17 - 9 Des 2026 14:28

- **Komponen yang Berubah**:
  - `lib/providers/provider_retry.dart` [NEW]
  - `lib/main.dart`
  - `lib/providers/*` (auth, navigation, payment, registration, registration_data, service, ticket, transaction, user, version)
  - `lib/screens/home/banner/banner_provider.dart`
  - `pubspec.yaml`, `pubspec.lock`
  - `test/helpers/*` (`pump_app`, `fake_backend`, `fake_services`) dan test provider/widget terkait
- **Deskripsi Perubahan & Fungsi**:
  - Upgrade `flutter_riverpod` **2.6.1 → 3.3.2**. Ini menggantikan PR Dependabot #14 yang ditutup karena `pubspec.lock`-nya tidak cocok dengan Flutter versi CI.
  - **Pemisahan API lama**: di Riverpod 3, `StateNotifier`, `StateNotifierProvider`, dan `StateProvider` dipindah ke `package:flutter_riverpod/legacy.dart`. Semua provider di aplikasi masih memakai pola ini, jadi import-nya ditambahkan di 11 file. Perilaku provider tidak berubah. Migrasi ke `Notifier`/`AsyncNotifier` bisa dilakukan bertahap di issue lain.
  - **Retry otomatis dimatikan** lewat fungsi `noProviderRetry` di `ProviderScope` (aplikasi) dan `ProviderContainer` (test).
    - Riverpod 3 secara default mengulang provider yang gagal sampai 10 kali dengan jeda yang makin panjang.
    - Aplikasi ini sudah punya tombol "Coba Lagi" di setiap layar, dan banyak error (mis. 401 token kedaluwarsa) tidak akan sembuh dengan diulang. Retry otomatis justru membuat loading lebih lama sebelum error tampil dan menambah request ke server.
    - Dengan `noProviderRetry`, error langsung tampil seperti di Riverpod 2.
  - **Perbaikan crash kecil**: `InvoiceDetailNotifier.loadInvoiceDetail` sekarang mengecek `mounted` sebelum dan sesudah request. Sebelumnya, jika pengguna menutup layar detail invoice atau provider di-refresh saat masih loading, notifier yang sudah di-dispose mencoba mengubah state dan melempar `StateError`. Riverpod 3 lebih ketat soal ini, sehingga bug yang sebelumnya diam sekarang muncul.
  - **Test**: helper test (`pumpApp`, `containerSiap`) ikut memakai `noProviderRetry`, dan ada test baru "InvoiceDetailNotifier setelah dispose tidak melempar".

#### [deb02b7] - upgrade dependency #17 - 9 Des 2026 14:28

- **Komponen yang Berubah**:
  - `pubspec.yaml`, `pubspec.lock`
  - `lib/services/account_storage_service.dart`
  - `macos/Flutter/GeneratedPluginRegistrant.swift`
  - `android/.gitignore`
- **Deskripsi Perubahan & Fungsi**:
  - Upgrade manual dengan Flutter versi proyek (bukan lewat Dependabot):

    | Package                  | Sebelum | Sesudah | Catatan                                              |
    | ------------------------ | ------- | ------- | ---------------------------------------------------- |
    | `flutter_secure_storage` | 9.2.4   | 10.3.4  | Mayor; penyimpanan token Android berganti algoritma  |
    | `share_plus`             | 12.0.2  | 13.3.1  | Mayor; API yang dipakai aplikasi tidak berubah        |
    | `package_info_plus`      | 9.0.1   | 10.2.2  | Mayor; API yang dipakai aplikasi tidak berubah        |
    | `geolocator`             | 14.0.2  | 14.1.2  | Minor                                                |

  - **Migrasi penyimpanan token (Android)**:
    - `flutter_secure_storage` 9 menyimpan token di `EncryptedSharedPreferences`, yang sudah deprecated oleh Google.
    - Versi 10 memakai cipher RSA-OAEP + AES-GCM dengan kunci di Android Keystore. Token lama dipindahkan **otomatis** saat pertama kali dibaca (`migrateOnAlgorithmChange`, default aktif).
    - Opsi `migrateWithBackup: true` ditambahkan supaya data disalin dulu sebelum dipindah. Jika aplikasi tertutup di tengah migrasi, token tidak hilang dan pengguna tidak ter-logout.
    - iOS tetap memakai Keychain (`first_unlock`), tidak ada perubahan.
  - **Catatan untuk upgrade berikutnya** (ditulis juga di kode): **jangan** langsung naik ke versi 11. Versi 11 tidak bisa membaca data versi 9 sama sekali, jadi pengguna yang melompati rilis v10 akan ter-logout. Naik ke 11 hanya setelah rilis dengan v10 sudah dipakai mayoritas pengguna.
  - Folder `android/build/` masuk `.gitignore`.

#### [dd2bb76] - konfigurasi platform #17 - 9 Des 2026 14:28

- **Komponen yang Berubah**:
  - `lib/screens/transaction/payment_success/payment_success_details.dart`
  - `lib/services/invoice_api_service.dart`
  - `android/app/build.gradle.kts`
  - `android/app/src/main/AndroidManifest.xml`
  - `android/app/src/main/res/values/strings.xml` (dihapus)
  - `ios/Runner/Info.plist`, `ios/Podfile`, `ios/Podfile.lock`, `ios/Runner.xcodeproj/project.pbxproj`, `ios/Flutter/AppFrameworkInfo.plist`
  - `.github/workflows/release.yml`, `README.md`
  - `pubspec.yaml` (+ `gal` 2.3.3), plugin registrant macOS/Windows
  - `test/unit/services/invoice_api_service_test.dart`, `test/widget/transaction/payment_success_test.dart`
- **Deskripsi Perubahan & Fungsi**:
  - **Bug QR Code (unduh QR pembayaran)**:
    - *Sebelum*: QR disimpan ke folder privat aplikasi (Android: `Android/data/.../files/Downloads`, iOS: folder Documents aplikasi). File ini tidak muncul di galeri, tidak bisa dibuka dari aplikasi bank/e-wallet untuk scan QRIS, dan di Android 11+ bahkan tidak bisa dibuka lewat file manager biasa. Dialog sukses juga menampilkan path placeholder `com.yourapp`.
    - *Sesudah*: QR disimpan ke **galeri foto** memakai package `gal` (iOS: Photos, Android: folder Pictures lewat MediaStore). Nama file `RingNet_QR_<timestamp>.png`.
    - *Izin*: hanya diminta jika memang dibutuhkan (iOS, dan Android 10 ke bawah). Android 11+ tidak menampilkan dialog izin sama sekali. Jika izin sudah ditolak permanen, pengguna diarahkan ke Pengaturan karena iOS tidak menampilkan dialog sistem lagi setelah ditolak sekali.
    - *Pesan error* sekarang jelas per kasus (izin ditolak, penyimpanan penuh, dll.) dan tidak lagi menampilkan pesan exception mentah ke pengguna.
    - ±150 baris kode izin dan simpan file manual dihapus.
  - **Unduh invoice di Android 10–12**:
    - *Sebelum*: kode membandingkan nilai dari native (`Build.VERSION.SDK_INT`, mis. 29–33) dengan angka `13` seolah-olah itu nomor versi Android. Jika nilai gagal dibaca, fallback-nya `12`, yang membuat semua perangkat memakai cara lama.
    - *Sesudah*: MediaStore dipakai mulai **API 29 (Android 10)**, tanpa izin storage. Cara lama (tulis langsung ke folder Download, butuh izin) hanya untuk Android 9 ke bawah, dan dipakai juga sebagai fallback aman jika versi gagal dibaca.
  - **Izin Android dirapikan** (mengurangi izin yang terlihat di Play Store):
    - `WRITE_EXTERNAL_STORAGE` dibatasi `maxSdkVersion="29"`, karena hanya dipakai Android 10 ke bawah.
    - `READ_EXTERNAL_STORAGE` dihapus, karena aplikasi tidak membaca file milik aplikasi lain.
    - Komentar `ACCESS_BACKGROUND_LOCATION` dihapus, ditambah catatan bahwa izin ini butuh justifikasi khusus di Play Console dan tidak boleh ditambahkan.
  - **API key Google Maps tidak lagi di-commit**:
    - `strings.xml` berisi key dihapus dari repo.
    - `build.gradle.kts` membaca key dari `android/local.properties` (lokal, sudah di-ignore git) atau environment variable `GOOGLE_MAPS_API_KEY` (CI), lalu memasukkannya ke manifest lewat `manifestPlaceholders`.
    - Workflow rilis meneruskan secret `GOOGLE_MAPS_API_KEY` dan memberi peringatan jika kosong. Tanpa key, build tetap jalan; peta saat ini hanya dipakai di alur registrasi yang belum aktif.
    - README diperbarui: cara mengisi key lokal, daftar secret, dan aturan pembatasan key di Google Cloud Console.
  - **Konfigurasi iOS**:
    - `NSAllowsArbitraryLoads` dan `NSAllowsArbitraryLoadsInWebContent` dihapus, sehingga App Transport Security aktif dan semua koneksi wajib HTTPS. Semua URL API di `ApiConfig` sudah HTTPS. Halaman pembayaran kartu kredit di WebView perlu dicek manual, karena jika gateway mengarahkan ke URL `http://`, halaman itu sekarang akan diblokir.
    - Teks izin diganti ke Bahasa Indonesia dan disesuaikan dengan pemakaian sebenarnya (lokasi & kamera untuk pendaftaran layanan, galeri untuk simpan QR). Teks generik bahasa Inggris seperti "This app needs access to location" berisiko ditolak saat review App Store.
    - `NSPhotoLibraryAddUsageDescription` ditambahkan. Key ini wajib ada sebelum aplikasi boleh menyimpan ke Photos; tanpa key ini iOS menghentikan aplikasi saat izin diminta.
    - Key lokasi "Always" tetap ada karena `geolocator` mereferensikan API tersebut (tanpa key ini App Store Connect bisa menolak build, ITMS-90683), dengan teks yang menegaskan lokasi hanya dipakai saat aplikasi dibuka.
    - Deployment target Xcode project dinaikkan 12.0 → 13.0 (Pods sudah 14.0), `MinimumOSVersion` lama dihapus dari `AppFrameworkInfo.plist`, dan ada catatan di `Podfile` soal makro izin `permission_handler`.
  - **Test baru**:
    - `INV-10`, `INV-10b`: API 29+ dan Android 10–12 (API 29–32) memakai MediaStore.
    - `INV-12`, `INV-13`: API < 29 meminta izin storage; jika ditolak, unduhan gagal dengan pesan yang jelas.
    - `INV-14`: versi Android tidak terbaca → fallback ke cara lama.
    - `W-PS-12`: akses galeri ada → PNG disimpan ke galeri.
    - `W-PS-13`: izin ditolak → dialog Pengaturan muncul, QR tidak disimpan.
    - `W-PS-14`: penyimpanan penuh → SnackBar dengan pesan yang jelas.

---

## 📢 Ringkasan Dampak Perubahan & Fungsionalitas Baru

| Issue | Judul                                              | Dampak Utama                                                                                                                                   |
| ----- | -------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| #17   | Fix Bug QR Code & Update Configuration Ios Android | QR pembayaran tersimpan ke galeri, unduh invoice Android 10–12 tanpa izin storage, Riverpod 3 + upgrade dependency, API key & izin platform dirapikan |

### Kemampuan Baru Pengguna/Admin

- Pengguna bisa menyimpan QR pembayaran langsung ke galeri foto lalu memindainya dari aplikasi bank / e-wallet, tanpa harus screenshot.
- Pengguna Android 10–12 bisa mengunduh invoice tanpa diminta izin penyimpanan.
- Developer bisa build lokal tanpa API key Maps di repo; cukup isi `android/local.properties`.

### Bug Fix / Solusi Masalah

- QR code yang diunduh tidak muncul di galeri (tersimpan di folder privat aplikasi): diperbaiki.
- Pengecekan versi Android yang salah saat unduh invoice (API level dibandingkan dengan nomor versi): diperbaiki.
- `StateError` saat layar detail invoice ditutup di tengah loading: diperbaiki.
- Koneksi non-HTTPS di iOS tidak lagi diizinkan (App Transport Security aktif).

### Hasil Pengujian

- `flutter test` di `main` setelah merge: **581 lulus, 11 di-skip** (sebelumnya 576 lulus, 11 di-skip). Tambahan 5 test bersih dari commit hari ini. Ke-11 test yang di-skip masih bug lama yang belum diperbaiki (lihat `work-report/todo-list/00-unit-test.md` bagian 2).
- CI PR #18 lulus sebelum merge: job "Analyze & test" (format, analyze, test, coverage) 4m42s dan "Build APK (debug)" 12m18s.
- Belum diuji manual di perangkat fisik: migrasi token `flutter_secure_storage` 9 → 10 dan simpan QR di iOS. Keduanya sebaiknya dicek sebelum rilis berikutnya (lihat Tindak Lanjut).

### Menu/Fitur Baru

- Tidak ada menu baru. Tombol unduh QR di layar pembayaran sekarang menyimpan ke galeri.

### ⚠️ Tindak Lanjut

- **Rotate API key Google Maps.** Key lama **masih ada di riwayat git** (file `strings.xml` sebelum commit `dd2bb76`). Menghapusnya dari kode tidak menghapusnya dari history. Buat key baru di Google Cloud Console (dibatasi ke package `com.ringnet.myringnet` + SHA-1, hanya Maps SDK for Android), hapus key lama, lalu isi key baru di `android/local.properties` dan secret `GOOGLE_MAPS_API_KEY`.
- **Isi secret `GOOGLE_MAPS_API_KEY`** di GitHub sebelum alur registrasi diaktifkan; tanpa itu peta tidak tampil di build rilis.
- **Uji migrasi token sebelum rilis**: pasang versi Play Store saat ini, login dengan "Ingat saya", lalu update ke build baru (tanpa uninstall). Pengguna harus tetap login.
- **Uji simpan QR di iPhone** (izin galeri pertama kali, ditolak, lalu diizinkan lewat Pengaturan).
- **Uji pembayaran kartu kredit di iPhone** setelah App Transport Security aktif, untuk memastikan halaman gateway tidak terblokir.

---

## 📖 Informasi & Tutorial Singkat Fitur Utama

- **Penjelasan Fitur**: Simpan QR pembayaran ke galeri. Di layar pembayaran QRIS, tombol unduh QR merender QR menjadi gambar PNG lalu menyimpannya ke galeri foto lewat package `gal`. Di Android 11+ tidak ada dialog izin. Di iOS dan Android 10 ke bawah, aplikasi menjelaskan alasan izin dulu, baru meminta izin sistem. Jika izin sudah ditolak permanen, aplikasi menawarkan tombol **Buka Pengaturan**.
- **Langkah Penggunaan (Tutorial)**:
  1. Buka **Transaksi**, pilih tagihan yang belum dibayar, lalu pilih metode pembayaran **QRIS**.
  2. Di layar QR, ketuk tombol unduh QR. Jika muncul dialog, pilih **Berikan Izin**, lalu setujui izin sistem.
  3. Tunggu dialog sukses, lalu buka aplikasi bank / e-wallet dan pilih **Scan QR → ambil dari galeri**.
  4. Pilih gambar `RingNet_QR_...` dan selesaikan pembayaran.
  5. Jika izin pernah ditolak: ketuk **Buka Pengaturan** di dialog, aktifkan akses foto/galeri untuk RingNet, lalu kembali dan ulangi langkah 2.
- **Untuk developer (setup Maps lokal)**:
  1. Minta API key ke pemegang akses Google Cloud Console.
  2. Tambahkan baris `GOOGLE_MAPS_API_KEY=AIza...` di `android/local.properties`.
  3. Jalankan `flutter run`. Tanpa key, aplikasi tetap jalan tetapi peta di alur registrasi kosong.
