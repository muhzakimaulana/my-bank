# DESIGN.md: My Bank

## 1. Identitas & Arah Visual
- **Nama Aplikasi:** My Bank (Personal Savings Book — IDR).
- **Bahasa UI:** Seluruh teks antarmuka dalam bahasa Inggris natural; format mata uang Rupiah (`Intl.NumberFormat('id-ID')`).
- **Mood:** Tenang, dewasa, rapi, dan fokus pada keterbacaan angka uang. Terinspirasi dari palet buku catatan keuangan modern (slate navy, off-white hangat, teal, dan amber hangat).
- **Prinsip Anti-Slop (Aktif Selama Pengerjaan):**
  - Tanpa gradien ungu/biru neon, tanpa efek glassmorphism/blur berlebihan, tanpa animasi memantul yang tidak perlu.
  - Tanpa teks eyebrow uppercase pucat di atas judul halaman dan tanpa kotak ikon seragam di setiap kartu KPI.
  - Setiap elemen visual harus punya fungsi jelas untuk membaca saldo, budget, atau mencatat transaksi.
  - Hindari duplikasi informasi (contoh: pemilih bulan hanya muncul sekali di area yang relevan, bukan berulang di header dan sub-header).

## 2. Tipografi (100% Offline, System Sans-Serif)
Tidak menggunakan font eksternal/CDN agar tetap tajam dan jalan offline di satu file `index.html`.

```css
--font-sans: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif;
```

- **Angka Keuangan (Wajib):** Gunakan `font-variant-numeric: tabular-nums;` pada semua nominal Rupiah, tabel, grafik, dan persentase agar sejajar rapi.
- **Ukuran Fleksibel:**
  - Judul Halaman: `clamp(1.375rem, 2.5vw, 1.75rem)`, weight `700`, letter-spacing `-0.02em`.
  - Angka Utama (`Available Balance`): `clamp(1.75rem, 5vw, 2.5rem)`, weight `700`, line-height `1.1`.
  - Angka KPI Pendamping: `clamp(1.125rem, 2.5vw, 1.375rem)`, weight `600`.
  - Body / Label / Input: `0.9375rem` (15px) di HP agar nyaman dibaca dan tidak memicu auto-zoom iOS Safari (input minimal `16px` / `1rem`).
  - Teks Sekunder / Caption: `0.8125rem` (13px) minimum — hindari teks mikro di bawah 12px.

## 3. Palet Warna & Tema (Default: `Light`)
Seluruh warna dikontrol lewat CSS variables di `:root` (Light) dan `[data-theme="dark"]` (serta `@media (prefers-color-scheme: dark)` untuk mode `system`).

### Mode Terang (Light)
```css
:root {
  --bg-canvas: #FFFFFF;          /* Putih bersih */
  --bg-surface: #FFFFFF;         /* Kartu & modal */
  --bg-surface-muted: #F1F2F4;   /* Hover halus, input sekunder, track progress */
  --bg-sidebar: #FFFFFF;         /* Sidebar dan bottom bar */
  --text-sidebar: #17232B;
  --text-sidebar-muted: #4D5E69;
  --sidebar-active-bg: #E3F2F0;  /* Teal lembut */
  --sidebar-active-text: #135F5A;

  --text-primary: #17232B;       /* Kontras tinggi */
  --text-secondary: #4D5E69;     /* Cukup kontras di luar ruangan */
  --border-subtle: #E6E8EB;

  --accent-primary: #1D7A74;     /* Teal — income, aman, tombol utama */
  --accent-primary-soft: #E3F2F0;
  --accent-warning: #B8822E;     /* Amber — budget 80%-100%, pending */
  --accent-warning-soft: #FBF1DF;
  --accent-danger: #B8423A;      /* Merah bata tenang — expense/overbudget */
  --accent-danger-soft: #FBEAE8;
}
```

### Mode Gelap (Dark — Bertingkat, Tidak Hitam Pekat)
```css
[data-theme="dark"] {
  --bg-canvas: #0F1A22;          /* Dasar gelap slate */
  --bg-surface: #172630;         /* Kartu terangkat satu tingkat */
  --bg-surface-muted: #203340;   /* Input & track progress */
  --bg-sidebar: #0B141A;         /* Lebih dalam dari canvas */
  --text-sidebar: #E4ECF1;
  --text-sidebar-muted: #8FA4B2;
  --sidebar-active-bg: #143331;
  --sidebar-active-text: #7FD6CC;

  --text-primary: #EDF2F5;
  --text-secondary: #A2B3BE;
  --border-subtle: #2A3D4A;

  --accent-primary: #38B2A6;
  --accent-primary-soft: #143331;
  --accent-warning: #E0AB56;
  --accent-warning-soft: #332917;
  --accent-danger: #E06C65;
  --accent-danger-soft: #361C1B;
}
```

## 4. Layout & Navigasi Responsif
- **5 Menu Utama (Sesuai `spec.md`):**
  1. `Home` (Dashboard)
  2. `Transactions`
  3. `Goals` (Savings Goals)
  4. `Loans` (Receivables)
  5. `Settings`
- **Desktop / Laptop (`>= 768px`):**
  - Sidebar kiri tetap (`width: 240px`) dengan brand **My Bank**, 5 menu navigasi, dan indikator titik hijau `Saved on this device` di bagian bawah.
  - Konten utama di kanan dengan `max-width: 1120px`, padding lega (`24px–32px`).
- **Mobile / HP (`< 768px` termasuk iPhone 17):**
  - Bottom bar: `Home`, `Transactions`, tombol `+`, `Goals`, `Loans`. `Settings` dibuka dari ikon di kanan atas Home dan ditutup dengan tombol `×`. Pakai `padding-bottom: env(safe-area-inset-bottom);` agar rapi di Safari iOS / Home Screen.
  - **Tombol `+`:** Di tengah bottom bar (`56x56px`, `--accent-primary`). Ketuk untuk transaksi baru, tahan untuk opsi goal dan loan.
  - Bebas scroll horizontal pada lebar layar `360px` ke atas.

## 5. Komponen & Kepadatan
- **Sudut Membulat (Radius):** Kartu `14px`, tombol & input `10px`, chip/badge `999px` (pill).
- **Bayangan (Shadow):** Tipis dan minimal (`0 1px 3px rgba(15, 26, 34, 0.06)`), utamakan border `1px solid var(--border-subtle)` agar tetap bersih.
- **Target Sentuh:** Semua tombol, item navigasi, checkbox piutang, dan tombol aksi wajib minimal `44px x 44px`.
- **Gerak:** CSS dan View Transitions API saja, tanpa library dan tanpa pantulan. Semua mati saat Reduce Motion aktif.
- **Ikon Home Screen:** tertanam di `index.html` sebagai data URI.
- **Angka Rupiah** tidak boleh patah baris; kartu yang turun bila tidak muat.
- **Kartu Utama `Available Balance` (Home):** latar teal lembut.
  - Satu angka besar `Available Balance` (berwarna merah jika negatif).
  - Tepat di bawahnya cukup 2 info kecil yang ringkas: `Locked savings: Rp ...` dan `Active loans: Rp ...` (tanpa kotak rincian panjang).
- **Checklist Piutang Reversibel (`Loans`):**
  - Item yang baru dicentang di filter `Active` tetap terlihat di tempat dengan teks dicoret lembut dan badge kecil `Marked as paid`.
  - Item yang di-uncheck di filter `Paid` tetap terlihat sementara dengan badge `Marked as unpaid`.
  - Munculkan toast bawah (di atas bottom bar di HP) berdurasi ±6 detik dengan tombol **Undo** yang kontras dan mudah diketuk.

## 6. Grafik (SVG Murni, Ramah Rupiah)
- **Donut Chart (Spending Breakdown):**
  - Di tengah donut tampilkan angka total pengeluaran yang **disingkat** (contoh: `Rp 2.7M` atau `Rp 450K`) agar tidak menabrak pinggiran lingkaran.
  - Legenda diletakkan di samping (desktop) atau di bawah (mobile) dengan **nama kategori penuh, persentase, dan nominal Rupiah lengkap**.
- **Bar Chart (Income vs Expenses — 6 Bulan Terakhir):**
  - Dua batang berdampingan per bulan: Income (`--accent-primary`) dan Expenses (`--accent-warning` atau `--accent-danger`).
  - Sumbu Y menggunakan singkatan Rupiah yang rapi (`0`, `500K`, `2M`).
  - Berikan empty state ramah saat belum ada data transaksi.

## 7. Checklist Kualitas (iOS & Aksesibilitas)
- Semua input form memiliki `font-size: 16px` minimal (mencegah auto-zoom di iOS Safari).
- Fokus keyboard terlihat jelas (`outline: 2px solid var(--accent-primary)`).
- Kontras teks utama dan sekunder tetap terbaca jelas baik di mode terang maupun gelap.