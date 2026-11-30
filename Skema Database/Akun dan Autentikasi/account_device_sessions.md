# account_device_sessions

[[Tabel Akun dan Autentikasi]]

Mencatat metadata sesi per perangkat dan status pencabutan. Token mentah berada di sesi Laravel. Database menyimpan hash token, bukan cookie atau token asli.

| Kolom | Fungsi |
| --- | --- |
| id, user_id | Identitas sesi perangkat dan pemilik |
| token_hash | Hash SHA-256 untuk mencocokkan sesi Laravel |
| provider, device_label | Sumber login dan label browser/perangkat sederhana |
| session_version | Versi akses akun ketika sesi dibuat |
| created_at, last_activity_at, revoked_at | Waktu dibuat, aktivitas terakhir, dan pencabutan |

Sesi lama yang belum memiliki catatan didaftarkan pada permintaan privat berikutnya. Daftar perangkat hanya menampilkan sesi yang belum dicabut, sesuai versi akun dan masih dalam batas tidak aktif sesi Laravel.
