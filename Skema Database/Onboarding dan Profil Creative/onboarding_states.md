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

Tabel ini menyimpan status proses terkini. Riwayat keputusan tetap berada di creative_approval_requests. Penolakan mengembalikan pengguna ke onboarding pada login berikutnya tanpa mengganti user_id. Akses umum untuk pengguna di luar Creative diberikan setelah data wajib valid. Akses Creative mengikuti keputusan persetujuan dan role yang terpasang.

## Implementasi onboarding awal

Implementasi saat ini membuat baris pada pengajuan pertama. Ketiadaan baris dibaca sebagai incomplete. submitted_at wajib setelah pengajuan. Penyelesaian dan penetapan role terjadi dalam transaksi yang sama.
