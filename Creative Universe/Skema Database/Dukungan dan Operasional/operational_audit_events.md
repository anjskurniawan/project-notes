# operational_audit_events

Audit aksi administratif dan operasional.

Rujukan alur · `Dashboard Admin dan Operasional` · [[Tabel Dukungan dan Operasional]]

## Kolom yang diimplementasikan

| Kolom | Tipe logis | Boleh kosong | Kunci |
| --- | --- | --- | --- |
| `id` | `bigint` | Tidak | PK |
| `actor_user_id` | `bigint` | Ya | FK |
| `action` | `varchar(80)` | Tidak | — |
| `target_type` | `varchar(60)` | Tidak | — |
| `environment` | `varchar(30)` | Tidak | — |
| `source` | `varchar(15)` | Tidak | `dashboard` atau `cli` |
| `status` | `varchar(30)` | Tidak | — |
| `requested_at` | `datetime` | Tidak | — |
| `completed_at` | `datetime` | Ya | — |
| `execution_reference` | UUID | Tidak | Unik |
| `result_code` | `varchar(60)` | Ya | — |
| `affected_count` | `unsigned integer` | Ya | — |

## Relasi

- `actor_user_id` → `users.id`; `NULL` untuk pemulihan CLI atau jika akun dihapus.

## Aturan dan keputusan terbuka

Jangan simpan rahasia pada log. Retensi dan cakupan akses perlu disepakati.

Dashboard Admin hanya dapat diakses Admin. Usulan audit mencatat ekspor log, retry operasi, dan tindakan terhadap sesi atau akses dengan izin terpisah. Patokan retensi awal untuk audit tindakan sensitif adalah 12 bulan. Data dengan kewajiban simpan mengikuti pengecualian retensi portal.

Migrasi `2026_11_27_000013_create_operational_actions` diterapkan di SQLite lokal. Tindakan yang diterima dicatat `running`, lalu `succeeded`, `blocked`, atau `failed`. Hasil gagal pada native maintenance dapat memerlukan pemeriksaan ulang status. `affected_count` hanya menyimpan jumlah pada cleanup, bukan isi token atau akun. Aksi memakai target bertipe tetap, tanpa `target_id` pada implementasi ini. Baca 20 catatan terakhir atau cari UUID. Tidak ada cleanup riwayat otomatis.

## Pemulihan kredensial Admin lokal terakhir · 30 November 2026

Migrasi 000019 menambah target_user_id nullable sebagai FK users dengan ON DELETE SET NULL. Pemulihan kredensial Admin terakhir memakai target_type user, target_user_id akun, source cli, dan actor_user_id null. Baris audit tidak berisi kata sandi atau hash.
