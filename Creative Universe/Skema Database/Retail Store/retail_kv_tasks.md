# retail_kv_tasks

[[Tabel Retail Store]]

Tugas produksi KV yang terkait dengan satu toko.

## Kolom usulan

| Kolom | Tipe logis | Boleh kosong | Kunci |
| --- | --- | --- | --- |
| id | bigint | Tidak | PK |
| store_id | bigint | Tidak | FK |
| title | varchar(180) | Tidak | — |
| vendor_id | bigint | Ya | FK |
| vendor_pic | varchar(180) | Ya | — |
| assignee_user_id | bigint | Ya | FK |
| created_by_user_id | bigint | Tidak | FK |
| status | varchar(40) | Tidak | — |
| deadline_at | datetime | Ya | — |
| completed_at | datetime | Ya | — |
| created_at | datetime | Tidak | — |
| updated_at | datetime | Tidak | — |

## Relasi dan aturan

store_id wajib dan mengacu ke retail_stores. Jika pengguna memilih toko yang sudah ada, gunakan ID toko tersebut. Jika toko belum ada, buat toko dan tugas dalam satu transaksi. Simpan referensi pengiriman untuk mengenali retry. Dua tugas berbeda tetap memiliki ID masing-masing dan dapat memakai store_id yang sama. Indeks pada store_id dan created_at dapat mendukung histori tugas per toko. Pengguna mengacu ke users. vendor_id mengacu ke retail_vendors. PIC vendor tetap dicatat sebagai teks sementara. Kewajiban memilih vendor saat membuat tugas masih perlu ditetapkan. Ketika Leader menyimpan status Kirim Email, completed_at memakai waktu pengiriman email aktual. Waktu pencatatan tersimpan di histori transisi. Deadline penilaian masih terbuka.
