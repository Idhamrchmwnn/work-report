# 📝 Daily Work Report - Idham (2026-12-10)

---

## 📅 Laporan Harian - 10 Desember 2026

---

## 🌿 Branch: `issue-627` — Tiket Survey Gagal Dibuat dari Alur Pendaftaran

### 📌 Informasi Issue

- **Nomor Issue**: #627
- **Judul Issue**: [Fix Bug] Tiket Survey
- **Isi laporan bug**: tiket survey tidak bisa dibuat lewat alur pendaftaran. Bug ditemukan pada pendaftaran dengan paket internet dedicated.
- **Status Branch**: `Selesai` (`resolve #627`, `8b90e441`, sudah di-push ke `origin/issue-627`, menunggu merge).
  - Branch berada di atas `master` terbaru (`babb4e10`, `resolve #625`), jadi tidak ada konflik.

### 📅 Rincian Commit

#### [8b90e441] - resolve #627 - 10 Desember 2026, 18:16

8 berkas, +464 / −81. Satu simpanan kerja (`save #627`, 17:17) di-rebase ke `master` terbaru (17:19), lalu digabung menjadi satu commit `resolve`.

- **Penyebab**:
  - Detail pendaftaran mengisi paket otomatis ke form tiket survey/instalasi.
  - Untuk pendaftaran "Internet Dedicated", nilai yang terisi adalah opsi statis `dedicated-internet`, bukan kode paket broadband.
  - Backend `createTicket` mencari paket itu lewat `findOneProductBroadband` dan langsung membaca `product._id`. Paketnya tidak ada, jadi hasilnya `null`, muncul TypeError, dan backend menjawab **500**.
  - Pola yang sama (rujukan tidak ditemukan lalu langsung dibaca) juga ada untuk `marketing`, `survey_id`, dan `pop`, baik di `createTicket` maupun `updateTicket`. Contohnya marketing yang sudah dihapus atau paket yang sudah dihapus.

#### Rincian per berkas — Backend

**`backend/src/controllers/ticket.controller.js`**

- `createTicket` dan `updateTicket` kini menjawab **404** dengan pesan i18n bila rujukannya tidak ditemukan, alih-alih 500. Rujukan dan pesannya:

  | Rujukan | Pesan |
  |---|---|
  | marketing | `admin.notFound` |
  | paket | `product.notFound` |
  | tiket survey rujukan | `ticket.notFound` |
  | POP | `location.notFound` |

- Konstanta baru `TICKET_REF_ID_FIELDS = ['marketing', 'product', 'survey_id', 'pop']`. Field ini wajib berupa ID polos (teks atau angka). Bila tidak, permintaan ditolak **400** (`global.invalidInput`).
  - Alasannya: objek operator Mongo seperti `{ $ne: null }` akan dicocokkan sebagai query dan memilih dokumen sembarang.
- `updateTicket` juga mewajibkan `ticketId` berupa ID polos. Tanpa itu, objek operator bisa mengubah tiket yang salah.
- Bila pendaftaran (`doc_form`) sudah tidak ada saat tiket disimpan, tautan ke pendaftaran dilewati dan dicatat `warn`. Respons tetap sukses.
  - Tiketnya sudah tersimpan. Menjawab galat di titik ini akan membuat pengguna menyimpan ulang dan tiket menjadi ganda.

**`backend/src/utils/plainId.js`** (berkas baru)

- `isPlainId(value)` hanya menerima string atau angka. Fungsi ini dipindahkan dari `partnerApiCustomer.controller.js` supaya bisa dipakai bersama.
- `findNonPlainIdField(body, fields)` mengembalikan nama field pertama yang terisi tetapi bukan ID polos. Nilai kosong (`undefined`/`null`/`''`) dianggap tidak dikirim.

**`backend/src/controllers/partnerApiCustomer.controller.js`**

- Salinan lokal `isPlainId` dihapus dan diganti impor dari `utils/plainId.js`. Perilakunya tidak berubah.

**`backend/src/controllers/registration.controller.js` — `readRegistration`**

- Id paket dibandingkan dalam bentuk teks (`String(...)`), karena `params` bertipe Mixed dan data lama bisa menyimpannya sebagai ObjectId.
- Query paket kini hanya memilih `name price code deleted`.
- Respons paket membawa penanda `deleted`. Paket yang sudah dihapus tetap ditampilkan sebagai riwayat.

#### Rincian per berkas — Frontend

**`frontend/src/app/pages/users/registration/detail.jsx`**

- Variabel baru `ticketPackage` menentukan paket yang boleh diisikan otomatis ke form tiket survey dan instalasi. Paket hanya diisikan bila bukan opsi statis (`NON_BROADBAND_PACKAGE_IDS = ['dedicated-internet']`) dan belum dihapus. Bila tidak memenuhi, kolom paket dibiarkan kosong supaya admin memilih sendiri.
- Kedua tautan "Buat Tiket Survey" dan "Buat Tiket Instalasi" memakai `ticketPackage`, bukan `user.package` mentah.
- Sebagian besar baris yang berubah di berkas ini hanya indentasi blok menu yang dirapikan. Menu "Buat Prospek" tidak berubah perilakunya.

#### Rincian per berkas — Test (20 kasus lulus, 18 di antaranya baru)

- **`backend/test/integration/ticketStatusCodes.test.js`** (+13 kasus):
  - `createTicket` survey menjawab 404 untuk paket `dedicated-internet` dan untuk marketing yang tidak ada.
  - `updateTicket` menjawab 404 untuk paket, marketing, tiket survey, dan POP yang tidak ada.
  - `createTicket` menjawab 400 untuk `marketing`/`product`/`survey_id`/`pop` yang bukan ID polos.
  - `createTicket` tetap sukses walau pendaftaran tidak ditemukan.
  - `updateTicket` menjawab 400 bila `ticketId` atau `survey_id` bukan ID polos.
- **`backend/test/integration/registrationReadPackage.test.js`** (berkas baru, 3 kasus):
  - paket aktif bertanda `deleted: false`;
  - paket terhapus tetap tampil dengan `deleted: true`;
  - id paket berupa ObjectId (data lama) tetap terbaca.
- **`backend/test/unit/plainId.test.js`** (berkas baru, 2 kasus).

### 🔁 Sebelum → Sesudah

| Kasus | Sebelum | Sesudah |
|---|---|---|
| Buat tiket survey dari pendaftaran "Internet Dedicated" | Paket `dedicated-internet` terisi otomatis, simpan gagal **500** | Kolom paket kosong, admin memilih paket sendiri, tiket tersimpan |
| Pendaftaran dengan paket yang sudah dihapus | Paket terisi otomatis, simpan gagal 500 | Paket tetap tampil di detail pendaftaran, tetapi tidak diisikan ke form tiket |
| Marketing/paket/tiket survey/POP tidak ditemukan saat buat/ubah tiket | 500 (TypeError) | 404 dengan pesan yang jelas |
| `ticketId`/rujukan dikirim sebagai objek operator Mongo | Bisa memilih/mengubah dokumen sembarang | Ditolak 400 |
| Pendaftaran terhapus saat form tiket masih terbuka | Tiket tersimpan tetapi respons gagal (berisiko tiket ganda) | Tiket tersimpan, respons sukses, tautan dilewati + `warn` |
| Id paket pendaftaran lama berupa ObjectId | Tidak dikenali sebagai id paket | Terbaca normal |

### 📊 Ringkasan Hari Ini

- 1 issue selesai (#627): 8 berkas (backend + frontend), +464 / −81, 18 kasus test baru (semua 20 kasus di tiga berkas test lulus).
- Merge oleh Dedy S.N Putra sejak laporan terakhir (8 Desember):
  - `resolve #242` (9 Desember 16:57), yaitu pekerjaan foto bukti galeri yang dilaporkan 8 Desember;
  - `resolve #620` (9 Desember);
  - `resolve #625` (10 Desember).

### ⚠️ Catatan

- Untuk pendaftaran dedicated, form tiket kini tidak mengisi paket. Admin wajib memilih paket broadband sendiri, atau membiarkannya kosong bila memang bukan layanan broadband.
- Pengecekan ID polos hanya diterapkan pada empat field rujukan tiket dan `ticketId`. Field lain di `createTicket`/`updateTicket` tidak diubah.
- Halaman tiket belum diuji manual di browser. Yang diverifikasi baru test backend.
