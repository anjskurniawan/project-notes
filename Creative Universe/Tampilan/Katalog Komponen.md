# Katalog Komponen

[[Tampilan]]

Tempat mencari komponen seluruh Creative Universe berdasarkan ID, nama, dan area pemilik. Setiap komponen memiliki satu catatan dan satu baris di katalog. Komponen yang digunakan pada beberapa view tetap memakai ID yang sama. Daftar pemakaian diperbarui saat view mulai dirinci.

Status di tabel merujuk pada rancangan dan prototipe. Starter frontend lokal per 3 Desember 2026 belum memuat komponen portal di bawah ini. ID dan spesifikasinya tetap menjadi acuan. Lihat [[Spesifikasi Teknis dan Deployment]].

| ID | Komponen | Area pemilik | View pemakai | Status |
| --- | --- | --- | --- | --- |
| CMP-001 | [[Form Login]] | Main App / Akses Portal | Login | Prototipe UI |
| CMP-002 | [[Daftar Percakapan]] | Main App / Messages | Messages | Draf |
| CMP-003 | [[Daftar Notifikasi]] | Main App / Notifikasi | Pusat Notifikasi | Draf |
| CMP-006 | [[Navbar Portal]] | Main App / Home dan Navigasi | Home, Messages, Pusat Notifikasi, Pengaturan Akun | Draf |
| CMP-007 | [[Sapaan Home]] | Main App / Home dan Navigasi | Home | Draf |
| CMP-008 | [[Daftar Aplikasi]] | Main App / Home dan Navigasi | Home | Draf |
| CMP-009 | [[Menu Pintasan Aplikasi]] | Main App / Home dan Navigasi | Navigasi portal | Draf |
| CMP-010 | [[Menu Akun Portal]] | Main App / Home dan Navigasi | Navigasi portal | Draf |
| CMP-011 | [[Panel Ringkas Messages]] | Main App / Messages | Navigasi portal | Draf |
| CMP-012 | [[Panel Thread dan Composer]] | Main App / Messages | Messages | Draf |
| CMP-013 | [[Panel Chat Baru]] | Main App / Messages | Messages | Draf |
| CMP-014 | [[Panel Detail Percakapan]] | Main App / Messages | Messages | Draf |
| CMP-015 | [[Panel Ringkas Notifikasi]] | Main App / Notifikasi | Navigasi portal | Draf |
| CMP-016 | [[Kartu Notifikasi]] | Main App / Notifikasi | Pusat Notifikasi | Draf |
| CMP-017 | [[Navigasi Pengaturan]] | Main App / Pengaturan Akun | Pengaturan Akun | Draf |
| CMP-018 | [[Editor Profil]] | Main App / Pengaturan Akun | Pengaturan Akun | Draf |
| CMP-019 | [[Editor Foto Profil]] | Main App / Pengaturan Akun | Pengaturan Akun | Draf |
| CMP-020 | [[Kontrol Preferensi Antarmuka]] | Main App / Pengaturan Akun | Pengaturan Akun | Draf |
| CMP-021 | [[Akses Bantuan Akun]] | Main App / Help and Support | Pengaturan Akun, Help and Support | Draf |
| CMP-022 | [[Navigasi Dashboard Admin]] | Main App / Dashboard Admin | Dashboard Admin | Draf |
| CMP-023 | [[Ringkasan Sistem dan Akun]] | Main App / Dashboard Admin | Dashboard Admin | Draf |
| CMP-024 | [[Direktori dan Editor Akun]] | Main App / Dashboard Admin | Dashboard Admin | Draf |
| CMP-025 | [[Daftar Aktivitas Admin]] | Main App / Dashboard Admin | Dashboard Admin | Draf |
| CMP-026 | [[Panel Maintenance]] | Main App / Dashboard Admin | Dashboard Admin | Draf |
| CMP-028 | [[Navigasi Inbox Messages]] | Main App / Messages | Messages | Draf |
| CMP-030 | [[Form Onboarding]] | Main App / Akses Portal | Onboarding | Draf |
| CMP-031 | [[Panel Status Persetujuan]] | Main App / Akses Portal | Menunggu Persetujuan | Draf |
| CMP-032 | [[Form Laporan Kendala]] | Main App / Help and Support | Help and Support | Draf |
| CMP-033 | [[Daftar dan Detail Tiket]] | Main App / Help and Support | Help and Support, Dashboard Pimpinan, Dashboard Admin | Draf |
| CMP-034 | [[Panel Antrean Keputusan]] | Main App / Dashboard Pimpinan | Dashboard Pimpinan | Draf |
| CMP-035 | [[Panel Rekam Kerja Creative]] | Main App / Dashboard Pimpinan | Dashboard Pimpinan | Draf |

ID baru mengikuti urutan berikutnya. ID yang sudah diarsipkan tidak dipakai ulang. ID tetap saat komponen berganti nama, pindah folder, atau dipakai ulang. Perbedaan isi karena peran atau status dicatat sebagai varian bila fungsi dan aturan interaksinya sama.

Pada antarmuka uji lokal 1 Desember 2026, CMP-001, CMP-030, CMP-031, dan CMP-008 terhubung ke API Laravel melalui HTML polos. Bentuk pengujian ini mengikuti [[Tampilan Main App#Antarmuka pengujian backend]]. Status pada tabel mengikuti review rancangan visual masing-masing komponen.

Navigasi HTML polos menggunakan tautan per halaman pada CMP-006 Navbar Portal. Rute CMP-001, CMP-030, CMP-031 dan Home tercantum di [[Tampilan Main App#Rute frontend Main App]].

## Monitor / Toolbar

FigCraft `Monitor / Toolbar` (8047) memiliki lima komponen produk dengan modul React terpisah di `frontend/components/monitor/toolbar/`: `TopBar` (8076), `TopBarBreadcrumbs` (8055), `TopBarConnectionStatus` (8400), `TopBarInfoButton` (8405), dan `TopBarRefreshButton` (8074). `frontend/components/monitor/Toolbar.tsx` mempertahankan import Code Connect yang ada, termasuk alias `Toolbar` untuk `TopBar`.

Verifikasi lokal: lint, build, breadcrumb Overview, buka panel informasi dan tutup dengan Escape. Breadcrumb aktif, status koneksi, Info, dan Refresh memakai tooltip bersama Sidebar, dengan penempatan di bawah Toolbar. Hover dan Escape diuji di browser; keenam rute dashboard Agents diperiksa tanpa atribut `title` pada konten. Ikon status koneksi dan Refresh berasal dari vektor FigCraft; warna Hover, Pressed, Disabled/Offline, Error dan ring focus diselaraskan dengan contoh Light/Dark. Browser memverifikasi 30 spesimen, callback retry dengan data uji, serta reduced motion. Status koneksi pada halaman masih contoh; error/retry koneksi live belum terverifikasi.

## Monitor / Header

`PageHeader` (8650), `PageHeaderTitle` (8645), dan `PageHeaderDescription` (8648) tersedia sebagai komponen React terpisah di `frontend/components/monitor/header/`, dipakai oleh keenam rute dashboard Agents dan ditautkan lewat Code Connect. `Show Subtitle` menjadi `showSubtitle`; judul dan deskripsi disuplai oleh route.

Browser memverifikasi Light/Dark, title-only tanpa celah, serta wrapping pada lebar 240 px dengan font SF Pro Medium. Setelah penyesuaian optical sizing dan tracking khusus subtitle, contoh panjang pada 240 px memiliki pemenggalan baris yang sama dengan FigCraft (subtitle 28 px; header 62 px). Pada 180 px teks membungkus alami tanpa clipping atau overflow. Bagian Apple Text pair adalah referensi, bukan komponen produk.

## Monitor / Overview · Metric Cards

`MetricLabel` (8716), `MetricValue` (8718), `MetricCardSurface` (8732), dan `MetricCard` (8733) reusable dan terhubung via Code Connect di section 8713. Overview memakai enam pasangan label/nilai contoh FigCraft; halaman Agents mempertahankan data contohnya sendiri. Tidak ada state interaksi pada kartu statis.

Browser memverifikasi kedua appearance, kartu 162 × 96 px dan susunan tiga kolom pada lebar konten 534 px, wrapping tanpa overflow, serta pemasangan pada rute Overview dan Agents. Section Overview 8829 tidak termasuk pekerjaan Metric Cards.

## Monitor / Overview · Agent Table (8829)

Sembilan komponen reusable di `frontend/components/monitor/overview/` terhubung lewat Code Connect: AgentInitialBadge, AgentStatusIndicator, AgentIdentityCell, AgentColumnHeaderCell, AgentColumnHeader, AgentTableRow, AgentTable, AgentSectionHeading, dan AgentSection. Halaman Overview merender tabel ringkasan lima agent dari data contoh. Pencarian, filter, dan group tetap di halaman Agents. Frontend saja.

Browser memverifikasi lima kolom sejajar, tinggi tabel 230 px (header 40 px, baris 38 px), token status Light/Dark, dan scroll horizontal yang tetap di dalam tabel pada layar sempit. Lint dan build lulus.

## Monitor / Tasks 06, Agents Roster, Task History, Settings

Section `9464` dipakai sebagai Recent Tasks di Overview, `12246` sebagai roster dan group di Agents, `12657` pada Task History, dan `10412` sebagai Preferences di Settings. Library ada di `frontend/components/monitor/{recent-tasks,agents-roster,task-history,settings}`. Sebanyak 23 mapping baru tersimpan di FigCraft dan manifest repo; 52 mapping lama dipertahankan. Browser memverifikasi navigasi View history, pencarian ID dan clear, pencarian roster dan grup, serta edit/save/reset Settings dalam view. Data task dan koneksi adalah contoh; preferences tidak mengubah runtime atau disimpan lintas reload. Build dan lint lulus.

### Viewport dashboard Agents

Layout Next.js pada keluarga rute `/admin/dashboard/agents` menahan Sidebar dan Toolbar di viewport. Hanya `main` di bawah Toolbar yang menjadi area scroll; ketika berpindah menu, konten baru mulai dari atas. Scope layout ini desktop saja. Sidebar mulai Expanded dan bisa di-collapse secara manual; tidak ada aturan auto-collapse untuk mobile. Uji desktop menunjukkan posisi Sidebar dan Toolbar tetap, document scroll tidak berpindah, dan panel Info tetap bisa dibuka setelah scroll.
