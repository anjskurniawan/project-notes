# onboarding_states

Status onboarding terkini untuk akun.

Rujukan alur · `Onboarding dan Persetujuan Creative` · [[Tabel Onboarding dan Profil Creative]]

## Kolom usulan

| Kolom | Tipe logis | Boleh kosong | Kunci |
| --- | --- | --- | --- |
| `user_id` | `bigint` | Tidak | PK/FK |
| `status` | `varchar(40)` | Tidak | — |
| `submitted_at` | `datetime` | Ya | — |
| `completed_at` | `datetime` | Ya | — |

## Relasi

- `user_id` → `users`

## Aturan dan keputusan terbuka

Bedakan belum lengkap, menunggu persetujuan, dan selesai. Penolakan memicu pengulangan onboarding saat login berikutnya.

Tabel ini menyimpan status proses terkini. Pada penolakan onboarding pertama, hapus status onboarding bersama record pengguna Doran di Creative Universe, pengajuan, dan data isian. Sampaikan hasil ke halaman tunggu yang masih terbuka. Login Doran berikutnya membuat user_id baru dan membuka formulir kosong. Akses umum untuk pengguna di luar Creative diberikan setelah data wajib valid. Akses Creative mengikuti keputusan persetujuan dan role yang terpasang.

## Implementasi onboarding awal

Implementasi saat ini membuat baris pada pengajuan pertama. Ketiadaan baris dibaca sebagai incomplete. submitted_at wajib setelah pengajuan. Penyelesaian dan penetapan role terjadi dalam transaksi yang sama.
