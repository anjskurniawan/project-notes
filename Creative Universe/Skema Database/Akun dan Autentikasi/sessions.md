# sessions

Sesi aplikasi yang bisa dilihat dan dicabut oleh pengguna.

Rujukan alur · `Autentikasi dan Sesi` · [[Tabel Akun dan Autentikasi]]

## Kolom usulan

| Kolom | Tipe logis | Boleh kosong | Kunci |
| --- | --- | --- | --- |
| `id` | `varchar(128)` | Tidak | PK |
| `user_id` | `bigint` | Tidak | FK |
| `created_at` | `datetime` | Tidak | — |
| `last_activity_at` | `datetime` | Tidak | — |
| `expires_at` | `datetime` | Tidak | — |
| `revoked_at` | `datetime` | Ya | — |

## Relasi

- `user_id` → `users`

## Aturan dan keputusan terbuka

Sesuaikan bentuk fisik dengan mekanisme sesi Laravel yang dipilih. Indeks usulan pada user_id dan expires_at.

Sesi tetap dapat digunakan setelah browser ditutup dan dibuka kembali pada profil browser yang sama selama cookie masih tersedia dan sesi belum kedaluwarsa atau dicabut. Satu akun dapat login di maksimal empat perangkat aktif bersamaan. Selama masih di bawah batas, login perangkat baru tidak mencabut sesi perangkat lain. Saat batas penuh, pengguna yang telah memverifikasi kredensial memilih satu sesi miliknya untuk dicabut sebelum sesi perangkat baru diterbitkan. Pilih sesi berdasarkan nama perangkat dan waktu terakhir aktif yang ditampilkan. Backend memeriksa ulang batas dan kepemilikan sesi saat pilihan diterapkan. Pengaturan Akun memerlukan daftar sesi per pengguna dan penanda sesi saat ini. Lama tidak aktif saja tidak mengakhiri sesi pada rancangan awal. Keluar dari perangkat saat ini mencabut sesi yang sedang dipakai. Pengguna juga dapat mencabut satu sesi perangkat lain miliknya dari Pengaturan Akun tanpa mencabut sesi yang sedang dipakai. Logout semua perangkat mencabut seluruh sesi aplikasi milik akun. Tentukan apakah akses onboarding terbatas disimpan sebagai atribut sesi atau diperiksa dari status proses.

## Profil dan sesi pengguna

Menu terminal menyediakan Profil saya untuk melihat nama, username, email, WhatsApp, divisi, role, status akun, dan status onboarding. Pengguna dapat memperbarui nama dan WhatsApp setelah onboarding selesai. Endpoint GET dan PATCH /api/auth/account memakai sesi sendiri. POST /api/auth/logout-all mencabut seluruh sesi dan token Creative Universe, termasuk sesi saat ini. Password, username, dan email Doran tetap mengikuti sumber. Pindah divisi tetap memakai alur persetujuan Creative yang sudah ada.

## Perangkat dan riwayat login

Menu Pengaturan akun menyediakan Perangkat aktif dan Riwayat login. Pengguna dapat mencabut sesi perangkat lain berdasarkan ID. Logout tetap dipakai untuk perangkat saat ini. Backend menyimpan metadata di account_device_sessions dan peristiwa autentikasi di auth_audit_events. Riwayat pengguna hanya berisi peristiwa yang dapat dikaitkan dengan akun. Kegagalan Doran yang belum diketahui pemiliknya disimpan tanpa user_id dan tidak tampil pada riwayat pribadi. Sesi sebelumnya didaftarkan saat permintaan privat berikutnya. Batas tidak aktif mengikuti session.lifetime. Retensi audit masih keputusan terbuka.

## Skema fisik driver Laravel

Migrasi menerapkan `id` string PK, `user_id` nullable dengan FK dan indeks, `ip_address` nullable, `user_agent` nullable, `payload` long text, dan `last_activity` integer berindeks. Sesi anonim seperti saat meminta cookie CSRF tidak punya `user_id`. Waktu kedaluwarsa dihitung Laravel dari `last_activity` dan durasi sesi; histori dan pencabutan perangkat tidak disimpan di tabel ini.
