# 📝 Daily Work Report - Idham (2026-12-15)

## 📅 Laporan Harian - 15 Desember 2026

---

## 🌿 Branch: `issue-21`

### 📌 Informasi Issue

- **Nomor:** #21
- **Judul:** [Fix Bug] Helper & Lint
- **Status Branch:** Sudah di-push ke `origin/issue-21`. Issue masih **OPEN**, belum ada Pull Request, CI belum pernah jalan di branch ini.
- **Latar Belakang:** Lanjutan pekerjaan kemarin (helper format & kontak, commit `96689bb`). Hari ini mengerjakan **poin 6 audit** (`work-report/todo-list/00-audit-perbaikan-proyek.md`): aturan lint proyek masih bawaan `flutter_lints`, sehingga beberapa jenis bug umum di Flutter tidak terdeteksi. Contohnya Future yang lupa di-await, cast implisit dari `dynamic`, dan pemanggilan method pada `dynamic`. Padahal kode banyak memakai `async`/`await` dan parsing JSON dari API.

---

### 📅 Rincian Commit

#### [b1b9c9d] - aturan lint #21 - 15 Desember 2026, 14:09

**Ukuran:** 60 file berubah, +888 / −729 baris (52 file `lib/`, 7 file `test/`, 1 `analysis_options.yaml`).

##### A. Aturan lint baru (`analysis_options.yaml`)

| Aturan | Jenis | Yang dicegah |
|---|---|---|
| `strict-casts: true` (analyzer) | Bug | Cast implisit dari `dynamic`, mis. `String nama = json['name'];` |
| `use_build_context_synchronously` | Bug | `context` dipakai setelah `await` tanpa cek `mounted` |
| `unawaited_futures` | Bug | Future yang lupa di-await, sehingga error-nya lolos dari `try/catch` |
| `cancel_subscriptions` | Bug | `StreamSubscription` yang tidak di-cancel |
| `close_sinks` | Bug | `StreamController` yang tidak di-close |
| `avoid_dynamic_calls` | Bug | Memanggil method/field langsung pada nilai `dynamic` |
| `prefer_const_constructors` | Gaya/performa | Widget yang bisa `const` tapi dibuat ulang tiap build |
| `prefer_const_declarations` | Gaya/performa | Variabel konstan yang tidak ditandai `const` |
| `prefer_final_locals` | Gaya | Variabel lokal yang tidak pernah diubah tapi tidak `final` |

Komentar bawaan template Flutter (bahasa Inggris) diganti dengan penjelasan singkat dalam bahasa Indonesia, termasuk cara menonaktifkan aturan per baris (`// ignore: nama_aturan` + alasan).

##### B. Perbaikan temuan

Setelah aturan aktif, `flutter analyze` menghasilkan **686 temuan**. Semuanya diperbaiki dalam commit yang sama:

| Aturan | Temuan | Cara perbaikan |
|---|---|---|
| `prefer_const_constructors`, `prefer_const_declarations`, `prefer_final_locals` | 422 | Otomatis dengan `dart fix --apply` (325 perbaikan di 38 file), sisanya manual |
| `strict-casts` | ± 160 | Cast eksplisit, mis. `json['name'] as String? ?? ''` |
| `avoid_dynamic_calls` | 106 | Parameter layar yang tadinya tanpa tipe diberi tipe; body respons di-cast ke `Map<String, dynamic>` atau lewat helper `asJsonMap()` |
| `unawaited_futures` | 29 | Dibungkus `unawaited(...)` untuk dialog, navigasi, dan animasi yang memang tidak perlu ditunggu |

Contoh perubahan di model (`lib/models/service_model.dart`):

```dart
// Sebelum
name: json['name'] ?? '',
price: json['price'] ?? 0,
usage: Usage.fromJson(json['usage'] ?? {}),

// Sesudah
name: json['name'] as String? ?? '',
price: json['price'] as int? ?? 0,
usage: Usage.fromJson(json['usage'] as Map<String, dynamic>? ?? {}),
```

Perilakunya sama: cast implisit dulu juga gagal saat runtime jika tipenya salah. Bedanya, sekarang tipe yang diharapkan tertulis jelas di kode.

##### C. Komponen yang berubah

| Kelompok | File | Perubahan utama |
|---|---|---|
| Konfigurasi | `analysis_options.yaml` | 8 aturan lint + `strict-casts` |
| Helper | `lib/utils/json_utils.dart` **[NEW]** | `asJsonMap(Object? data)`: mengembalikan map JSON, atau `null` jika body bukan map |
| Model (5) | `auth_model`, `payment_model`, `service_model`, `transaction_model`, `user_model` | Cast eksplisit di semua `fromJson` |
| Provider | `auth_provider.dart` | Error `clearActiveAccount` di storage sekarang ditangkap dan dicatat ke log (lihat bagian Bug Fix) |
| Service (11) | `auth_service`, `payment_service`, `user_service`, `transaction_service`, `invoice_api_service`, `pdf_service`, `service_service`, `ticket_service`, `version_service`, `account_storage_service`, `image_type_utils` | Body respons di-cast; body error lewat `asJsonMap()`; `unawaited(...)` |
| Layar auth (9) | `splash_screen`, `screen_login`, `screen_register`, `screen_verifikasi`, `screen_identitas`, `screen_alamat`, `screen_produk`, `registration_flow`, `comingsoon` | `unawaited` untuk navigasi/animasi, `const` |
| Layar lain (17) | home, profile, service, ticket, transaction (termasuk `payment_success`, `credit_card_webview_screen`) | Parameter diberi tipe, `const`, `final` |
| Widget (4) | `bottom_nav_bar`, `location_picker_screen`, `location_picker_widget`, `step_progress_indicator` | `const`, `final`, `unawaited` |
| Test (7) | `service_model_test`, `transaction_model_test`, `account_storage_service_test`, `auth_service_test`, `service_service_test`, `location_utils_test`, `bottom_nav_bar_test` | Menyesuaikan `strict-casts` (cast fixture JSON) dan `const` |

Hitungan baris baru di diff: ± 101 cast eksplisit (`as String?`, `as Map<...>`, dll.), 28 `unawaited(...)`, 14 pemakaian `asJsonMap()`.

##### D. Perubahan yang perlu dicatat

- **`auth_service.dart`**: `_extractToken` dan `_extractUserId` sekarang menerima map body (dan `headers`), bukan objek `Response`. Body login di-cast sekali di awal (`response.data as Map<String, dynamic>`).
- **`invoice_api_service.dart`**: penyimpanan PDF lewat MediaStore (Android 10+) memakai `invokeMapMethod<String, dynamic>`, karena hasil MethodChannel bertipe `Map<Object?, Object?>`, bukan `Map<String, dynamic>`.
- **`location_picker_widget.dart`**: `_controller?.animateCamera(...)` diganti cek `null` eksplisit + `unawaited(...)`.
- **Hanya satu `// ignore`** di seluruh proyek, di `image_type_utils.dart` (`unawaited_futures`). Future yang dihapus dari cache adalah pemanggilan itu sendiri, jadi memang tidak boleh ditunggu.
- Aturan `use_build_context_synchronously`, `cancel_subscriptions`, dan `close_sinks` aktif tapi tidak menemukan masalah baru. Cek `mounted` sudah ditambahkan di pekerjaan sebelumnya.

---

## 📢 Ringkasan

| Item | Hasil |
|---|---|
| Commit hari ini | 1 (`b1b9c9d`) |
| Aturan lint baru | 8 aturan + `strict-casts` |
| Temuan awal | 686 |
| Temuan sekarang | 0 (`flutter analyze`: No issues found!) |
| File berubah | 60 (+888 / −729) |
| File baru | `lib/utils/json_utils.dart` |
| `// ignore` yang dipakai | 1 |
| Poin audit selesai | Poin 6 (Aturan lint masih bawaan) |

### ✨ Kemampuan Baru

- **Lint yang lebih ketat**: Future yang lupa di-await, cast implisit dari `dynamic`, dan pemanggilan pada `dynamic` sekarang ketahuan saat `flutter analyze`. Di CI, langkah analyze akan gagal jika ada kode baru yang melanggar.
- **Helper `asJsonMap()`** untuk membaca body respons dengan aman tanpa memanggil method pada `dynamic`.

### 🐛 Bug Fix

1. **Error storage saat menghapus akun aktif tidak tertangkap** (`SavedAccountsNotifier.clearActiveAccount`).
   - **Sebelum:** penulisan ke storage tidak di-await, sehingga jika gagal, error-nya lolos dari `try/catch` dan menjadi uncaught error.
   - **Sesudah:** error ditangkap lewat `onError` dan dicatat ke log. Penulisan tetap tidak ditunggu, karena state di memori sudah benar.
2. **Body error non-JSON menimbulkan `TypeError` di dalam `catch`** (`user_service.dart`, `payment_service.dart`).
   - **Sebelum:** body error langsung diakses dengan `data['message']`. Jika server mengirim teks/HTML (mis. halaman error 502 dari proxy), aksesnya sendiri melempar `TypeError`.
   - **Sesudah:** lewat `asJsonMap()`, yang mengembalikan `null` untuk body non-map. Yang tampil ke pengguna adalah pesan bawaan, mis. "Gagal mengubah password" atau "Server error".

### 🧪 Hasil Pengujian

| Pemeriksaan | Hasil |
|---|---|
| `flutter analyze` | ✅ No issues found! |
| `flutter test` | ✅ 602 lulus, 10 di-skip (sama dengan kemarin, tidak ada test yang rusak) |
| CI GitHub Actions | ⏳ Belum jalan. CI hanya jalan untuk PR dan push ke `main`, dan PR untuk issue #21 belum dibuat. |

### 📱 Menu/Fitur Baru

Tidak ada perubahan tampilan atau menu. Perubahan hari ini bersifat internal (kualitas kode).

---

## ⚠️ Tindak Lanjut

1. **Buat Pull Request `issue-21` → `main`** (commit `96689bb` + `b1b9c9d`), supaya CI berjalan dengan aturan lint baru.
2. **Uji manual di perangkat**, terutama bagian yang alur datanya berubah:
   - Login, termasuk login dengan "Ingat saya" (`_extractToken` / `_extractUserId` berubah).
   - Logout / ganti akun (`clearActiveAccount`).
   - Unduh PDF invoice di Android 10+ (MediaStore lewat `invokeMapMethod`).
   - Ubah password dengan password lama yang salah (pesan error dari server lewat `asJsonMap`).
   - Pilih lokasi di peta saat registrasi (tombol "lokasi saya", animasi kamera).
   - Splash screen → login/home (animasi dan navigasi kini `unawaited`).
3. **Perhatikan crash `TypeError` setelah rilis.** Cast eksplisit tidak mengubah perilaku, tapi jika ada field API yang tipenya berbeda dari asumsi (mis. `price` dikirim sebagai string), error-nya kini muncul di baris cast. Belum ada crash reporting (poin 7 audit), jadi sebaiknya dikerjakan berikutnya.
4. **Komentar di `formatters.dart`** masih menyebut 13 daftar nama bulan; hasil hitung dari diff kemarin adalah 15.

---

## 📖 Informasi & Tutorial

### Menjalankan lint

```bash
flutter analyze          # cek semua temuan
dart fix --dry-run       # lihat temuan yang bisa diperbaiki otomatis
dart fix --apply         # perbaiki otomatis (const, final, dll.)
```

### Pola yang dipakai sekarang

```dart
// 1. Baca field JSON: selalu cast eksplisit
final nama = json['name'] as String? ?? '';
final detail = json['detail'] as Map<String, dynamic>?;

// 2. Baca body error yang belum tentu JSON
import 'package:ringnet_app/utils/json_utils.dart';
final pesan = asJsonMap(e.response?.data)?['message']?.toString()
    ?? 'Terjadi kesalahan';

// 3. Future yang sengaja tidak ditunggu: bungkus unawaited (import 'dart:async')
unawaited(Navigator.of(context).push(...));

// 4. Future yang tidak ditunggu tapi bisa gagal: tangkap error-nya
unawaited(simpanKeStorage().then<void>((_) {}, onError: (Object e) {
  logDebug('❌ Gagal simpan: $e');
}));
```

### Jika lint perlu dimatikan

Matikan hanya di baris yang perlu dan tulis alasannya. Jangan menghapus aturan dari `analysis_options.yaml`.

```dart
// ignore: unawaited_futures, <alasan kenapa memang tidak di-await>
```
