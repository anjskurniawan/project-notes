# account_access_events

[[Tabel Dukungan dan Operasional]]

Audit perubahan akses akun. Satu baris dibuat jika status benar-benar berubah.

| Kolom | Tipe logis | Aturan |
| --- | --- | --- |
| id | bigint | PK |
| actor_id | bigint | FK users. Admin yang mengambil tindakan. |
| user_id | bigint | FK users. Akun yang terdampak. |
| previous_status | string | active atau suspended |
| new_status | string | active atau suspended |
| reason | text | Alasan yang wajib diisi Admin. |
| created_at | datetime | Waktu tindakan. |

Simpan perubahan users dan baris audit pada transaksi yang sama. Percobaan ulang dengan status yang sama tidak membuat baris baru.
