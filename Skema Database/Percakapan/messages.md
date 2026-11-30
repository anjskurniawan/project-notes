# messages

Pesan yang dikirim ke satu percakapan.

Rujukan alur · `Percakapan Langsung dan Grup Task` · [[Tabel Percakapan]]

## Kolom usulan

| Kolom | Tipe logis | Boleh kosong | Kunci |
| --- | --- | --- | --- |
| `id` | `bigint` | Tidak | PK |
| `conversation_id` | `bigint` | Tidak | FK |
| `sender_user_id` | `bigint` | Tidak | FK |
| `body` | `text` | Ya | — |
| `kind` | `varchar(30)` | Tidak | — |
| `client_send_id` | `varchar(100)` | Tidak | — |
| `sent_at` | `datetime` | Tidak | — |

## Relasi

- `conversation_id` → `conversations`
- `sender_user_id` → `users`

## Aturan dan keputusan terbuka

Usulkan unik pada gabungan percakapan, pengirim, dan client_send_id. Isi boleh kosong bila ada lampiran yang valid.

Usulan ID pengiriman klien diperiksa dalam cakupan percakapan dan pengirim agar retry tidak menggandakan pesan. Akses peserta dan status percakapan diperiksa lagi sebelum permintaan simpan atau unduh.

## Implementasi lokal tahap awal

Migrasi membuat `id`, `conversation_id`, `sender_user_id`, `body`, `kind`, `client_send_id`, dan `sent_at`. Untuk pesan teks, `body` wajib dan `kind=text`. Untuk lampiran, `kind=attachment` dan `body` disimpan sebagai string kosong jika tidak ada teks. Kombinasi `conversation_id`, `sender_user_id`, dan `client_send_id` unik; ID yang sama dengan isi berbeda ditolak. Indeks riwayat menggunakan `conversation_id` dan `id`.
