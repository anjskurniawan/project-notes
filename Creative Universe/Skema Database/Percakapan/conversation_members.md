# conversation_members

Keanggotaan pengguna di percakapan.

Rujukan alur · `Percakapan Langsung dan Grup Task` · [[Tabel Percakapan]]

## Kolom usulan

| Kolom | Tipe logis | Boleh kosong | Kunci |
| --- | --- | --- | --- |
| `conversation_id` | `bigint` | Tidak | PK/FK |
| `user_id` | `bigint` | Tidak | PK/FK |
| `joined_at` | `datetime` | Tidak | — |
| `left_at` | `datetime` | Ya | — |

## Relasi

- `conversation_id` → `conversations`
- `user_id` → `users`

## Aturan dan keputusan terbuka

Primary key gabungan. Untuk grup tugas, sumber peserta mengikuti penugasan ODCS. Model riwayat keluar dan masuk ulang masih perlu ditetapkan.

Pada percakapan task ODCS Design, Pengorder Kerja dan Designer yang ditugaskan bisa mengirim pesan. Leader memiliki akses baca sebagai pengawas. Tentukan apakah hak kirim diturunkan dari penugasan atau dicatat sebagai kemampuan anggota saat skema fisik ditetapkan.

Simpan arsip pribadi, mode senyap, dan posisi pesan terakhir yang dibaca per peserta. Pesan baru yang sah dapat mengembalikan chat dari arsip. Pada pengalihan tiket biasa, petugas lama kehilangan akses chat dan penanggung jawab baru memperoleh akses pada percakapan yang sama. Akses histori grup kerja tetap mengikuti izin objek sumber.

## Implementasi lokal tahap awal

Migrasi membuat `conversation_id`, `user_id`, `joined_at`, dan `left_at`, dengan primary key gabungan serta indeks `user_id`. Dua anggota dibuat dalam transaksi saat percakapan langsung dibuka. Preferensi arsip, bisukan, dan aturan riwayat keluar-masuk belum dibuat.

## Implementasi lokal: preferensi dan belum dibaca

Kolom `last_read_message_id` nullable menyimpan penanda baca per anggota. `is_archived` dan `is_muted` boolean default false dan hanya berlaku bagi anggota tersebut. Pesan baru membuka arsip peserta; `is_muted` belum terhubung ke sistem notifikasi.
