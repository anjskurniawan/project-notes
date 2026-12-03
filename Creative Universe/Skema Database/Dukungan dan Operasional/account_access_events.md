# account_access_events

[[Tabel Dukungan dan Operasional]]

Audit perubahan akses akun. Satu baris dibuat jika status benar-benar berubah.

| Kolom | Tipe logis | Aturan |
| --- | --- | --- |
| id | bigint | PK |
| actor_id | bigint | FK users untuk tindakan manual oleh pengelola yang berwenang. Pembukaan otomatis perlu dicatat sebagai tindakan sistem. |
| user_id | bigint | FK users. Akun yang terdampak. |
| previous_status | string | active atau suspended |
| new_status | string | active atau suspended |
| reason | text | Alasan wajib diisi pengelola saat menangguhkan akun. |
| created_at | datetime | Waktu tindakan. |

Simpan perubahan users dan baris audit pada transaksi yang sama. Percobaan ulang dengan status yang sama tidak membuat baris baru. Histori perlu menunjukkan apakah penangguhan berakhir karena jadwal atau dibuka manual.
