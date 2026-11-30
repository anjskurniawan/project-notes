# roles

Katalog role aplikasi dan batas slot penetapan.

Rujukan alur · `Peran dan Hak Akses` · [[Tabel Role dan Izin]]

## Kolom usulan

| Kolom | Tipe logis | Boleh kosong | Kunci |
| --- | --- | --- | --- |
| `id` | `bigint` | Tidak | PK |
| `code` | `varchar(60)` | Tidak | UQ |
| `name` | `varchar(150)` | Tidak | — |
| `active_slot_limit` | `integer` | Ya | — |

## Aturan dan keputusan terbuka

Manajer Creative Production dan SPV Creative Designer masing-masing punya satu slot. Daftar enam role onboarding mengikuti catatan hak akses.

Assessment HRD menggunakan izin tambahan yang diberikan Admin kepada akun User melalui rancangan user_permissions. Izin ini tidak menjadi entri role.

## Implementasi onboarding awal

Migrasi onboarding menambahkan User dan enam role Creative. Batas slot Manajer dan SPV diperiksa saat keputusan disimpan.
