# conversations

Percakapan langsung atau grup yang merujuk ke task ODCS.

Rujukan alur · `Percakapan Langsung dan Grup Task` · [[Tabel Percakapan]]

## Kolom usulan

| Kolom | Tipe logis | Boleh kosong | Kunci |
| --- | --- | --- | --- |
| `id` | `bigint` | Tidak | PK |
| `kind` | `varchar(30)` | Tidak | — |
| `odcs_task_id` | `bigint` | Ya | UQ |
| `status` | `varchar(30)` | Tidak | — |
| `created_at` | `datetime` | Tidak | — |
| `archived_at` | `datetime` | Ya | — |

## Aturan dan keputusan terbuka

Jika terhubung ke task, satu percakapan per task. Target relasi pada blueprint adalah [[Tabel ODCS|odcs_tasks]]. Tiket merujuk ke percakapan dari tabel support_tickets.

Untuk task ODCS Design, percakapan dibuat sekali saat brief di-ACC. Tautkan ke identitas task dan arsipkan ketika task selesai. Target relasi pada blueprint adalah [[Tabel ODCS|odcs_tasks]].

Usulan Main App memisahkan jenis chat langsung, grup task, dan percakapan tiket. Konteks tiket merujuk support_tickets. Keunikan percakapan langsung per pasangan dan aturan arsip masih menunggu keputusan.

Usulan review Main App: satu percakapan langsung per pasangan akun dan pengarsipan pribadi tidak menutup percakapan bagi peserta lain. Arsip per peserta merupakan preferensi tampilan; tentukan penyimpanannya sebelum implementasi.

## Implementasi lokal tahap awal

Migrasi lokal membuat `id`, `kind`, `direct_pair_key` (nullable, unik; ID pasangan terurut untuk chat langsung), `status`, `created_at`, dan `archived_at`. Nilai saat ini `kind=direct` dan `status=active`. `odcs_task_id` belum dibuat karena integrasi ODCS belum dikerjakan. Keunikan pasangan diterapkan sebagai dasar kerja awal MSG-02.

## Percakapan tiket lokal

`kind=support` memakai `direct_pair_key=null` dan ditautkan oleh `support_tickets.conversation_id` yang unik. Status berubah dari `active` ke `archived` dan `archived_at` terisi saat tiket selesai. Peserta tetap dapat membuka riwayat dan media sesuai izin tiket.
