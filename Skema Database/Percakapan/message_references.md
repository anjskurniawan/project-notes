# message_references

Referensi pesan ke objek lain dalam Creative Universe.

Rujukan alur · `Percakapan Langsung dan Grup Task` · [[Tabel Percakapan]]

## Kolom usulan

| Kolom | Tipe logis | Boleh kosong | Kunci |
| --- | --- | --- | --- |
| `id` | `bigint` | Tidak | PK |
| `message_id` | `bigint` | Tidak | FK |
| `target_type` | `varchar(60)` | Tidak | — |
| `target_id` | `varchar(150)` | Tidak | — |

## Relasi

- `message_id` → `messages`

## Aturan dan keputusan terbuka

Tabel bersyarat untuk mention proyek, Calendar, atau objek internal lain. Pemeriksaan izin tujuan tetap diperlukan.
