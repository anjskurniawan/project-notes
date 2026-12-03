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

## Aturan blueprint

Pengambilan tiket dan pembukaan chat perlu mencegah penugasan atau percakapan ganda. Blueprint mencakup tiket khusus kendala login yang dibuat tanpa sesi aktif. Skema yang diterapkan saat ini mewajibkan reporter_user_id. Rancangan perlu mendukung laporan login ketika identitas pelapor belum terverifikasi. Tiket login masuk ke antrean Admin untuk penanganan awal. Admin dapat mengalihkan tiket yang sama ke Manajer atau SPV Design dan mencatat perubahan penanggung jawab pada histori. Tiket menyimpan alamat email dan nomor WhatsApp yang diisi pelapor untuk tindak lanjut oleh petugas berwenang. Data kontak yang diisi pada formulir bukan bukti kepemilikan akun. Login berikutnya tidak menautkan tiket ini secara otomatis ke akun pelapor. Histori tiket tetap dapat diakses petugas berwenang.

Tiket biasa masuk antrean bersama Admin, Manajer, dan SPV. Proses kendala menetapkan satu penanggung jawab aktif. Admin mengalihkan atau membuka ulang tiket yang sama. Tiket login memiliki pembeda jenis, dapat dibuat tanpa reporter_user_id terverifikasi, dan tidak membuka percakapan portal. Terapkan batas akses berdasarkan jenis dan penugasan tiket. Pertahankan ID yang sama pada setiap perubahan. Arsip mengikuti patokan retensi pada Help and Support.

## Implementasi lokal

Migrasi `2026_11_30_000014_create_support_tickets` diterapkan pada SQLite lokal. Status stabil adalah `open`, `in_progress`, `waiting_for_information`, dan `resolved`. Kode fitur wajib sepanjang 1–60 karakter dengan huruf kecil, angka, garis bawah, atau tanda hubung dan dimulai dengan huruf atau angka. `client_request_id` berupa UUID yang mencegah duplikasi pengiriman per pelapor. `resolved_at` diisi saat selesai. Pengambilan tiket dan pembuatan satu percakapan unik disimpan dalam satu transaksi.

## Pengalihan dan pembukaan ulang tiket · 30 November 2026

Migrasi 000015 menambah transfer_requested_at dan reopened_at. Permintaan pengalihan dibersihkan saat pengalihan atau penyelesaian. Tiket dibuka ulang hanya tampil pada antrean lanjutan selama status masih aktif.

## Konteks tiket dan jalur bantuan API · 30 November 2026

Migrasi 000020 menambah object_type, object_id, dan information_after_message_id. Referensi polimorfik opsional diselesaikan oleh API sesuai izin sumber. Saat meminta informasi, cursor menyimpan ID terakhir di percakapan atau nol. Data lama tanpa cursor memakai waktu event permintaan dan hanya menganggap pesan yang tercatat sesudahnya sebagai balasan.
