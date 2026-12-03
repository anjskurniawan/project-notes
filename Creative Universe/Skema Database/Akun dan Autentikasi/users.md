# users

Profil umum untuk satu pengguna aplikasi.

Rujukan alur · `Pengelolaan Akun` · [[Tabel Akun dan Autentikasi]]

## Kolom usulan

| Kolom | Tipe logis | Boleh kosong | Kunci |
| --- | --- | --- | --- |
| `id` | `bigint` | Tidak | PK |
| `department_id` | `bigint` | Ya | FK |
| `full_name` | `varchar(150)` | Ya | — |
| `email` | `varchar(254)` | Ya | — |
| `whatsapp_number` | `varchar(32)` | Ya | — |
| `profile_picture_key` | `varchar(500)` | Ya | — |
| `created_at` | `datetime` | Tidak | — |
| `updated_at` | `datetime` | Tidak | — |
| `last_login_at` | `datetime` | Ya | — |

## Relasi

- `department_id` → `departments`

## Aturan dan keputusan terbuka

Nama, divisi, dan WhatsApp wajib saat onboarding selesai. Nama diisi otomatis dari respons Doran jika tersedia. Simpan nama akhir yang dikirim pengguna saat onboarding, termasuk koreksi terhadap isian otomatis atau nama yang diisi sendiri. Pembaruan identitas dari respons login Doran berikutnya tidak menimpa nama profil ini. Setelah onboarding, aksi pengubahan nama sendiri hanya menerima User non-Creative. Nama anggota Creative dapat diubah oleh pengelola profil yang berwenang melalui jalur pengelolaan Creative. Perubahan nomor WhatsApp memerlukan format valid tanpa OTP. Atribut yang kosong selama onboarding perlu didukung pada tahap pembuatan akun.

Gunakan ID pengguna yang stabil saat nama, username, email, atau divisi berubah. Username dan password hash berada pada auth_identities. Role, proses onboarding, dan masa keanggotaan Creative berada pada relasinya masing-masing. Status penangguhan akses akun terpisah dari status resign Creative. Data penangguhan perlu mendukung jadwal akhir opsional. Pengelola memasukkan tanggal saja dan sistem menentukan waktu berakhir pada pukul 08.00 WIB (Asia/Jakarta) untuk semua akun. Penangguhan juga dapat dibuka manual oleh pihak berwenang.

Jika pengajuan Creative pada onboarding pertama ditolak, hapus record pengguna Doran dari tabel users bersama data terkait yang dibuat selama onboarding. Login Doran berikutnya membuat record baru.

Pengaktifan kembali setelah resign memakai record pengguna yang sama jika identitas Doran sama. Pihak berwenang memilih ulang divisi dan peran saat mengaktifkan record yang sama. Otorisasi pengaktifan perlu dapat membaca peran sebelum resign dari histori. Jika peran terakhir adalah Manajer, pengaktifan hanya boleh dilakukan oleh Admin. Autentikasi Doran yang berhasil saja tidak mengubah status portal.

## Implementasi onboarding awal

Backend awal menggunakan kolom bawaan name untuk nama lengkap serta menambahkan department_id dan whatsapp_number.

Login Doran mengisi users.email yang kosong jika respons memuat email valid dan email belum digunakan akun lain. Email yang sudah tersimpan diperbarui dari Doran jika valid dan tidak bentrok. Benturan email tidak menghalangi login atau menggabungkan akun. Akun lama memperoleh email saat login Doran berikutnya.

## Status akses di backend

- access_status memakai active atau suspended. Akun yang sudah ada berstatus active setelah migrasi.
- session_version mulai dari 0 dan bertambah setiap kali status akses berubah. Sesi hanya berlaku jika versinya masih cocok.

## Atribut yang mengikuti Doran

Keputusan terbaru: untuk akun dengan identitas Doran, username, password, dan email mengikuti Doran dan tidak dapat diubah pengguna maupun Admin melalui Creative Universe. Password Doran tidak disimpan. Saat login berhasil, username dan email valid diperbarui dari respons Doran; jika email bentrok dengan akun lain, nilai sebelumnya dipertahankan dan akun tidak digabung. Nama dan WhatsApp tetap dapat dikelola sesuai izin. Akun yang juga memiliki identitas lokal tetap mengikuti pembatasan atribut Doran.

## Pengaturan akun tambahan

Pengaturan akun menyediakan foto profil privat JPEG/PNG/WebP maksimal 5 MB, tema light/dark/auto dan bahasa id yang tersimpan per akun, serta perubahan kata sandi lokal dengan pemeriksaan kata sandi saat ini. Sesi lain dan token dicabut setelah perubahan password lokal. Akun dengan identitas Doran tidak dapat mengubah password melalui Creative Universe. Nilai bawaan id dan auto serta batas foto merupakan pilihan awal untuk review. Terminal menerima path foto dan tidak menyediakan crop. Daftar perangkat aktif, pencabutan per perangkat, dan riwayat login belum tersedia.
