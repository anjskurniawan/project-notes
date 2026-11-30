# retail_kv_task_files

[[Tabel Retail Store]]

File pendukung dan versi draft atau desain per tugas.

## Kolom usulan

| Kolom | Tipe logis | Boleh kosong | Kunci |
| --- | --- | --- | --- |
| id | bigint | Tidak | PK |
| task_id | bigint | Tidak | FK |
| uploaded_by_user_id | bigint | Tidak | FK |
| kind | varchar(30) | Tidak | — |
| original_name | varchar(255) | Tidak | — |
| storage_key | varchar(500) | Tidak | — |
| version_no | integer | Ya | — |
| uploaded_at | datetime | Tidak | — |

## Relasi dan aturan

task_id mengacu ke retail_kv_tasks. Pengunggah mengacu ke users. Aturan nomor versi dan akses unduh mengikuti tugas.
