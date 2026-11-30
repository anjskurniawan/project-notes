# user_roles

Riwayat penetapan role dan siapa yang menetapkannya.

Rujukan alur · `Peran dan Hak Akses` · [[Tabel Role dan Izin]]

## Kolom usulan

| Kolom | Tipe logis | Boleh kosong | Kunci |
| --- | --- | --- | --- |
| `id` | `bigint` | Tidak | PK |
| `user_id` | `bigint` | Tidak | FK |
| `role_id` | `bigint` | Tidak | FK |
| `assigned_by_user_id` | `bigint` | Ya | FK |
| `assigned_at` | `datetime` | Tidak | — |
| `ended_at` | `datetime` | Ya | — |

## Relasi

- `user_id` → `users`
- `role_id` → `roles`
- `assigned_by_user_id` → `users`

## Aturan dan keputusan terbuka

Akhir kosong berarti aktif sebagai usulan. Batasi penetapan simultan agar slot Manajer atau SPV tidak terisi dua kali. Wewenang penetapan mengikuti catatan hak akses.

Pertahankan histori penetapan dan pencabutan. Izin menggunakan penetapan yang masih aktif. Izin Assessment HRD diberikan melalui penetapan izin pengguna terpisah. Izin itu tidak menambah role pada user_roles. Batas penetapan role bersamaan untuk kebutuhan lain belum ditetapkan.

## Implementasi awal Admin

Role Manager dan SPV tetap dibatasi satu slot. Perubahan role dicatat dengan pelaku dan alasan. Role Creative hanya dapat dipilih setelah persetujuan onboarding Creative. Admin dapat mengubah role Admin lain. Pemulihan Admin terakhir masih memerlukan jalur terpisah.

## Hierarki perubahan role

Perubahan atau pencabutan role setelah onboarding mengikuti hierarki. Admin dapat mengelola role akun lain, termasuk Admin lokal. Manajer dapat mengelola SPV, Creative Agent, dan User. SPV dapat mengelola Creative Agent dan User. Setiap pemeriksa hanya memilih role di bawah wewenangnya, kecuali Admin yang dapat mengelola Admin lain. Role diri sendiri tidak diubah melalui jalur ini. Role Creative tetap memerlukan persetujuan onboarding dan slot Manajer/SPV tetap diperiksa. Penetapan awal Manajer atau SPV saat persetujuan onboarding tetap dilakukan Admin.
