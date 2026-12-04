# retail_kv_task_events

[[Tabel Retail Store]]

Riwayat perubahan tugas untuk audit dan perhitungan durasi tahap.

## Kolom usulan

| Kolom | Tipe logis | Boleh kosong | Kunci |
| --- | --- | --- | --- |
| id | bigint | Tidak | PK |
| task_id | bigint | Tidak | FK |
| actor_user_id | bigint | Ya | FK |
| event_type | varchar(50) | Tidak | — |
| previous_status | varchar(40) | Ya | — |
| new_status | varchar(40) | Ya | — |
| previous_deadline_at | datetime | Ya | — |
| new_deadline_at | datetime | Ya | — |
| reviewed_file_id | bigint | Ya | FK |
| note | text | Ya | — |
| occurred_at | datetime | Tidak | — |

## Relasi dan aturan

Relasi ke retail_kv_tasks, users dan retail_kv_task_files. Jenis peristiwa dapat mencakup transisi status, perubahan deadline, review file, dan hasil email. Untuk seluruh transisi status KV, actor_user_id merekam Leader yang menyimpan transisi. Pada ACC Draft dan Approve Design, simpan identitas pencatat serta keputusan CEO di luar portal secara terpisah. Catat waktu ACC dan reviewed_file_id untuk versi draft atau desain final yang disetujui. Pada Kirim Email, simpan waktu pengiriman aktual yang dilaporkan dan waktu Leader mencatat status.
