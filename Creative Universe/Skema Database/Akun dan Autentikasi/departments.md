# departments

Daftar divisi yang dipilih saat onboarding.

Rujukan alur · `Onboarding dan Persetujuan Creative` · [[Tabel Akun dan Autentikasi]]

## Kolom usulan

| Kolom | Tipe logis | Boleh kosong | Kunci |
| --- | --- | --- | --- |
| `id` | `bigint` | Tidak | PK |
| `code` | `varchar(50)` | Tidak | UQ |
| `name` | `varchar(150)` | Tidak | — |

## Aturan dan keputusan terbuka

Gunakan kode stabil untuk mengenali Creative. Katalog divisi dikelola di Creative Universe. Perubahan di Doran tidak disinkronkan otomatis ke tabel ini.

## Implementasi onboarding awal

Migrasi awal menambahkan data Creative. Divisi lain memerlukan data katalog yang dikonfirmasi.
