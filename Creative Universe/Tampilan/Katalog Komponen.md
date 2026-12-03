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
