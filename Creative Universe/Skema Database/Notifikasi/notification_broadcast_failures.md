# notification_broadcast_failures

[[Tabel Notifikasi]]

Migrasi 000017. ID adalah PK, user_id mereferensikan users. attempts menyimpan jumlah percobaan. status dapat berupa pending, recovered, exhausted, atau cancelled. next_attempt_at dan last_failed_at menyimpan waktu antrean dan kegagalan. Indeks status serta next_attempt_at mendukung scheduler. Baris berisi metadata pemulihan sinyal tanpa isi pesan atau notifikasi.

## Pemulihan sinyal pertama notifikasi

Migrasi 000022 menambah notification_id nullable dengan FK ke notifications dan kombinasi unik notification_id serta user_id. NULL dipakai baris kegagalan lama. attempts=0 menandai antrean pertama dan last_failed_at pada kondisi ini berisi waktu pencatatan awal, belum menunjukkan kegagalan. Baris attempts=0 tidak tampil dalam audit kegagalan.
