# 📝 Daily Work Report - Idham (2026-12-14)

---

## 📅 Laporan Harian - 14 Desember 2026

---

## 🌿 Branch: `issue-21` — [Fix Bug] Helper & Lint

### 📌 Informasi Issue

- **Nomor Issue**: #21
- **Judul Issue**: [Fix Bug] Helper & Lint
- **Status Branch**: `Belum di-merge` (sudah di-push ke `origin/issue-21`, belum ada PR; issue masih OPEN)
- **Latar Belakang**:
  - Issue ini menindaklanjuti poin 5 di `work-report/todo-list/00-audit-perbaikan-proyek.md`, yaitu kode yang sama disalin berulang di banyak file.
  - Format Rupiah (regex yang sama persis) disalin **24 kali** dan daftar nama bulan **15 kali** di model, layar, dan service. Logika membuka WhatsApp, email, dan telepon juga disalin di dua layar.
  - Masalah utamanya bukan hanya jumlah baris. Setiap salinan bisa berubah sendiri-sendiri tanpa ketahuan: satu layar sudah menulis Agustus sebagai `Agt` sementara layar lain `Agu`, dan salinan kode WhatsApp di Pusat Bantuan memakai nomor yang tidak valid (bug B16).
  - Bagian "Lint" dari judul issue belum dikerjakan hari ini (lihat Tindak Lanjut).

### 📅 Rincian Commit

#### [96689bb] - helper format dan kontak #21 - 14 Des 2026 17:49

- **Komponen yang Berubah** (19 file, +577 / −604 baris):
  - `lib/utils/formatters.dart` [NEW]
  - `lib/utils/contact_launcher.dart` [NEW]
  - `test/unit/utils/formatters_test.dart` [NEW]
  - `test/unit/utils/contact_launcher_test.dart` [NEW]
  - `lib/models/payment_model.dart`, `service_model.dart`, `transaction_model.dart`
  - `lib/screens/home/screen_home.dart`
  - `lib/screens/service/screen_service.dart`
  - `lib/screens/transaction/invoice_detail_screen.dart`, `payment_method_screen.dart`, `screen_transaction.dart`, `screen_alltransaction.dart`
  - `lib/screens/transaction/payment_success/payment_success_details.dart`
  - `lib/screens/profile/help_center_screen.dart`
  - `lib/screens/auth/comingsoon.dart`
  - `lib/services/pdf_formatters.dart`, `service_service.dart`
  - `test/widget/profile/help_center_screen_test.dart`

##### A. Helper format (`lib/utils/formatters.dart`)

- **Fungsi yang tersedia**:

  | Fungsi | Contoh hasil | Dipakai untuk |
  | ------ | ------------ | ------------- |
  | `formatRupiah(150000)` | `Rp 150.000` | Semua nominal di layar dan model |
  | `formatAngka(150000)` | `150.000` | Angka tanpa "Rp" (dipakai format PDF) |
  | `formatTanggal(d)` | `1 Agu 2025` | Tanggal tagihan, tanggal transaksi, jatuh tempo |
  | `formatTanggalPanjang(d)` | `1 Agustus 2025` | Jatuh tempo versi panjang |
  | `formatBulanTahun(d)` | `Agustus 2025` | Judul periode di Beranda & Transaksi, pengelompokan riwayat |
  | `formatTanggalJam(d)` | `1 Agu 2025, 09:05` | Batas waktu pembayaran (Expired) |
  | `namaBulan`, `namaBulanSingkat` | `Januari` / `Jan` | Teks "Periode <bulan>" di kartu transaksi |

- **Keputusan desain**:
  - Angka memakai `NumberFormat('#,##0', 'id_ID')` dari package `intl` yang sudah ada, menggantikan regex `(\d{1,3})(?=(\d{3})+(?!\d))` yang disalin di mana-mana.
  - Nama bulan sengaja ditulis manual, bukan lewat `DateFormat(..., 'id_ID')`. `DateFormat` dengan locale butuh `initializeDateFormatting()` dipanggil dulu di `main.dart` dan di setiap test; jika lupa, aplikasi crash saat runtime. `NumberFormat` tidak butuh inisialisasi.
  - Singkatan bulan mengikuti gaya KBBI/CLDR (`Agu`, bukan `Agt`).
  - Rupiah negatif ditulis `-Rp 50.000` (tanda minus di depan), sesuai kebiasaan penulisan refund.

- **Contoh sebelum dan sesudah** (`payment_model.dart`):

  ```dart
  // Sebelum (disalin 24 kali)
  String get formattedTotal =>
      'Rp ${total.toString().replaceAllMapped(RegExp(r'(\d{1,3})(?=(\d{3})+(?!\d))'), (Match m) => '${m[1]}.')}';

  // Sesudah
  String get formattedTotal => formatRupiah(total);
  ```

- **Salinan yang diganti per file**:

  | File | Regex Rupiah | Daftar bulan | Catatan |
  | ---- | ------------ | ------------ | ------- |
  | `models/payment_model.dart` | 9 | 4 | Biaya admin, total, nominal dibayar, harga item, tanggal invoice/jatuh tempo |
  | `screens/transaction/invoice_detail_screen.dart` | 6 | 0 | Harga, diskon, subtotal, total; `_formatCurrency` dihapus |
  | `models/service_model.dart` | 3 | 0 | Harga produk & langganan |
  | `models/transaction_model.dart` | 1 | 1 | Total & jatuh tempo |
  | `screens/home/screen_home.dart` | 1 | 1 | Total tagihan bulan ini & judul periode |
  | `screens/transaction/screen_transaction.dart` | 1 | 2 | Total bulan ini, judul periode, "Periode <bulan>" |
  | `screens/transaction/payment_success/payment_success_details.dart` | 1 | 1 | Rincian biaya; `_formatCurrency` & `_formatExpiredDate` dihapus |
  | `screens/transaction/payment_method_screen.dart` | 1 | 0 | Nominal di pilihan metode bayar |
  | `services/service_service.dart` | 1 | 0 | Format harga dari service |
  | `screens/transaction/screen_alltransaction.dart` | 0 | 2 | Pengelompokan riwayat per bulan & "Periode <bulan>" |
  | `services/pdf_formatters.dart` | 0 (+1 loop manual) | 2 | Format nominal & tanggal di PDF |
  | `screens/service/screen_service.dart` | 0 | 1 | Tanggal langganan (dulu memakai `Agt`) |
  | **Total** | **24** (+1) | **15** | |

- **Tampilan tetap sama**: test `FMT-06` membandingkan hasil helper dengan salinan format lama untuk angka 0 sampai jutaan, ditambah 20 angka acak sampai ±2 miliar, dan setiap bulan Januari–Desember. Hasilnya identik, kecuali dua perbedaan yang disengaja:
  - Rupiah negatif (refund) dulu tampil `Rp -50.000`, sekarang `-Rp 50.000`.
  - Layar Layanan dulu menulis Agustus sebagai `Agt`, sedangkan layar lain `Agu`. Sekarang semua layar memakai `Agu`.
  - Format PDF invoice/kwitansi tetap `Rp. 150.000` (dengan titik setelah Rp) dan tanggal `01 Agustus 2025`, seperti sebelumnya. Yang berubah hanya cara menghitungnya: loop manual pembalik string diganti `formatAngka()`.

##### B. Helper kontak (`lib/utils/contact_launcher.dart`)

- **Fungsi yang tersedia**:

  | Fungsi | Kegunaan |
  | ------ | -------- |
  | `nomorInternasional(phone)` | `'+62 878 3998 8767'` / `'087839988767'` → `'6287839988767'` |
  | `whatsAppAppUri`, `whatsAppWebUri` | `whatsapp://send?phone=62…` dan `https://wa.me/62…` |
  | `phoneUri(phone)` | `tel:+62…` |
  | `emailUri`, `gmailWebUri` | `mailto:` dengan subjek & isi ter-encode, dan fallback Gmail web |
  | `openWhatsApp(phone)` | Aplikasi WhatsApp, fallback ke wa.me |
  | `openEmail(...)`, `openPhone(phone)` | Aplikasi email / telepon bawaan |
  | `openUrl(url)`, `openUri(uri)` | Buka URL di browser; `false` jika gagal, tidak melempar exception |
  | `openAppOrWeb(app, web)` | Coba aplikasi dulu, lalu versi web; hasil `HasilBuka.aplikasi` / `web` / `gagal` |

- **Keputusan desain**:
  - Helper **tidak menampilkan UI**. Hasilnya dikembalikan sebagai `HasilBuka` atau `bool`, sehingga setiap layar tetap bebas memilih snackbar atau dialog alternatif sendiri, dan helper bisa dites tanpa widget.
  - Aplikasi tujuan (`whatsapp://`, `instagram://`, `geo:`) langsung dicoba tanpa `canLaunchUrl`. Tanpa izin `QUERY_ALL_PACKAGES` (yang dibatasi ketat oleh Play Store), `canLaunchUrl` di Android bisa selalu `false` walau aplikasinya terpasang.
  - Semua exception dari `url_launcher` ditangkap di `openUri` dan dicatat lewat `logDebug`, sehingga layar tidak perlu `try/catch` sendiri.

- **Layar yang dipindah ke helper**:
  - `help_center_screen.dart` (Profil → Pusat Bantuan): tombol WhatsApp, Telepon, dan Email. Fungsi privat `_launchWhatsApp`, `_launchPhone`, `_launchEmail`, `_launchUrl` (±110 baris) diganti `_hubungiWhatsApp`, `_hubungiTelepon`, `_hubungiEmail` yang hanya mengurus snackbar & dialog.
  - `comingsoon.dart` (layar pendaftaran "segera hadir"): tombol WhatsApp, Email, Instagram, dan Maps. ±180 baris `try/catch` bertingkat diganti `openWhatsApp`, `openEmail`, dan `openAppOrWeb`. Dialog alternatif sekarang mengecek `mounted` dulu, sehingga tidak error jika pengguna sudah meninggalkan layar saat aplikasi tujuan gagal dibuka.

##### C. Bug B16 — tombol WhatsApp & telepon di Pusat Bantuan

- *Sebelum*: nomor helpdesk disimpan sebagai `'+62 878 3998 8767'` (dengan `+` dan spasi) dan langsung dimasukkan ke URL:
  - WhatsApp: `https://wa.me/+62%20878%203998%208767`. Format ini tidak dikenali WhatsApp, jadi chat helpdesk tidak terbuka.
  - Telepon: `tel:+62%20878%203998%208767`.
  - "Copy Nomor" menyalin `++62 878 3998 8767` (tanda `+` ganda, karena kode menambahkan `+` di depan nomor yang sudah diawali `+`).
- *Sesudah*:
  - WhatsApp: `https://wa.me/6287839988767` (dan `whatsapp://send?phone=6287839988767`).
  - Telepon: `tel:+6287839988767`.
  - "Copy Nomor" menyalin `+62 878 3998 8767`.
- Test widget B16 yang sebelumnya di-skip sekarang aktif dan lulus, dan ekspektasi test telepon diperbarui ke URL yang benar.

##### D. Test baru

- **`formatters_test.dart`** (sesuai plan `00-unit-test.md` bagian 12.1):
  - `FMT-01`: Rupiah umum (`0`, `999`, `1.000`, `150.000`, `1.250.000`, `1.000.000.000`).
  - `FMT-02`: Rupiah negatif untuk refund, tanda minus di depan.
  - `FMT-03`: nilai `double` dibulatkan ke rupiah terdekat.
  - `FMT-04`: tanggal singkat.
  - `FMT-05`: tanggal panjang, bulan-tahun, dan tanggal-jam (jam & menit dua digit).
  - `FMT-06`: hasil helper sama dengan format lama (lihat bagian A).
- **`contact_launcher_test.dart`**:
  - `CL-01`: `nomorInternasional` untuk format `+62` dengan spasi, diawali `0`, dan yang sudah `62`.
  - `CL-02`: URL WhatsApp dan telepon hanya berisi digit.
  - `CL-03`: subjek dan isi email dengan karakter khusus ter-encode dengan benar.
  - `CL-04`: `openWhatsApp` untuk tiga kasus: aplikasi tersedia, aplikasi tidak ada (fallback wa.me), dan keduanya gagal.
  - `CL-05`: `openEmail`, `openPhone`, `openUrl` mengembalikan hasil yang benar.
  - `CL-06`: URL tidak valid tidak melempar exception.

---

## 📢 Ringkasan Dampak Perubahan & Fungsionalitas Baru

| Issue | Judul                   | Dampak Utama                                                                                                                  |
| ----- | ----------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| #21   | [Fix Bug] Helper & Lint | 39 salinan format Rupiah/bulan diganti 1 helper, helper kontak bersama, tombol WhatsApp & telepon di Pusat Bantuan diperbaiki |

### Kemampuan Baru Pengguna/Admin

- Pengguna bisa menghubungi helpdesk lewat tombol WhatsApp dan Telepon di **Profil → Pusat Bantuan**; sebelumnya nomor yang dikirim ke WhatsApp tidak valid.
- Bagi developer: format Rupiah dan tanggal cukup memanggil `formatRupiah()` / `formatTanggal()` dari `lib/utils/formatters.dart`, tanpa menyalin regex atau daftar bulan lagi. Jika suatu saat format harus diubah (mis. tanpa spasi setelah "Rp"), cukup ubah satu file.
- Layar baru yang butuh tombol "hubungi kami" cukup memanggil `openWhatsApp` / `openEmail` / `openPhone`.

### Bug Fix / Solusi Masalah

- **B16**: tombol WhatsApp dan Telepon di Pusat Bantuan memakai nomor dengan spasi dan `+`, sehingga WhatsApp tidak bisa membuka chat. Diperbaiki.
- Tombol "Copy Nomor" WhatsApp di Pusat Bantuan menyalin `++62...`. Diperbaiki.
- Singkatan bulan Agustus tidak konsisten (`Agt` di layar Layanan, `Agu` di layar lain). Sekarang seragam `Agu`.
- Dialog alternatif di layar Coming Soon bisa dipanggil setelah layar ditutup. Sekarang dicek `mounted` dulu.

### Hasil Pengujian

- `flutter test` di branch `issue-21`: **602 lulus, 10 di-skip** (sebelumnya 585 lulus, 11 di-skip). Tambahan 17 test dari `FMT-*`, `CL-*`, dan test B16 yang diaktifkan. Ke-10 test yang di-skip masih bug lama yang belum diperbaiki.
- `flutter analyze`: tidak ada masalah.
- Seluruh widget test layar yang menampilkan nominal dan tanggal (Beranda, Transaksi, Detail Invoice, Metode Pembayaran, Pembayaran Berhasil, Layanan) tetap lulus tanpa perubahan ekspektasi, yang memastikan teks di layar tidak berubah.
- CI GitHub Actions belum berjalan untuk branch ini, karena CI hanya jalan di pull request dan push ke `main`. CI akan berjalan setelah PR dibuat.

### Menu/Fitur Baru

- Tidak ada menu baru. Tampilan angka dan tanggal di semua layar tetap sama, kecuali dua perbedaan disengaja di atas (Rupiah negatif dan `Agu`).

### ⚠️ Tindak Lanjut

- **Bagian "Lint" dari issue #21 belum dikerjakan.** Issue tetap OPEN sampai bagian ini selesai.
- **Buat PR untuk `issue-21`** setelah bagian lint selesai, supaya CI (format, analyze, test, coverage, build APK) berjalan sebelum merge.
- **Cek manual di HP sebelum merge**:
  - Pusat Bantuan: tombol WhatsApp (dengan dan tanpa WhatsApp terpasang), Telepon, Email, dan "Copy Nomor".
  - Layar Coming Soon: tombol WhatsApp, Email, Instagram, dan Maps.
  - Nominal dan tanggal di Beranda, Transaksi, Semua Transaksi, Detail Invoice, dan Pembayaran Berhasil.
  - Unduh PDF invoice dan kwitansi, pastikan format `Rp. 150.000` dan tanggal tidak berubah.
- **Sisa salinan di luar cakupan hari ini**: jika masih ada format tanggal atau nominal yang ditulis manual di file lain, ganti ke helper saat file itu disentuh berikutnya.

---

## 📖 Informasi & Tutorial Singkat Fitur Utama

- **Penjelasan Fitur**: Helper format & kontak bersama. Semua format Rupiah dan tanggal sekarang lewat `lib/utils/formatters.dart`, dan semua tombol "hubungi kami" lewat `lib/utils/contact_launcher.dart`. Perubahan format cukup dilakukan di satu file dan langsung berlaku di semua layar, model, dan PDF.
- **Langkah Penggunaan (Tutorial)** — untuk pengguna:
  1. Buka **Profil → Pusat Bantuan**.
  2. Ketuk **WhatsApp**: aplikasi WhatsApp terbuka langsung ke chat helpdesk. Jika WhatsApp tidak terpasang, chat dibuka lewat browser (wa.me).
  3. Jika keduanya gagal, akan muncul dialog dengan pilihan **Copy Nomor** atau **Buka wa.me**.
  4. Tombol **Telepon** membuka aplikasi telepon dengan nomor helpdesk sudah terisi; tombol **Email** membuka aplikasi email dengan subjek dan isi terisi. Jika tidak ada aplikasi email, tersedia pilihan **Copy Email** atau buka Gmail di browser.
- **Langkah Penggunaan (Tutorial)** — untuk developer:
  1. Import: `import 'package:ringnet_app/utils/formatters.dart';`
  2. Nominal: `Text(formatRupiah(transaction.total))` → `Rp 150.000`.
  3. Tanggal: `formatTanggal(d)` (singkat), `formatTanggalPanjang(d)`, `formatBulanTahun(d)`, atau `formatTanggalJam(d)`. Untuk nama bulan saja: `namaBulan[d.month - 1]` (indeks mulai 0).
  4. Kontak:

     ```dart
     import 'package:ringnet_app/utils/contact_launcher.dart';

     final hasil = await openWhatsApp('+62 878 3998 8767');
     if (hasil == HasilBuka.gagal) {
       // tampilkan dialog alternatif, mis. Copy Nomor
     }
     ```

     Nomor boleh ditulis dengan spasi, tanda hubung, atau diawali `0`; helper yang merapikannya.
  5. Jangan menulis regex Rupiah atau daftar bulan baru di layar. Jika format yang dibutuhkan belum ada, tambahkan fungsinya di `formatters.dart` beserta test-nya.
