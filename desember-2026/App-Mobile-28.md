# 📝 Daily Work Report - Idham (2026-12-28)

## 📅 Laporan Harian - 28 Desember 2026

---

## 🌿 Branch: `issue-22`

### 📌 Informasi Issue

- **Nomor:** #22
- **Judul:** [Fix Bug] Crash dan Error
- **Status Branch:** Branch `issue-22` dibuat di atas `issue-21` (berisi 4 commit di atas `main`: 2 commit #21 + 2 commit hari ini). **Belum di-push**: `origin/issue-22` masih sama dengan `main` (local *ahead 4*). Issue masih **OPEN**, belum ada Pull Request, CI belum jalan.
- **Latar Belakang:** Mengerjakan dua poin audit berikutnya (`work-report/todo-list/00-audit-perbaikan-proyek.md`):
  - **Poin 7 – Crash di produksi tidak terlaporkan.** `reportFatalError()` di build release hanya menulis ke `dart:developer log`, yang tidak bisa dilihat tim. Crash di HP pelanggan baru ketahuan jika pelanggan melapor.
  - **Poin 8 – Jenis error ditentukan dari mencocokkan teks pesan.** Layar login, `ServiceNotifier`, dan `AuthEventService.classifyError` menentukan jenis error dengan `error.toString().toLowerCase().contains('500')` dan sejenisnya. Akibatnya pesan seperti "INV-5001 gagal" bisa dianggap error server, dan pesan berbahasa Indonesia tidak dikenali sama sekali.

---

### 📅 Rincian Commit

#### [a5052fb] - crash reporting #22 - 28 Desember 2026

**Ukuran:** 15 file berubah, +463 / −46 baris.

##### Komponen yang Berubah

| File | Perubahan |
|---|---|
| `lib/common/crash_reporting.dart` **[NEW]** | Inisialisasi Sentry, pengiriman crash, penyamaran data sensitif, dan `pasangPenangkapError()` |
| `lib/common/app_logger.dart` | `typedef CrashReporter` + variabel `crashReporter`; `reportFatalError()` meneruskan error ke sana (dibungkus `try/catch`) |
| `lib/main.dart` | Handler `FlutterError.onError` dan `PlatformDispatcher.onError` dipindah ke `pasangPenangkapError()`; panggil `initCrashReporting()` lebih dulu |
| `lib/screens/profile/privacy_policy_screen.dart` | Menyebut laporan crash di data yang dikumpulkan dan kegunaannya; tanggal diperbarui ke 28 Desember 2026 |
| `pubspec.yaml` / `pubspec.lock` | `sentry_flutter: ^9.30.2`, dev `sentry_dart_plugin: ^3.9.0`, konfigurasi `sentry:` untuk upload simbol |
| `.github/workflows/release.yml` | DSN dimasukkan lewat `--dart-define`, obfuscation map disimpan, langkah baru **Upload simbol ke Sentry** (`continue-on-error`) |
| `README.md` | Bagian baru "Crash reporting (Sentry)" + 4 secret baru di tabel |
| `linux/`, `macos/`, `windows/` (generated) | Registrasi plugin Sentry (otomatis dari `flutter pub get`) |
| `test/unit/common/crash_reporting_test.dart` **[NEW]** | CRS-01, CRS-01b, CRS-01c, CRS-02, CRS-02b |
| `test/widget/app/error_handler_test.dart` **[NEW]** | CRS-03, CRS-03b, CRS-03c |

##### Deskripsi

- **Sentry dipilih** karena cukup satu DSN saat build, tanpa project Firebase dan file konfigurasi per platform. `sentry_flutter` 10 belum bisa dipakai karena ditahan dependency lain.
- **Tanpa `SENTRY_DSN`, tidak ada data yang dikirim.** `initCrashReporting()` langsung keluar, dan `reportFatalError()` berperilaku sama seperti sebelumnya. Jadi build debug dan build lokal tidak mengirim apa pun.
- **Privasi:** `sendDefaultPii = false`, breadcrumb dari `print` dimatikan, dan semua pesan error, breadcrumb, serta `reason` disamarkan lewat `samarkanDataSensitif()` sebelum dikirim:

  | Data | Diganti jadi |
  |---|---|
  | `token=...`, `password: ...`, `Authorization`, `api_key`, dll. | `[rahasia]` |
  | JWT (`eyJ...`), `Bearer ...`, string acak ≥ 24 karakter | `[token]` |
  | Email | `[email]` |
  | Nomor ≥ 8–10 digit (telepon, NIK, VA, kartu) | `[nomor]` |
  | Potongan body di `FormatException` | dibuang |

  Kode berawalan huruf seperti `INV-2025-0801` sengaja dibiarkan karena berguna untuk debug.
- **Tidak terkirim dua kali:** `pasangPenangkapError()` dipasang setelah Sentry init, sehingga menggantikan handler bawaan Sentry. Semua jalur error tetap bermuara di `reportFatalError()`.
- **Error `silent`** dari Flutter (mis. gambar gagal dimuat) tidak dilaporkan, tapi tetap ditampilkan di konsol.
- **`release.yml`:** build AAB diberi `--dart-define=SENTRY_DSN` dan `--save-obfuscation-map`. Simbol debug dan obfuscation map diunggah ke Sentry supaya stack trace dari build yang di-obfuscate bisa dibaca. Jika secret belum diisi, rilis tetap jalan dengan peringatan `::warning::`.

---

#### [30cd495] - error bertipe #22 - 28 Desember 2026

**Ukuran:** 10 file berubah, +349 / −198 baris.

##### Komponen yang Berubah

| File | Perubahan |
|---|---|
| `lib/services/login_exception.dart` **[NEW]** | `enum LoginFailure` (invalidCredentials, forbidden, tooManyAttempts, network, server, unknown) + `class LoginException` |
| `lib/services/auth_service.dart` | `login()` selalu melempar `LoginException` lewat `_toLoginException()`, stack trace asli dipertahankan (`Error.throwWithStackTrace`); pesan error tidak lagi memuat isi body respons |
| `lib/screens/auth/screen_login.dart` | Rantai `if (errorString.contains(...))` (± 20 kata kunci) diganti `switch` pada `LoginFailure` |
| `lib/services/auth_event_service.dart` | `classifyError()` memakai tipe error dan status code; interface baru `TypedApiError`; helper `typeFromStatusCode()` |
| `lib/services/service_service.dart` | `ServiceException` mengimplementasikan `TypedApiError` (field `errorType`); error koneksi/timeout diberi `networkError`; `sendTimeout` ikut ditangani |
| `lib/providers/service_provider.dart` | Pengecekan teks `'401'`/`'unauthorized'` dihapus di 3 tempat (muat layanan, ajukan perubahan, batalkan perubahan) |
| `test/unit/services/auth_service_test.dart` | LEX-01 (menggantikan AS-05) |
| `test/widget/auth/login_screen_test.dart` | LEX-02..05b (menggantikan W-LG-09..11) |
| `test/unit/services/auth_event_service_test.dart` | EVT-06, EVT-07 disesuaikan |
| `test/unit/providers/service_provider_test.dart` | LEX-06, LEX-06b |

##### Deskripsi

Sebelum vs sesudah di layar login:

| Penyebab | Sebelum | Sesudah |
|---|---|---|
| 400 / 401 | "Username atau password salah" | Sama |
| 403 | Bergantung teks pesan (biasanya "Login gagal, periksa kembali data Anda") | **"Akun Anda tidak memiliki akses. Hubungi customer service RingNet."** |
| 429 | Bergantung teks pesan | **"Terlalu banyak percobaan login. Coba lagi nanti."** |
| Tanpa koneksi / timeout | Overlay tanpa koneksi (jika teksnya cocok) | Overlay tanpa koneksi (dari tipe `DioException`) |
| 5xx | Overlay server error (jika teksnya memuat "500" dst.) | Overlay server error (dari status code) |
| Pesan yang kebetulan memuat angka/kata kunci (mis. "INV-5001") | Bisa salah jadi server error / password salah | Tidak terpengaruh |

`AuthEventService.classifyError()`:

```dart
// Sebelum: dari teks
final msg = error.toString().toLowerCase();
if (msg.contains('500') || msg.contains('server error') ...) return serverError;

// Sesudah: dari tipe dan status code
if (error is TypedApiError) return error.errorType;
if (error is SocketException || error is TimeoutException ...) return networkError;
if (error is DioException) { /* tipe koneksi → networkError, status ≥ 500 → serverError, 404 → notFound */ }
```

Dampak di layar **Layanan**: error koneksi dan server dari `ServiceService` dulu terklasifikasi "tidak diketahui", karena pesannya berbahasa Indonesia ("Tidak ada koneksi internet") dan tidak cocok dengan kata kunci bahasa Inggris. Sekarang `ServiceException` membawa `errorType` sendiri, sehingga dialog yang tampil sesuai penyebabnya.

Di `ServiceNotifier`, sesi berakhir tidak lagi ditebak dari teks `'401'` di pesan error; cukup dari `statusCode == 401` yang sudah ditangani di service.

**Di luar cakupan:** `credit_card_webview_screen.dart` masih mencocokkan teks error URL. Dicatat untuk dikerjakan bersama poin 12 audit.

---

## 📢 Ringkasan

| Item | Hasil |
|---|---|
| Commit hari ini | 2 (`a5052fb`, `30cd495`) |
| File berubah | 25 (+812 / −244) |
| File baru | `crash_reporting.dart`, `login_exception.dart`, 2 file test |
| Dependency baru | `sentry_flutter` 9.30, `sentry_dart_plugin` 3.9 (dev) |
| Test baru / diganti | CRS-01..03 (8 test + kasus penyamaran), LEX-01..06 (menggantikan AS-05, W-LG-09..11), EVT-06/07 |
| Poin audit | 7 → **Sebagian** (kode selesai, menunggu Sentry & uji rilis); 8 → **Selesai** |

### ✨ Kemampuan Baru

- **Crash reporting ke Sentry** untuk build rilis yang diberi DSN, dengan penyamaran data pelanggan di perangkat sebelum dikirim.
- **Upload simbol otomatis** di workflow rilis, supaya stack trace dari build yang di-obfuscate bisa dibaca.
- **Error bertipe** (`LoginException`, `TypedApiError`) sebagai pola baru untuk menentukan jenis error.

### 🐛 Bug Fix

1. **Error koneksi/server di layar Layanan terklasifikasi "tidak diketahui"** karena pesannya berbahasa Indonesia. Sekarang terklasifikasi benar.
2. **Pesan error yang memuat angka atau kata kunci salah dianggap error server / password salah** (mis. "INV-5001"). Sekarang klasifikasi tidak bergantung teks.
3. **Login gagal karena 403 dan 429 menampilkan pesan umum.** Sekarang ada pesan khusus.
4. **Isi body respons ikut masuk pesan exception login** (`'Login gagal: ${response.data}'`). Sekarang hanya status code, sehingga tidak ikut tercetak di log atau terkirim ke laporan crash.

### 🧪 Hasil Pengujian

| Pemeriksaan | Hasil |
|---|---|
| `flutter analyze` | ✅ No issues found! |
| `flutter test` | ✅ 624 lulus, 10 di-skip (2 kali jalan berturut-turut) |
| CI GitHub Actions | ⏳ Belum jalan. Branch belum di-push dan belum ada PR. |

Catatan: pada percobaan pertama `flutter test` dilaporkan 1 test gagal (+623 −1, durasi 3m33s, jauh lebih lama dari biasanya ± 1 menit). Dua kali jalan ulang lulus semua, dan test yang gagal tidak bisa saya identifikasi dari output. Kemungkinan test yang bergantung waktu dan gagal saat mesin sedang berat, tapi belum dipastikan.

Perbandingan dengan sebelumnya: 602 lulus (15 Des) → 624 lulus (+22, termasuk test pengganti).

### 📱 Menu/Fitur Baru

- **Kebijakan Privasi:** poin baru "Laporan crash (jenis perangkat, versi aplikasi, dan detail error)" di data yang dikumpulkan, dan "Menemukan dan memperbaiki crash aplikasi" di kegunaan data. Tanggal pembaruan: 28 Desember 2026.
- **Layar Login:** pesan baru untuk akun tanpa akses (403) dan terlalu banyak percobaan (429).

---

## ⚠️ Tindak Lanjut

1. **Push branch `issue-22`** dan putuskan urutan PR. Branch ini berisi commit #21 juga, jadi PR #21 sebaiknya di-merge dulu (atau PR #22 sekaligus membawa #21).
2. **Siapkan Sentry** (oleh pemegang akses):
   - Buat project di Sentry, aktifkan **Prevent Storing of IP Addresses**.
   - Isi secret GitHub `SENTRY_DSN`, `SENTRY_AUTH_TOKEN`, `SENTRY_ORG`, `SENTRY_PROJECT` (lihat `README.md`).
3. **Uji crash di build rilis:** kirim crash uji coba dan pastikan muncul di dashboard dalam beberapa menit dengan stack trace terbaca. Ini kriteria selesai poin 7.
4. **Tinjau teks kebijakan privasi** bersama tim, lalu perbarui **Data safety** di Play Console (sekarang ada data crash yang dikirim).
5. **Uji manual login:** password salah, tanpa internet, server mati, serta 403/429 jika bisa disimulasikan dari backend.
6. **Perhatikan test yang gagal sekali** di percobaan pertama. Jika muncul lagi di CI, cari test-nya dengan `flutter test --reporter json`.
7. Crash native (Java/Swift) tidak melewati penyamaran `samarkanDataSensitif()`, hanya pengaturan `sendDefaultPii = false`.

---

## 📖 Informasi & Tutorial

### Menjalankan dengan crash reporting

```bash
# Tanpa DSN (default): crash hanya ke log, tidak ada yang dikirim
flutter run

# Dengan DSN (uji coba Sentry)
flutter run --release --dart-define=SENTRY_DSN=https://...@....ingest.sentry.io/...
```

### Pola error bertipe

```dart
// Service: lempar exception yang tahu jenisnya sendiri
throw ServiceException(
  ApiErrorMessages.noInternet,
  errorType: GeneralErrorType.networkError,
);

// Exception baru: implementasikan TypedApiError
class TicketException implements Exception, TypedApiError {
  @override
  final GeneralErrorType errorType;
  ...
}

// Layar/provider: tentukan dari tipe, jangan dari teks
final type = AuthEventService.classifyError(e);   // ✅
if (e.toString().contains('500')) { ... }          // ❌ jangan lagi
```

### Menambah aturan penyamaran

Tambahkan pasangan `(RegExp, pengganti)` ke `_aturanSamaran` di `lib/common/crash_reporting.dart`, lalu tambahkan kasusnya di grup `CRS-02b samarkanDataSensitif` (`test/unit/common/crash_reporting_test.dart`).
