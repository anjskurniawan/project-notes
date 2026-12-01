# Hermes Agent

Dokumentasi rancangan dan kesiapan tim agent Creative Universe. Terakhir diperiksa **1 Desember 2026**.

**Konfigurasi lima profil tim dalam satu halaman:** [[Konfigurasi Tim Hermes]].

## Susunan tim

| Profil | Peran | Bukti terkuat saat ini |
| --- | --- | --- |
| [[CREACODE]] | Lead Creative Universe | Membuat kartu QA, membekukan kandidat, dan menjalankan uji dasar Laravel |
| [[Canvas]] | Frontend | Pilot dan draf dari bahan yang disediakan, belum eksekusi repo |
| [[Core]] | Backend | Inspeksi backend read-only selesai; persona sudah menunjuk CREACODE, handoff baru belum diuji |
| [[Forge]] | Build dan runtime lokal | Pilot berbasis bukti sintetis; belum membuktikan build nyata |
| [[Lens]] | QA independen | Pilot berbasis bukti sintetis; audit browser nyata belum dimulai |

## Keputusan yang berlaku

- CREACODE adalah satu Lead untuk seluruh proyek, bukan hanya Main App.
- CREACODE memilih worker, mengatur urutan, menyiapkan prasyarat, dan memverifikasi bukti. Pemilik proyek tidak perlu memilih worker atau mengulang persetujuan untuk langkah rutin yang sudah diizinkan.
- Board proyek: `creative-universe`. Penugasan, eksekusi, dan penerimaan hasil adalah tiga tahap yang berbeda. `done` tidak otomatis berarti QA lulus atau siap rilis.
- Koneksi gateway `Online` berarti profil terhubung, bukan sedang bekerja. Status `Idle` pernah tidak sesuai dengan aktivitas sesi CLI CREACODE.

## Operasional

Baca [[Alur Kerja dan Verifikasi Agent]] untuk alur penugasan, batas akses, bukti audit terakhir, dan urutan perbaikan yang diusulkan. Kembali ke [[Creative Universe]].
