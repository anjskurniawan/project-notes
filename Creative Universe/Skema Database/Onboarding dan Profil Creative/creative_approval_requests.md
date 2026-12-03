# creative_approval_requests

Riwayat permohonan dan keputusan Creative.

Rujukan alur · `Onboarding dan Persetujuan Creative` · [[Tabel Onboarding dan Profil Creative]]

## Kolom usulan

| Kolom | Tipe logis | Boleh kosong | Kunci |
| --- | --- | --- | --- |
| `id` | `bigint` | Tidak | PK |
| `user_id` | `bigint` | Tidak | FK |
| `status` | `varchar(40)` | Tidak | — |
| `assigned_role_id` | `bigint` | Ya | FK |
| `decided_by_user_id` | `bigint` | Ya | FK |
| `decided_at` | `datetime` | Ya | — |
| `created_at` | `datetime` | Tidak | — |

## Relasi

- `user_id` → `users`
- `assigned_role_id` → `roles`
- `decided_by_user_id` → `users`

## Aturan dan keputusan terbuka

Satu permohonan aktif per akun sebagai usulan. Role wajib ketika disetujui. Simpan keputusan dan penetapan role secara atomik.

Gunakan permohonan baru setelah penolakan. Saat status disetujui, role pilihan, pemeriksa, dan waktu keputusan wajib disimpan. Periksa izin penetapan dan slot pada transaksi yang juga menyelesaikan onboarding. Jika onboarding pertama ditolak, hapus record permohonan dan snapshot isian bersama record pengguna Doran di Creative Universe. Cakupan penghapusan mencakup semua data yang tersimpan dari proses onboarding pertama tersebut.

## Implementasi onboarding awal

Implementasi menambahkan pending_user_id yang unik dan nullable untuk menjamin satu permohonan menunggu per akun. Simpan department_id dan submitted_name sebagai snapshot pengajuan. Saat ditolak, baris permohonan dihapus.
