# message_attachments

Lampiran file, audio, atau tautan dari sebuah pesan.

Rujukan alur · `Percakapan Langsung dan Grup Task` · [[Tabel Percakapan]]

## Kolom usulan

| Kolom | Tipe logis | Boleh kosong | Kunci |
| --- | --- | --- | --- |
| `id` | `bigint` | Tidak | PK |
| `message_id` | `bigint` | Tidak | FK |
| `kind` | `varchar(30)` | Tidak | — |
| `file_name` | `varchar(255)` | Ya | — |
| `size_bytes` | `bigint` | Ya | — |
| `storage_key` | `varchar(500)` | Ya | — |
| `external_url` | `text` | Ya | — |
| `thumbnail_key` | `varchar(500)` | Ya | — |

## Relasi

- `message_id` → `messages`

## Aturan dan keputusan terbuka

Gunakan referensi penyimpanan atau URL sesuai jenis. Akses unduh mengikuti izin baca percakapan.

## Implementasi lokal

Tabel tersedia dengan `id`, `message_id`, `kind`, `file_name`, `mime_type`, `size_bytes`, `storage_key`, dan `sha256`. Satu lampiran per pengiriman saat ini; file disimpan pada disk lokal privat. `sha256` dipakai untuk memeriksa retry dengan ID pengiriman yang sama. Unduh dan daftar media memeriksa keanggotaan; storage key dan hash tidak dikirim ke klien. `external_url` dan `thumbnail_key` belum dibuat.
