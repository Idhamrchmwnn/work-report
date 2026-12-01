# 📝 Daily Work Report - Idham (2026-12-01)

---

## 📅 Laporan Harian - 1 Desember 2026

---

## 🌿 Branch: `issue-602` — Kelola Pilihan Area, Dropdown Tampil Saat Dibuka, dan Tanda Tangan PIC pada Berita Acara

### 📌 Informasi Issue

- **Nomor Issue**: #602
- **Judul Issue**: Implementasi Kelola Pilihan Dropdown Area Pelanggan dan Penyesuaian Tanda Tangan PIC pada Cetak Berita Acara
- **Tujuan Issue**:
  1. Cetak BAP (instalasi) dan BAD (pelepasan) langsung menampilkan tanda tangan PIC, sebelum pelanggan menandatangani.
  2. Pilihan Area (Pelanggan dan Bisnis/Mitra, dikelola terpisah) bisa diganti nama dan dihapus secara massal dari dropdown.
  3. Dropdown pencarian bersama menampilkan 20 data terbaru saat panahnya diklik, tanpa harus mengetik dulu.
- **Status Branch**: `Selesai` (`resolve #602`, `be21f4ba`, sudah di-push ke `origin/issue-602`, menunggu merge).
  - Commit `save #602` (`d5ce8b36` 17:39, `ef9926dc` 18:32, `4b2f1beb` 18:42) di-squash menjadi satu `resolve #602` pukul 18:43.
  - Commit berada tepat di atas `master` terbaru (`8c91e716` "update changelog" milik Dedy).
- **Rencana kerja**: `docs/superpowers/plans/2026-12-01-ba-sign-area-dropdown.md`.

### 📅 Rincian Commit

#### [be21f4ba] - resolve #602 - 1 Desember 2026, 18:43

53 berkas, +2.771 / −680.

- **Sebelum → Sesudah**:

  | Area | Sebelum | Sesudah |
  |---|---|---|
  | Tanda tangan PIC di draf BAP/BAD | Draf yang belum ditandatangani pelanggan hanya menampilkan nama admin; kolom tanda tangan PIC kosong (`sign.admin: null`). Tanda tangannya baru muncul setelah pelanggan menandatangani lewat link publik. | Pratinjau di dalam aplikasi langsung menampilkan nama **dan** tanda tangan admin yang membukanya. Admin yang belum mengunggah tanda tangan tetap bisa membuka draf, hanya tanpa gambar. |
  | Link publik BAP/BAD (`?user=<admin_id>`) | `findOneAdmin({ admin_id: adminId })` menerima nilai apa pun. Nilai berupa objek (`?user[$ne]=x`) menjadi operator query, dan nilai kosong menjadi filter `{}` yang mengembalikan admin sembarang. | `findLinkAdmin` hanya menerima teks/angka yang tidak kosong. Draf di link publik sengaja **tidak** menyajikan tanda tangan admin, karena link itu hanya berisi nomor tiket dan ID admin yang mudah ditebak. |
  | Dokumen BAP/BAD yang sudah ditandatangani | Tampil dari isi tersimpan. | Tidak berubah: tetap tampil apa adanya dan tidak pernah ditimpa tanda tangan admin lain (dikunci test). |
  | Mengelola pilihan Area | Tidak ada. Area yang salah ketik atau beda huruf besar/kecil ("Cibinong" / "cibinong") tetap ada di dropdown, dan merapikannya harus mengedit pelanggan satu per satu. | Dialog kelola Area dari dropdown: lihat jumlah pemakai, ganti nama massal (sekaligus menggabungkan penulisan yang berbeda), dan hapus massal. Lingkup Pelanggan dan Bisnis/Mitra terpisah. |
  | Area kembar karena beda huruf | Setiap jalur tulis (web, batch, Partner API, mobile) bisa menambah varian baru. | Dicegah di **model** (`areaCanonicalPlugin`): area baru yang hanya beda huruf disamakan ke varian yang paling banyak dipakai. Varian lama yang dipilih persis dari dropdown disimpan apa adanya. |
  | Dropdown pencarian kosong | Klik panah tidak menampilkan apa-apa; backend menjawab `[]` untuk kata kunci kosong, jadi pengguna harus mengetik dulu. | Kata kunci kosong = 20 data terbaru. Combobox hanya meminta daftar awal saat dropdown **dibuka**, bukan saat form dimuat, sehingga form dengan banyak Combobox tidak mengirim banyak permintaan sekaligus. |
  | Pencarian `*-select` di backend | Pola agregasi disalin ulang di tiap service; sebagian tidak meng-escape regex, sehingga karakter seperti `(` membuat pencarian gagal. | Satu helper `utils/selectQuery.js` dipakai 17 service. Regex selalu di-escape dan kata kunci bukan teks dianggap kosong. |

- **Komponen yang Berubah & Penjelasannya**:

  - **Backend — Tanda tangan PIC BAP/BAD**
    - `backend/src/controllers/document.controller.js`
      - `loadDraftAdminSign(req.user)`: tanda tangan admin yang sedang login sebagai data URL PNG, hanya untuk pratinjau dalam aplikasi. Bila admin belum mengunggah tanda tangan, hasilnya `null` (dicatat `debug`, bukan error).
      - `findLinkAdmin`: validasi `?user=` link publik, hanya teks/angka yang tidak kosong.
      - `getBAP` dan `getBAD` memakai keduanya. BAA sengaja tidak diubah karena alurnya berbeda (dokumen disimpan sejak dibuat).
  - **Backend — Kelola Area**
    - `backend/src/services/areaOption.service.js` (baru)
      - `countAreaUsage`: jumlah pelanggan/bisnis pemakai (termasuk yang sudah di-soft-delete) dan percakapan WhatsApp terdampak.
      - `renameAreaOption`: mengganti nama, dan sekaligus menggabungkan area tujuan yang hanya beda huruf besar/kecil.
      - `deleteAreaOption`: mengosongkan area pada data pemakainya.
      - Lingkup `customer` (`customers.area`) dan `business` (`partners.area`) terpisah.
      - Nama lama dicocokkan **persis** tanpa dipangkas (`readAreaKey`), supaya area berspasi bisa dirapikan. Nama baru dipangkas, maksimal 100 karakter.
      - Percakapan WhatsApp yang belum ditutup ikut diganti. Percakapan grup tidak pernah disentuh.
      - Broadcast sengaja tidak diubah, karena penerima broadcast manual adalah daftar tetap; filter area hanya untuk pratinjau.
    - `backend/src/controllers/areaOption.controller.js` (baru) + `customer.route.js`, `business.route.js`
      - `POST /customer|business/area-option/usage`, `PATCH .../rename`, `POST .../delete`.
      - Memakai key hak akses yang sudah ada: `customer.update`, atau `business.update` / `partner.update`. Tidak ada key baru.
      - Body bukan teks ditolak 400 tanpa menyentuh data; nama baru sama dengan nama lama juga 400 (bukan 500).
    - `backend/src/models/plugins/areaCanonical.plugin.js` (baru) + `customer.model.js`, `partner.model.js`
      - Hook `save`, `findOneAndUpdate`, `updateOne`, dan `updateMany` menyamakan area baru ke varian yang sudah ada.
      - Pencocokan memakai regex `^...$` + `i`, bukan collation, karena collation case-insensitive ikut melebur varian saat pengelompokan.
      - Opsi query `skipAreaCanonical: true` dipakai ganti nama Area, yang menyamakan nama tujuannya sendiri.
  - **Backend — Dropdown 20 data terbaru**
    - `backend/src/utils/selectQuery.js` (baru)
      - `readSelectQuery` (kata kunci bukan teks = kosong).
      - `selectSearchMatch` (regex di-escape).
      - `recentSelectStages` (daftar dokumen, urut `_id` terbaru).
      - `distinctSelectPipeline` (nilai unik seperti area/tipe/merk, yang terbaru dipakai lebih dulu, tanpa nilai kosong).
    - Dipakai ulang di:
      - pelanggan & bisnis: `customer.service.js`, `customerPartner.service.js`, `business.service.js`, `partner.service.js`, `admin.service.js`;
      - tiket: `ticket.service.js`;
      - produk & profil: `productBroadband.service.js`, `productDataAccess.service.js`, `productDedicatedInternet.service.js`, `radiusProfile.service.js`, `hotspotProfile.service.js`;
      - gudang: `warehouseLocation.service.js`, `warehouseType.service.js`;
      - keuangan: `financeBudgeting.service.js`, `financeExpenseOrder.service.js`;
      - dokumen direktur: `direkturDocument.service.js`.
    - Filter lain di tiap fungsi (mis. tiket hanya yang terbuka, pengecualian blacklist) tetap berlaku.
    - Varian Partner API (`*ForPartnerApi`) sengaja tidak diubah.
  - **Backend — Konfigurasi & i18n**
    - `backend/src/config/privilege.json`, `privilegeDictionary.json`: `apiEndpoints` dari `npm run gd` untuk enam endpoint baru.
    - `backend/src/locales/{id,en}/translation.json`: key `areaOption.*` (`invalidName`, `sameName`, `renamed`, `deleted`, `failed`).
  - **Frontend**
    - `frontend/src/components/shared/form/Combobox.jsx`
      - Kata kunci kosong diminta hanya saat dropdown dibuka (cache per instance), kecuali nilainya berupa id yang labelnya perlu dicari.
      - Prop `optionActions` menampilkan aksi per opsi.
      - Prop opt-in `reuseSameOption`: mengetik teks yang hanya beda huruf/spasi akan memakai opsi yang sudah ada, bukan membuat yang baru.
    - `frontend/src/components/shared/form/comboboxFetch.js` (baru): aturan kapan daftar awal dimuat.
    - `frontend/src/components/shared/form/AreaCombobox.jsx` (baru), `AreaOptionDialog.jsx` (baru), `areaOption.js` (baru)
      - Dropdown Area dengan aksi ganti nama/hapus per opsi.
      - Dialog menampilkan jumlah data terdampak sebelum konfirmasi.
      - Aksi hanya tampil bagi pemegang key ubah yang sama dengan endpoint-nya.
    - Form Pelanggan, Bisnis, dan Mitra (`create.jsx`, `edit.jsx`, `editBatch.jsx` di `users/customer`, `users/business`, `users/partner`) memakai `AreaCombobox`.
    - `frontend/src/i18n/locales/{id,en}/translations.json`: teks dialog dan aksi Area.
  - **Dokumentasi**
    - `AGENTS.md` §9, butir "Search-select / autocomplete" ditulis ulang:
      - helper `selectQuery.js` dan aturan kata kunci kosong;
      - Combobox yang memuat daftar saat dibuka;
      - kelola Area dan `areaCanonicalPlugin`.
  - **Test**
    - `backend/test/integration/documentBaDraftSign.test.js` (baru), 5 test:
      - pratinjau di aplikasi menampilkan tanda tangan admin;
      - admin tanpa tanda tangan tetap bisa membuka draf;
      - link publik tidak menyajikan tanda tangan;
      - `?user` berupa objek ditolak sebagai filter;
      - dokumen bertanda tangan tampil apa adanya.
    - `backend/test/integration/areaOption.test.js` (baru), 23 test:
      - penggabungan penulisan berbeda dan nama baru yang belum ada;
      - pelanggan terhapus ikut diganti;
      - lingkup Pelanggan vs Bisnis/Mitra terpisah;
      - percakapan WhatsApp (hanya yang belum ditutup, grup tidak disentuh);
      - broadcast tidak diubah;
      - area berspasi bisa dirapikan dan dihapus;
      - validasi controller (400 untuk body bukan teks dan nama sama).
    - `backend/test/integration/areaCanonical.plugin.test.js` (baru), 7 test:
      - varian yang paling banyak dipakai;
      - pilihan varian lama yang persis disimpan apa adanya;
      - `findOneAndUpdate` dan `updateMany`;
      - `skipAreaCanonical`;
      - lingkup mitra/bisnis terpisah dari pelanggan.
    - `backend/test/integration/selectRecent.test.js` (baru), 7 test:
      - maksimal 20 data, terbaru lebih dulu;
      - filter blacklist tetap berlaku;
      - nilai unik tanpa area kosong;
      - karakter regex tidak membuat pencarian gagal.
    - `backend/test/integration/ticketOpenedSelect.test.js`: harapan "kata kunci kosong = `[]`" diganti menjadi "20 tiket terbuka terbaru". Objek operator Mongo tetap tidak pernah menjadi filter.
    - `backend/test/unit/waConversationReaders.guard.test.js`: pembaca `WaConversation` baru dari `areaOption.service.js` didaftarkan di tabel keputusan grup.
    - `frontend/src/components/shared/form/areaOption.test.js` (baru), 8 test:
      - validasi nama;
      - kapan daftar awal dimuat;
      - batas daftar sama dengan backend;
      - pencocokan opsi beda huruf/spasi.
    - Total: **50 test baru** (42 backend + 8 frontend).

---

## 📊 Ringkasan Hari Ini

| Issue | Commit | Pekerjaan |
|---|---|---|
| #602 | `be21f4ba` resolve #602 (squash 3 `save #602`) | • Tanda tangan PIC tampil di draf BAP/BAD dalam aplikasi, dengan pagar `?user=` di link publik.<br>• Kelola Area (ganti nama/hapus massal, lingkup Pelanggan vs Bisnis/Mitra) dan pencegah Area kembar di model.<br>• Dropdown pencarian menampilkan 20 data terbaru saat dibuka, lewat helper bersama `selectQuery.js` di 17 service.<br>• Test: +50. |

> Catatan merge: `resolve #593` (selesai 30 November) sudah di-merge ke `master` oleh Dedy S.N Putra hari ini pukul 16:09–16:10. Merge itu juga memuat penyesuaian dari Dedy.
>
> Catatan branch: `issue-602` sudah berupa satu commit `resolve #602` di atas `master` terbaru, jadi tidak perlu rebase lagi.
