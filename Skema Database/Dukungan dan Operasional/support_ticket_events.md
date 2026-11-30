# support_ticket_events

Riwayat perubahan dan tindak lanjut tiket.

Rujukan alur · `Help and Support` · [[Tabel Dukungan dan Operasional]]

## Kolom usulan

| Kolom | Tipe logis | Boleh kosong | Kunci |
| --- | --- | --- | --- |
| `id` | `bigint` | Tidak | PK |
| `ticket_id` | `bigint` | Tidak | FK |
| `actor_user_id` | `bigint` | Tidak | FK |
| `previous_status` | `varchar(30)` | Ya | — |
| `new_status` | `varchar(30)` | Ya | — |
| `note` | `text` | Ya | — |
| `created_at` | `datetime` | Tidak | — |

## Relasi

- `ticket_id` → `support_tickets`
- `actor_user_id` → `users`

## Aturan dan keputusan terbuka

Catat perubahan yang relevan. Izin membaca riwayat mengikuti cakupan tiket.

Help and Support memakai histori yang sama untuk kedua dashboard. Usulkan pencatatan peristiwa penugasan, alih tugas, pengalihan teknis, penutupan, serta perubahan status. Visibilitas catatan internal perlu diputuskan.
