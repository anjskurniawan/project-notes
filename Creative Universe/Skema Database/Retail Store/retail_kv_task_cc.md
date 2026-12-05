# retail_kv_task_cc

[[Tabel Retail Store]]

Menyimpan pengguna yang mengikuti tugas KV melalui CC di portal.

| Kolom | Tipe logis | Boleh kosong | Kunci |
| --- | --- | --- | --- |
| task_id | bigint | Tidak | PK, FK |
| user_id | bigint | Tidak | PK, FK |

task_id mengacu ke [[retail_kv_tasks]] dan user_id mengacu ke users. Pasangan task_id dan user_id unik. Hanya Manajer yang dapat menambah atau menghapus baris penugasan CC. Relasi ini memberikan akses baca pada tugas terkait di submenu KV Retail.
