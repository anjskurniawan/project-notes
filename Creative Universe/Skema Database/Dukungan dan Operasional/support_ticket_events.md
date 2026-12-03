# support_ticket_events

Riwayat perubahan dan tindak lanjut tiket.

Rujukan alur · `Help and Support` · [[Tabel Dukungan dan Operasional]]

## Kolom yang diterapkan

| Kolom | Tipe logis | Boleh kosong | Kunci |
| --- | --- | --- | --- |
| `id` | `bigint` | Tidak | PK |
| `ticket_id` | `bigint` | Tidak | FK |
| `actor_user_id` | `bigint` | Tidak | FK |
| `previous_status` | `varchar(30)` | Ya | — |
| `new_status` | `varchar(30)` | Tidak | — |
| `note` | `text` | Ya | — |
| `client_request_id` | `varchar(36)` | Ya | UQ bersama `ticket_id` |
| `created_at` | `datetime` | Tidak | — |

## Relasi

- `ticket_id` → `support_tickets`
- `actor_user_id` → `users`

## Aturan blueprint

Catat perubahan yang relevan. Izin membaca riwayat mengikuti cakupan tiket.

Help and Support memakai histori yang sama untuk kedua dashboard. Untuk tiket kendala login, catat tindak lanjut manual dengan kanal email atau WhatsApp, waktu, ringkasan, dan petugas yang mencatat. Catat penugasan, permintaan atau keputusan pengalihan, pembukaan ulang, penyelesaian, dan perubahan status. Ringkasan hasil tiket biasa dapat dibaca pelapor. Alasan pengalihan, pembukaan ulang, dan catatan tindak lanjut tiket login hanya terlihat oleh petugas yang berwenang. Rancang pencatatan pengajuan tiket login tanpa menganggap pelapor memiliki actor_user_id terverifikasi.

## Implementasi lokal

Migrasi tiket juga membuat histori dengan indeks `ticket_id, id`. Peristiwa publik mencatat pembuatan, pengambilan, permintaan informasi, pelanjutan, dan penyelesaian. `previous_status` kosong saat tiket dibuat. `client_request_id` berupa UUID pada aksi perubahan status untuk deduplikasi per tiket. Catatan permintaan informasi dan hasil penanganan dapat dibaca pelapor. Penyimpanan catatan internal belum tersedia.

## Pengalihan dan pembukaan ulang tiket · 30 November 2026

Migrasi 000015 mencatat handoff_action, previous_assignee_user_id, new_assignee_user_id, dan handoff_summary. Alasan dan ringkasan tindakan pengalihan dan pembukaan ulang dibatasi bagi petugas.
