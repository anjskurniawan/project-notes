# user_preferences

Preferensi bahasa dan tema per akun.

Rujukan alur · `Pengaturan Akun` · [[Tabel Akun dan Autentikasi]]

## Kolom usulan

| Kolom | Tipe logis | Boleh kosong | Kunci |
| --- | --- | --- | --- |
| `user_id` | `bigint` | Tidak | PK/FK |
| `language_code` | `varchar(20)` | Tidak | — |
| `theme` | `varchar(20)` | Tidak | — |
| `updated_at` | `datetime` | Tidak | — |

## Relasi

- `user_id` → `users`

## Aturan dan keputusan terbuka

Tema yang didukung adalah light, dark, dan auto. Bahasa dan nilai bawaan masih perlu ditetapkan.

Pengaturan Akun mengusulkan satu preferensi per akun yang berlaku lintas perangkat. Tema Auto mengikuti perangkat. Default bahasa dan tema masih terbuka.

Bahasa Indonesia dan tema Auto menjadi nilai awal. Tema Auto mengikuti perangkat yang sedang digunakan. Pilihan bahasa dan tema tersimpan per akun dan berlaku lintas perangkat.

## Pengaturan akun tambahan

Pengaturan akun menyediakan foto profil privat JPEG/PNG/WebP maksimal 5 MB, tema light/dark/auto dan bahasa id yang tersimpan per akun, serta perubahan kata sandi lokal dengan pemeriksaan kata sandi saat ini. Sesi lain dan token dicabut setelah perubahan password lokal. Akun dengan identitas Doran tidak dapat mengubah password melalui Creative Universe. Nilai bawaan id dan auto serta batas foto merupakan pilihan awal untuk review. Terminal menerima path foto dan tidak menyediakan crop. Daftar perangkat aktif, pencabutan per perangkat, dan riwayat login belum tersedia.
