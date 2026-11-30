# auth_audit_events

Riwayat percobaan autentikasi untuk audit dan daftar aktivitas login.

Rujukan alur · `Autentikasi dan Sesi` · [[Tabel Akun dan Autentikasi]]

## Kolom usulan

| Kolom | Tipe logis | Boleh kosong | Kunci |
| --- | --- | --- | --- |
| `id` | `bigint` | Tidak | PK |
| `user_id` | `bigint` | Ya | FK |
| `provider` | `varchar(20)` | Tidak | — |
| `outcome` | `varchar(30)` | Tidak | — |
| `reason_code` | `varchar(50)` | Ya | — |
| `created_at` | `datetime` | Tidak | — |

## Relasi

- `user_id` → `users`

## Aturan dan keputusan terbuka

Jangan simpan kredensial atau token. Usulkan indeks user_id dan created_at.

Bedakan autentikasi ditolak, gangguan provider, dan identitas provider yang tidak lengkap. user_id dapat kosong sebelum identitas berhasil dikenali. Pertimbangkan referensi permintaan untuk penelusuran. Masa retensi dan metadata perangkat yang boleh disimpan masih terbuka.

## Perangkat dan riwayat login

Menu Pengaturan akun menyediakan Perangkat aktif dan Riwayat login. Pengguna dapat mencabut sesi perangkat lain berdasarkan ID. Logout tetap dipakai untuk perangkat saat ini. Backend menyimpan metadata di account_device_sessions dan peristiwa autentikasi di auth_audit_events. Riwayat pengguna hanya berisi peristiwa yang dapat dikaitkan dengan akun. Kegagalan Doran yang belum diketahui pemiliknya disimpan tanpa user_id dan tidak tampil pada riwayat pribadi. Sesi sebelumnya didaftarkan saat permintaan privat berikutnya. Batas tidak aktif mengikuti session.lifetime. Retensi audit masih keputusan terbuka.
