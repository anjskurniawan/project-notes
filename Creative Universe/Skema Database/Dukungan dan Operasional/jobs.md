# jobs

[[Tabel Dukungan dan Operasional]]

Antrean persisten internal Laravel saat `QUEUE_CONNECTION=database`. Worker mengambil pekerjaan dari tabel ini, termasuk probe kesehatan antrean. API operasional menampilkan jumlah dan status worker. Payload pekerjaan tetap internal.

| Kolom | Tipe | Aturan |
| --- | --- | --- |
| `id` | bigint unsigned | Primary key, auto-increment |
| `queue` | varchar(255) | Wajib, berindeks |
| `payload` | longtext | Wajib, serialisasi pekerjaan Laravel |
| `attempts` | tinyint unsigned | Wajib, jumlah percobaan |
| `reserved_at` | integer unsigned | Timestamp Unix, boleh kosong sebelum diambil worker |
| `available_at` | integer unsigned | Timestamp Unix saat pekerjaan tersedia |
| `created_at` | integer unsigned | Timestamp Unix saat pekerjaan dibuat |

Migrasi `2026_11_30_000023_create_jobs_table` mengikuti struktur database queue Laravel 10. Worker menghapus baris yang selesai. Pekerjaan gagal mengikuti konfigurasi Laravel untuk `failed_jobs`.
