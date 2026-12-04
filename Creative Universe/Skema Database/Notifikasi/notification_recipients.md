# notification_recipients

Penerima dan status baca per pengguna.

Rujukan alur · `Pusat Notifikasi` · [[Tabel Notifikasi]]

## Kolom usulan

| Kolom | Tipe logis | Boleh kosong | Kunci |
| --- | --- | --- | --- |
| `notification_id` | `bigint` | Tidak | PK/FK |
| `user_id` | `bigint` | Tidak | PK/FK |
| `read_at` | `datetime` | Ya | — |

## Relasi

- `notification_id` → `notifications`
- `user_id` → `users`

## Aturan dan keputusan terbuka

Primary key gabungan. Simpan data sebelum pembaruan Pusher. Status baca milik masing-masing penerima.

Status baca dicatat per penerima. Konfirmasi pemicu baca dari Pusat Notifikasi. Periksa kembali hak terhadap objek tujuan ketika notifikasi dibuka.

Tandai semua dibaca mengubah status per penerima. Badge membaca total belum dibaca tanpa bergantung pada filter. Pengelompokan pesan di UI tidak menggandakan peristiwa tersimpan. Patokan retensi adalah 90 hari sejak read_at. Penghapusan satu penerima tidak mengubah status atau histori penerima lain.

## Implementasi lokal

Tabel dibuat dengan PK gabungan `notification_id` dan `user_id`, kolom `read_at` nullable, serta indeks `user_id, read_at`. Membaca satu atau semua hanya mengubah data pengguna bersangkutan. Event realtime tidak berisi konten dan informasi notifikasi diambil kembali lewat API.
