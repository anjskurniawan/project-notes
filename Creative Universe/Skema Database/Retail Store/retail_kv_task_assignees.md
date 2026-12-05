# retail_kv_task_assignees

[[Tabel Retail Store]]

Menyimpan penugasan desainer untuk setiap tugas KV.

| Kolom | Tipe logis | Boleh kosong | Kunci |
| --- | --- | --- | --- |
| task_id | bigint | Tidak | PK, FK |
| user_id | bigint | Tidak | PK, FK |

task_id mengacu ke [[retail_kv_tasks]] dan user_id mengacu ke users. Pasangan task_id dan user_id unik agar satu desainer hanya tercatat sekali pada satu tugas. Saat tugas dibuat, Manajer memilih satu atau lebih desainer. Hanya Manajer yang dapat mengubah daftar penugasan.
