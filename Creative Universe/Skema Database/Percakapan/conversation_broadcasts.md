# conversation_broadcasts

[[Tabel Percakapan]]

Migrasi 000021 menyimpan sinyal per pesan. message_id adalah PK dan FK ke messages. conversation_id adalah FK ke conversations. Kedua FK memakai CASCADE saat penghapusan. attempts menghitung kegagalan, status adalah pending atau exhausted, next_attempt_at menyatakan jadwal atau lease, dan last_failed_at menyatakan waktu kegagalan terakhir. Rekaman terkirim dihapus. Isi pesan tetap berada di tabel messages.
