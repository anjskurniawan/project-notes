# operational_settings

Status operasional persisten yang dapat diubah melalui katalog tindakan lokal.

Rujukan alur · `Dashboard Admin dan Operasional` · [[Tabel Dukungan dan Operasional]]

## Kolom yang diimplementasikan

| Kolom | Tipe logis | Boleh kosong | Kunci |
| --- | --- | --- | --- |
| `key` | `varchar(60)` | Tidak | PK |
| `enabled` | `boolean` | Tidak | — |
| `updated_by_user_id` | `bigint` | Ya | FK ke `users.id`; `NULL` untuk pemulihan shell atau akun yang telah dihapus |
| `updated_at` | `timestamp` | Tidak | — |

Migrasi `2026_11_27_000013_create_operational_actions` sudah diterapkan di SQLite lokal. Kunci yang digunakan hanya `local_admin_login`; jika belum ada baris, login lokal berstatus diizinkan. Flag menolak **login baru** pada lingkungan lokal, tidak mencabut sesi yang sudah aktif, tidak mengubah login DORAN, dan diabaikan di luar lingkungan lokal/pengujian. Perubahan disimpan bersama hasil audit. Mode maintenance Laravel tidak disimpan di tabel ini.

Hanya sesi Admin lokal aktif dari loopback yang dapat menjalankan aksi dashboard. Operator lokal dapat mengaktifkan kembali login melalui perintah pemulihan. Jangan simpan rahasia dalam tabel ini.
