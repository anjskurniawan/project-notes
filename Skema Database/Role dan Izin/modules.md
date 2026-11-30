# modules

Katalog portal dan Sub App jika dikelola di database.

Rujukan alur · `Struktur Portal dan Modul` · [[Tabel Role dan Izin]]

## Kolom usulan

| Kolom | Tipe logis | Boleh kosong | Kunci |
| --- | --- | --- | --- |
| `id` | `bigint` | Tidak | PK |
| `code` | `varchar(60)` | Tidak | UQ |
| `name` | `varchar(150)` | Tidak | — |
| `kind` | `varchar(20)` | Tidak | — |
| `route` | `varchar(300)` | Tidak | — |

## Aturan dan keputusan terbuka

Tabel bersyarat. Jika modul ditetapkan di kode, sepakati bagaimana aturan izin mereferensikan kode modul.
