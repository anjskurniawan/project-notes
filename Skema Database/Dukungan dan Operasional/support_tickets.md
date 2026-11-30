# support_tickets

Tiket bantuan yang masuk ke dashboard dan bisa ditautkan ke chat.

Rujukan alur · `Help and Support` · [[Tabel Dukungan dan Operasional]]

## Kolom usulan

| Kolom | Tipe logis | Boleh kosong | Kunci |
| --- | --- | --- | --- |
| `id` | `bigint` | Tidak | PK |
| `reporter_user_id` | `bigint` | Tidak | FK |
| `module_code` | `varchar(60)` | Ya | — |
| `summary` | `varchar(200)` | Tidak | — |
| `description` | `text` | Tidak | — |
| `status` | `varchar(30)` | Tidak | — |
| `assignee_user_id` | `bigint` | Ya | FK |
| `conversation_id` | `bigint` | Ya | FK/UQ |
| `created_at` | `datetime` | Tidak | — |
| `updated_at` | `datetime` | Tidak | — |
| `resolved_at` | `datetime` | Ya | — |

## Relasi

- `reporter_user_id` → `users`
- `assignee_user_id` → `users`
- `conversation_id` → `conversations`

## Aturan dan keputusan terbuka

Pengambilan tiket dan pembukaan chat perlu mencegah penugasan atau percakapan ganda.

Admin, Manajer, dan SPV melihat antrean yang sama. Proses kendala menetapkan satu penanggung jawab aktif. Orang lain tidak dapat mengambil tiket yang sama selama petugas aktif masih menangani. Kebijakan pemindahan dan pembukaan ulang masih usulan.
