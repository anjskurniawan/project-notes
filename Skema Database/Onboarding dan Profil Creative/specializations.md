# specializations

Katalog spesialisasi anggota Creative.

Rujukan alur · `Profil Anggota Divisi Creative` · [[Tabel Onboarding dan Profil Creative]]

## Kolom usulan

| Kolom | Tipe logis | Boleh kosong | Kunci |
| --- | --- | --- | --- |
| `id` | `bigint` | Tidak | PK |
| `code` | `varchar(60)` | Tidak | UQ |
| `name` | `varchar(150)` | Tidak | — |

## Aturan dan keputusan terbuka

Tabel bersyarat jika spesialisasi dikelola terpisah. Pastikan maknanya konsisten dengan role dan jabatan.

Untuk ODCS Design, kategori pilihan Pengorder Kerja memakai identitas spesialisasi yang sama untuk pencocokan Creative Designer. Rancangan konfigurasi kategori Design perlu merujuk ke identitas tersebut agar daftar kategori dan keahlian Designer tidak memiliki pemetaan yang bertentangan. Prioritas, panduan brief, dan kuota revisi tetap menjadi konfigurasi ODCS.

Untuk ODCS Design, usulkan rujukan dari konfigurasi kategori ke aturan Matriks Kuadran Design. Aturan yang dirujuk menentukan kuadran Q1–Q4 agar data prioritas tidak dikelola terpisah. Definisi kuadran ada di Matriks Kuadran Design. Pemetaan katalog dan perlakuan kategori yang belum dipetakan masih terbuka.
