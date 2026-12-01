# support_tickets

Tiket bantuan yang masuk ke dashboard dan bisa ditautkan ke chat.

Rujukan alur · `Help and Support` · [[Tabel Dukungan dan Operasional]]

## Kolom yang diterapkan

| Kolom | Tipe logis | Boleh kosong | Kunci |
| --- | --- | --- | --- |
| `id` | `bigint` | Tidak | PK |
| `reporter_user_id` | `bigint` | Tidak | FK |
| `client_request_id` | `varchar(36)` | Tidak | UQ bersama `reporter_user_id` |
| `module_code` | `varchar(60)` | Tidak | — |
| `summary` | `varchar(200)` | Tidak | — |
| `description` | `text` | Tidak | — |
| `reproduction_steps` | `text` | Ya | — |
| `status` | `varchar(30)` | Tidak | Indeks bersama `id` |
| `assignee_user_id` | `bigint` | Ya | FK |
| `conversation_id` | `bigint` | Ya | FK/UQ |
| `created_at` | `datetime` | Tidak | — |
| `updated_at` | `datetime` | Tidak | — |
| `resolved_at` | `datetime` | Ya | — |

## Relasi

- `reporter_user_id` → `users`
- `assignee_user_id` → `users`
- `conversation_id` → `conversations`

## Aturan dan keputusan terbuka

Pengambilan tiket dan pembukaan chat perlu mencegah penugasan atau percakapan ganda.

Admin, Manajer, dan SPV melihat antrean yang sama. Proses kendala menetapkan satu penanggung jawab aktif. Orang lain tidak dapat mengambil tiket yang sama selama petugas aktif masih menangani. Kebijakan pemindahan dan pembukaan ulang masih usulan.

## Implementasi lokal

Migrasi `2026_11_30_000014_create_support_tickets` diterapkan pada SQLite lokal. Status stabil adalah `open`, `in_progress`, `waiting_for_information`, dan `resolved`. Kode fitur wajib sepanjang 1–60 karakter dengan huruf kecil, angka, garis bawah, atau tanda hubung dan dimulai dengan huruf atau angka. `client_request_id` berupa UUID yang mencegah duplikasi pengiriman per pelapor. `resolved_at` diisi saat selesai. Pengambilan tiket dan pembuatan satu percakapan unik disimpan dalam satu transaksi.

## Pengalihan dan pembukaan ulang tiket · 30 November 2026

Migrasi 000015 menambah transfer_requested_at dan reopened_at. Permintaan pengalihan dibersihkan saat pengalihan atau penyelesaian. Tiket dibuka ulang hanya tampil pada antrean lanjutan selama status masih aktif.

## Konteks tiket dan jalur bantuan API · 30 November 2026

Migrasi 000020 menambah object_type, object_id, dan information_after_message_id. Referensi polimorfik opsional diselesaikan oleh API sesuai izin sumber. Saat meminta informasi, cursor menyimpan ID terakhir di percakapan atau nol. Data lama tanpa cursor memakai waktu event permintaan dan hanya menganggap pesan yang tercatat sesudahnya sebagai balasan.
