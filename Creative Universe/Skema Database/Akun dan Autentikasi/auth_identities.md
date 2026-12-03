# auth_identities

Identitas login lokal atau Doran yang terhubung ke akun.

Rujukan alur · `Autentikasi dan Sesi` · [[Tabel Akun dan Autentikasi]]

## Kolom usulan

| Kolom | Tipe logis | Boleh kosong | Kunci |
| --- | --- | --- | --- |
| `id` | `bigint` | Tidak | PK |
| `user_id` | `bigint` | Tidak | FK |
| `provider` | `varchar(20)` | Tidak | — |
| `provider_subject` | `varchar(150)` | Tidak | — |
| `username` | `varchar(150)` | Tidak | — |
| `password_hash` | `varchar(255)` | Ya | — |

## Relasi

- `user_id` → `users`

## Aturan dan keputusan terbuka

Unik pada pasangan provider dan provider_subject. Password hash hanya untuk identitas login lokal Admin yang dikelola pemilik aplikasi. Identitas dengan provider Doran memakai username dari Doran dan tidak memiliki kredensial login lokal.

Pada penolakan onboarding pertama, hapus record identitas provider Doran yang tersimpan di Creative Universe bersama record pengguna. Kredensial dan akun di sistem Doran tetap dikelola oleh Doran.

Gunakan provider dan provider_subject untuk pencocokan identitas. Perubahan username atau email tidak mengganti user_id selama provider_subject tetap sama. Blueprint mengasumsikan ID Doran stabil per karyawan dan tidak menyediakan alur rutin untuk menggantinya. Jangan gabungkan akun lintas provider hanya berdasarkan kecocokan username atau email.

## Implementasi awal akun lokal

Backend baru menyediakan perintah Artisan account:create-local-admin dalam lingkungan lokal. Satu transaksi membuat pengguna, identitas provider local, dan penetapan role Admin. Identitas lokal memakai UUID sebagai pengenal sumber. Username lokal dinormalisasi ke huruf kecil dan dijaga unik per provider. Kata sandi tersimpan sebagai hash pada identitas.

Akun lokal tidak memerlukan email. Prompt pembuatan akun menerima kata sandi mulai dari 6 karakter. Pembuatan akun sudah diuji di SQLite. Pemeriksaan database pengembangan pada 26 November 2026 menemukan satu identitas lokal dengan role Admin aktif. Login lokal menggunakan username dan hash dari tabel ini. API mengecek role Admin aktif dan memakai sesi web Laravel. Rincian ada di Autentikasi dan Sesi.

## Integrasi login Doran

Login Doran mencocokkan provider doran dan provider_subject. Perubahan username memperbarui identitas yang sama. Hash kata sandi tetap kosong untuk provider Doran. Respons tanpa ID stabil tidak membuat akun.

## Atribut yang mengikuti Doran

Keputusan terbaru: untuk akun dengan identitas Doran, username, password, dan email mengikuti Doran dan tidak dapat diubah pengguna maupun Admin melalui Creative Universe. Password Doran tidak disimpan. Saat login berhasil, username dan email valid diperbarui dari respons Doran; jika email bentrok dengan akun lain, nilai sebelumnya dipertahankan dan akun tidak digabung. Nama dan WhatsApp tetap dapat dikelola sesuai izin. Akun yang juga memiliki identitas lokal tetap mengikuti pembatasan atribut Doran.
