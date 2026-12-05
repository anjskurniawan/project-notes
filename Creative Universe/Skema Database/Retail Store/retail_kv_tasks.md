# retail_kv_tasks

[[Tabel Retail Store]]

Tugas produksi KV yang terkait dengan satu toko.

## Kolom usulan

| Kolom | Tipe logis | Boleh kosong | Kunci |
| --- | --- | --- | --- |
| id | bigint | Tidak | PK |
| store_id | bigint | Tidak | FK |
| title | varchar(180) | Tidak | — |
| vendor_id | bigint | Tidak | FK |
| vendor_pic | varchar(180) | Ya | — |
| created_by_user_id | bigint | Tidak | FK |
| status | varchar(40) | Tidak | — |
| deadline_at | datetime | Ya | — |
| completed_at | datetime | Ya | — |
| created_at | datetime | Tidak | — |
| updated_at | datetime | Tidak | — |

## Relasi dan aturan

store_id wajib dan mengacu ke retail_stores. Hanya Manajer yang dapat membuat tugas KV. created_by_user_id merekam akun Manajer yang menyimpan tugas. Jika Manajer memilih toko yang sudah ada, gunakan ID toko tersebut. Jika toko belum ada, buat toko dan tugas dalam satu transaksi. Simpan referensi pengiriman untuk mengenali retry. Dua tugas berbeda tetap memiliki ID masing-masing dan dapat memakai store_id yang sama. Indeks pada store_id dan created_at dapat mendukung histori tugas per toko. Hanya Manajer yang dapat menetapkan dan mengganti desainer. Setiap tugas dibuat dengan satu atau lebih desainer yang disimpan melalui [[retail_kv_task_assignees]]. Daftar CC untuk akses baca tugas disimpan melalui [[retail_kv_task_cc]]. Pengguna mengacu ke users. vendor_id wajib saat tugas dibuat dan mengacu ke retail_vendors. vendor_pic menyimpan data kontak opsional PIC vendor pada tugas. Ketika Leader menyimpan status Kirim Email, completed_at memakai waktu pengiriman email aktual. Waktu pencatatan tersimpan di histori transisi. Status Batal tetap disimpan pada tugas. Alasan dan waktu pembatalan dicatat pada histori. deadline_at menyimpan deadline terbaru untuk laporan ketepatan waktu. Simpan deadline awal dan setiap perubahan di [[retail_kv_task_events]].
