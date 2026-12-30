# spec.md: Personal Savings Book Web App

## 1. Tujuan & Masalah

Web buku tabungan pribadi dalam mata uang Rupiah untuk mencatat pemasukan, pengeluaran, alokasi tabungan, batas budget mingguan, dan piutang (uang yang dipinjamkan ke orang lain) dalam satu file `index.html`.
Masalah utama yang diselesaikan: mencegah lupa siapa saja yang masih berutang, menjaga pengeluaran mingguan tidak kebablasan, dan memisahkan uang yang benar-benar bebas dipakai dari uang yang dikunci ke tabungan atau masih di tangan orang lain.

## 2. Target & Batasan Versi 1

**Target (In Scope):**

* Murni 1 file `index.html` (HTML5, CSS3, Vanilla JS), tanpa framework, backend, build tool, atau library eksternal.

* Berjalan offline di browser HP (termasuk Safari iOS / Add to Home Screen setelah di-host di GitHub Pages) dan laptop.

* Satu saldo total (`Available Balance`) dengan penyimpanan awal `localStorage` lewat satu data layer async-ready (`StorageRepo`) agar nanti bisa migrasi ke database seperti Supabase tanpa merombak UI.

* Mulai dari kondisi kosong tanpa data transaksi, target, atau piutang contoh.

* Mode terang dan gelap lewat CSS variables, mobile-first, area klik minimal 44px.

* **Bahasa antarmuka (UI):** Seluruh teks tampilan di dalam aplikasi web (menu, tombol, label, pesan validasi, empty state, kategori bawaan, toast, dan header CSV) **wajib menggunakan bahasa Inggris yang natural**, sementara format mata uang tetap **Rupiah (IDR)** dengan `Intl.NumberFormat('id-ID')`.

**Di Luar Lingkup (Non-Goals v1):**

* Multi dompet/rekening dan transfer antar dompet.

* Catatan utang pribadi pengguna ke orang lain (hanya piutang / receivables).

* Batas budget per kategori.

* Transaksi berulang otomatis.

* Multi mata uang.

* Import CSV.

* Login, sinkronisasi cloud, dan backend.

* Data contoh/demo otomatis.

* Pemecahan PWA multi-file (`manifest.json` dan `sw.js`).

**Anti-Goals (Dianggap Gagal Walau Jalan):**

* Uang yang dialokasikan ke tabungan atau dipinjamkan ke orang lain ikut terhitung sebagai pengeluaran di grafik bulanan atau budget mingguan.

* Centang lunas piutang (atau batal centang) menyebabkan saldo meleset atau memunculkan baris transaksi duplikat.

* Item piutang yang baru dicentang langsung hilang dari layar atau terkunci permanen sehingga salah centang susah dibatalkan.

* Kode UI membaca/menulis `localStorage` atau `JSON.parse` langsung di luar `StorageRepo`.

* File backup JSON yang rusak menimpa atau menghapus data lama yang masih sehat.

## 3. Pendekatan Teknis yang Dipilih

1. **Penyimpanan piutang terpisah (`debts`) dibanding digabung ke `transactions`:**
   Piutang disimpan di koleksi `debts` sendiri. Status lunas cukup mengubah `isLunas` dan `tanggalLunas`, lalu saldo dihitung ulang dari rumus. Cara ini menghindari bug duplikasi baris atau saldo nyangkut saat pengguna salah centang lalu membatalkannya.

2. **Satu file `index.html` dibanding multi-file PWA:**
   Satu file lebih gampang dijalankan, di-backup, dan dirawat lewat chat Claude tanpa kehilangan sinkronisasi antar file. Tetap bisa ditaruh ke Home Screen iPhone 17 setelah di-host di GitHub Pages agar terpisah dari pembersihan cache Safari 7 hari.

## 4. Rumus & Aturan Bisnis

* **Available Balance (`Saldo Tersedia`):** `totalPemasukan - totalPengeluaran - totalAlokasi - piutangAktif`

  * `totalPemasukan`: jumlah nominal transaksi dengan `jenis === "pemasukan"`.

  * `totalPengeluaran`: jumlah nominal transaksi dengan `jenis === "pengeluaran"`.

  * `totalAlokasi`: jumlah nominal transaksi dengan `jenis === "alokasi_tabungan"`.

  * `piutangAktif`: jumlah nominal data di `debts` dengan `isLunas === false`.

  * Saldo boleh bernilai negatif (tetap izinkan simpan input jika saldo awal belum dicatat, tampilkan indikator merah).

* **Locked Savings (`Tabungan Terkunci`):** sama dengan `totalAlokasi`.

* **Status Lunas Piutang:**

  * `isLunas` tidak pernah dikunci permanen dan bebas diubah bolak-balik (`true` / `false`).

  * Saat dicentang lunas, `tanggalLunas` diisi tanggal kalender lokal hari ini; saat di-uncheck, `tanggalLunas` dikosongkan (`null`).

  * Jika pengguna menekan `Undo` lewat toast, `isLunas` dan `tanggalLunas` dikembalikan persis ke nilai sebelumnya (menjaga tanggal lunas lama jika terjadi salah uncheck).

* **Weekly Budget (`Budget Mingguan`):** 1 batas total pengeluaran untuk minggu berjalan (Senin 00:00 sampai Minggu 23:59 waktu lokal). Hanya menghitung `jenis === "pengeluaran"`.

  * Status aman: di bawah 80%.

  * Peringatan: 80% sampai 100%.

  * Overbudget: di atas 100%.

  * Jika `budgetMingguan` bernilai `null`, tampilkan ajakan atur budget (`Set weekly budget`).

* **Alokasi Tabungan & Target:**

  * Progres tiap target = jumlah nominal transaksi `alokasi_tabungan` yang memiliki `targetId` sesuai.

  * Edit atau hapus transaksi `alokasi_tabungan` langsung memperbarui Available Balance dan progres target.

  * Target tidak bisa dihapus selama masih ada transaksi `alokasi_tabungan` yang merujuk padanya (tampilkan pesan agar alokasi dihapus atau dialihkan dulu).

* **Kategori:**

  * Mulai dari kategori bawaan minimal dalam bahasa Inggris agar pengguna bisa langsung mencatat tanpa hambatan (bukan data transaksi contoh):

    * Expense (`pengeluaran`): Food & Drink, Transport, Essentials, Entertainment, Others.

    * Income (`pemasukan`): Allowance, Salary, Others.

  * Pengguna bisa tambah, ubah nama, dan hapus kategori.

  * Kategori tidak bisa dihapus selama masih dipakai transaksi (tampilkan pesan penolakan yang jelas dalam bahasa Inggris).

* **Tanggal & Nominal:**

  * `tanggal` dan `tanggalLunas` disimpan sebagai string tanggal kalender lokal `YYYY-MM-DD` (hindari `toISOString().slice(0, 10)` agar tanggal tidak bergeser di zona waktu WIB/UTC+7).

  * `createdAt`, `updatedAt`, dan `exportedAt` memakai ISO 8601 UTC (`toISOString()`).

  * Semua nominal Rupiah disimpan sebagai integer positif (`> 0`) dan ditampilkan dengan `Intl.NumberFormat('id-ID')`.

  * ID memakai UUID via `crypto.randomUUID()` dengan fallback generator UUID v4.

## 5. Skema Data (`localStorage` key: `buku_tabungan_data`)

```
{
  "schemaVersion": 1,
  "exportedAt": "2026-12-28T07:30:00.000Z",
  "categories": [
    {
      "id": "uuid",
      "nama": "Food & Drink",
      "jenis": "pengeluaran",
      "createdAt": "iso-string"
    }
  ],
  "targets": [
    {
      "id": "uuid",
      "nama": "Emergency Fund",
      "nominalTarget": 5000000,
      "createdAt": "iso-string",
      "updatedAt": "iso-string"
    }
  ],
  "transactions": [
    {
      "id": "uuid",
      "jenis": "pemasukan | pengeluaran | alokasi_tabungan",
      "nominal": 50000,
      "kategoriId": "uuid-atau-null-jika-alokasi",
      "targetId": "uuid-atau-null-jika-bukan-alokasi",
      "tanggal": "YYYY-MM-DD",
      "catatan": "opsional",
      "createdAt": "iso-string",
      "updatedAt": "iso-string"
    }
  ],
  "debts": [
    {
      "id": "uuid",
      "nama": "Borrower Name",
      "nominal": 100000,
      "barang": "Debt or item description",
      "tanggal": "YYYY-MM-DD",
      "isLunas": false,
      "tanggalLunas": null,
      "createdAt": "iso-string",
      "updatedAt": "iso-string"
    }
  ],
  "settings": {
    "budgetMingguan": null,
    "tema": "light",
    "lastBackupAt": null
  }
}

```

Catatan: `exportedAt` hanya disertakan di file export JSON. `lastBackupAt` (ISO 8601 UTC atau `null`) bersifat opsional, data lama tanpa field ini tetap valid tanpa migrasi.

## 6. Kontrak Data Layer (`StorageRepo`)

Seluruh baca-tulis `localStorage` wajib melalui satu objek/modul `StorageRepo` yang mengembalikan Promise (siap `async/await`):

* `init()` dan migrasi otomatis berdasarkan `schemaVersion`.

* Transaksi: `ambilTransaksi()`, `tambahTransaksi(data)`, `ubahTransaksi(id, data)`, `hapusTransaksi(id)`.

* Kategori: `ambilKategori()`, `tambahKategori(data)`, `ubahKategori(id, data)`, `hapusKategori(id)`.

* Target: `ambilTarget()`, `tambahTarget(data)`, `ubahTarget(id, data)`, `hapusTarget(id)`.

* Piutang: `ambilPiutang()`, `tambahPiutang(data)`, `ubahPiutang(id, data)`, `toggleLunasPiutang(id)`, `hapusPiutang(id)`.

* Pengaturan: `ambilPengaturan()`, `simpanPengaturan(data)`.

* Utilitas: `exportJSON()`, `importJSONMerge(obj)`, `hapusSemuaData()`, `ambilDataMentah()` (untuk menyelamatkan data rusak).

Validasi wajib dilakukan baik di form UI maupun di dalam `StorageRepo`.

## 7. Fitur & Perilaku Layar (All UI Copy in English)

1. **Dashboard (`Home`):**

   * Pengingat backup jika ada data dan backup JSON terakhir belum ada atau sudah 7 hari atau lebih (tombol `Back up now`). Tanggal dicatat saat unduhan dimulai.

   * Daftar 5 `Recent transactions` dengan tautan `See all`.

   * Di HP, tahan tombol `+` untuk membuka `Add transaction`, `Add goal`, `Add loan`.

   * Angka utama: `Available Balance`.

   * Info pendamping kecil: `Locked Savings` dan `Active Loans`.

   * Ringkasan bulan berjalan: `Income this month` dan `Expenses this month`.

   * Kartu `Weekly Budget`: angka terpakai, batas, sisa/lebih, progress bar, dan indikator warna.

   * 2 grafik tanpa library eksternal (SVG atau Canvas):

     * Bar chart: perbandingan income vs expense per bulan (6 bulan terakhir).

     * Category breakdown chart: porsi pengeluaran per kategori untuk bulan yang dipilih.

   * Empty state yang jelas saat belum ada transaksi atau belum ada pengeluaran.

2. **Transactions (`Transaksi`):**

   * Form tambah/ubah untuk `Income`, `Expense`, dan `Savings Allocation` (form otomatis menyesuaikan field `kategoriId` atau `targetId`).

   * Filter: bulan (`YYYY-MM` atau `All`), jenis, kategori, dan pencarian teks (`catatan` atau nama kategori).

   * Urutan default: `tanggal` terbaru, lalu `createdAt` terbaru.

   * Tombol edit dan delete (hapus dengan konfirmasi).

3. **Savings Goals (`Target Tabungan`):**

   * CRUD target (name, target amount).

   * Tampilkan terkumpul, sisa, persentase, dan tombol cepat `Allocate Funds` (membuka form `alokasi_tabungan` dengan target terpilih).

4. **Loans / Receivables (`Piutang`):**

   * CRUD catatan piutang (`nama`, `nominal`, `barang`, `tanggal`).

   * Filter: `Active`, `Paid`, `All`.

   * Checklist lunas reversibel (bisa di-uncheck kapan saja, tidak pernah dikunci permanen):

     * Saat dicentang di filter `Active`, `isLunas` langsung diset `true`, `tanggalLunas` diisi tanggal lokal hari ini, dan `Available Balance` langsung berubah, tetapi **item tidak langsung hilang dari layar**. Item tetap bertahan di tempat (melalui state tampilan sementara di memori UI, tidak disimpan di `localStorage`) dengan gaya dicoret lembut dan label `Marked as paid`.

     * Perilaku serupa berlaku saat di-uncheck di filter `Paid`: item tetap bertahan sementara dengan label `Marked as unpaid` agar aman jika kepencet lagi.

     * Daftar baru dirapikan mengikuti filter saat pengguna menekan tombol `Clean up list`, berpindah filter/tab, atau memuat ulang halaman.

     * Setiap perubahan status memunculkan toast singkat (sekitar 6 detik) bertombol **Undo** yang mengembalikan `isLunas` dan `tanggalLunas` sebelumnya untuk item tersebut (via `ubahPiutang`), lalu menghapus item dari state tampilan sementara.

     * Di filter `All`, item tetap berada di daftar sambil memperbarui tampilan status secara langsung.

5. **Settings & Data (`Pengaturan & Data`):**

   * Ubah batas `budgetMingguan` (atau kosongkan untuk menonaktifkan).

   * Kelola kategori kustom (income dan expense).

   * Ganti tema: `Light` (default), `Dark`, `System`.

   * Jika data tersimpan rusak, tampilkan layar pemulihan: `Download saved data` dan `Delete all data`.

   * **Export JSON:** unduh seluruh data lengkap dengan `schemaVersion` dan `exportedAt`.

   * **Import JSON (mode gabung):** validasi struktur, `schemaVersion`, tipe data, nominal integer `> 0`, format tanggal, dan integritas referensi `kategoriId`/`targetId`. Jika ada yang rusak, tolak seluruh file tanpa mengubah data lama. Jika valid, gabungkan berurutan (`categories`, `targets`, `transactions`, `debts`) dengan mengabaikan `id` yang sudah ada. Untuk `settings.budgetMingguan`, pakai nilai dari file hanya jika saat ini masih `null`. Tampilkan ringkasan jumlah item ditambahkan vs dilewati.

   * **Export CSV:** tombol terpisah untuk CSV Transactions dan CSV Loans. Sertakan UTF-8 BOM agar karakter terbaca rapi di Excel, dan amankan sel teks yang diawali `=`, `+`, `-`, atau `@` dengan awalan `'` (anti formula injection).

   * **Delete All Data:** konfirmasi 2 langkah (untuk reset bersih sebelum restore dari file backup JSON). Setelah hapus, kembalikan kategori bawaan minimal dalam bahasa Inggris agar aplikasi tetap siap pakai.

## 8. Hal yang Diserahkan ke Builder

* Palet warna persis mode terang/gelap (selama kontras teks terbaca jelas dan konsisten via CSS variables).

* Tata letak detail navigasi (tab bawah di HP, sidebar atau bar atas di laptop).

* Gaya grafik (SVG batang + donat atau bar horizontal) selama responsif dan tidak terpotong di layar 360px.

* Teks copy pesan validasi dan empty state dalam bahasa Inggris natural.

## 9. Rencana Bangun Bertahap (Agar Kode Tidak Terpotong)

1. **Tahap 1 (Pondasi & Transaksi):** Struktur `index.html`, CSS variables terang/gelap, navigasi responsif, `StorageRepo` lengkap + migrasi skema + kategori bawaan bahasa Inggris, CRUD transaksi dasar, dan Dashboard dengan angka saldo.

2. **Tahap 2 (Target, Budget, Piutang):** Tab Savings Goals + jenis transaksi `alokasi_tabungan`, kartu Weekly Budget (Senin-Minggu), dan tab Loans (`debts` + checklist lunas reversibel dengan item bertahan sementara, tombol `Clean up list`, dan toast `Undo`) terhubung ke rumus Available Balance.

3. **Tahap 3 (Filter & Grafik):** Filter riwayat transaksi (bulan, jenis, kategori, cari teks) dan 2 grafik SVG/Canvas (batang bulanan + porsi kategori).

4. **Tahap 4 (Backup, Reset & Audit):** Export/import JSON mode gabung dengan validasi ketat, export CSV transaksi dan piutang, Delete All Data 2 langkah, cek anti-XSS, sentuhan minimal 44px, dan rapi di Safari iOS.

Tiap tahap wajib menghasilkan `index.html` utuh yang langsung jalan tanpa merusak skema atau fitur tahap sebelumnya.

## 10. Daftar Cek Selesai (Acceptance Criteria)

* Seluruh teks UI tampil dalam bahasa Inggris yang konsisten (tidak ada sisa teks bahasa Indonesia di tampilan aplikasi).

* Pertama kali dibuka, daftar transaksi, target, dan piutang kosong (tanpa data contoh), dan semua tombol empty state jalan.

* Tambah pemasukan Rp100.000, pengeluaran Rp20.000, alokasi tabungan Rp30.000, dan piutang Rp25.000 -> Available Balance tampil Rp25.000, Locked Savings Rp30.000, Active Loans Rp25.000.

* Centang lunas piutang Rp25.000 -> Available Balance jadi Rp50.000, grafik bulanan dan budget mingguan tidak berubah. Batalkan centang -> kembali ke Rp25.000.

* Di filter `Active`, saat piutang dicentang lunas, item tetap terlihat (dicoret + label `Marked as paid`), bisa langsung di-uncheck, toast `Undo` mengembalikan status dan `tanggalLunas` sebelumnya, dan item baru pindah ke filter `Paid` setelah tekan `Clean up list`, pindah filter/tab, atau muat ulang halaman.

* Di filter `Paid`, piutang tetap bebas di-uncheck kapan saja dan tidak langsung hilang (label `Marked as unpaid`) sampai dirapikan, pindah filter/tab, atau muat ulang halaman; jika lalu tekan `Undo`, `tanggalLunas` lama tetap kembali utuh.

* Pengeluaran hari Minggu jam 23:00 masuk budget minggu ini; hari Senin 00:01 masuk minggu baru.

* Import file JSON rusak ditolak dengan pesan error dan data lama tetap utuh.

* Import file JSON yang sama dua kali tidak menghasilkan duplikat.

* Tidak ada pemanggilan `localStorage` atau `JSON.parse` di luar `StorageRepo`.