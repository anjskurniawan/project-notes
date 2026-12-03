# Daftar dan Detail Tiket

ID **CMP-033** · **Draf**

- **Pemakaian** — Help and Support, Dashboard Pimpinan, Dashboard Admin.
- **Kebutuhan dan interaksi** — Daftar pelapor hanya memuat tiket biasa miliknya. Detail menunjukkan status, petugas, dan progres yang boleh dibaca. Pada daftar petugas, pisahkan tiket biasa di antrean bersama dan tiket login sesuai penanganannya. Satu tiket mempunyai satu petugas aktif. Detail tiket login untuk petugas berwenang menampilkan email, WhatsApp, dan riwayat tindak lanjut manual.
- **Acuan kebutuhan** — Help and Support.

## Status implementasi terminal

Daftar tiket memiliki filter status dan paginasi. Detail menampilkan pelapor, petugas, laporan, status, histori, dan aksi sesuai izin. Keduanya memakai API Help and Support. Percakapan tertaut muncul untuk peserta yang berwenang.

## Unduh bukti laporan

Detail menampilkan nama bukti dan tindakan unduh bila file dilampirkan. Izin diperiksa kembali saat unduhan diminta.
