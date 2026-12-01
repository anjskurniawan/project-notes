# creative_profiles

Profil kerja untuk anggota divisi Creative.

Rujukan alur · `Profil Anggota Divisi Creative` · [[Tabel Onboarding dan Profil Creative]]

## Kolom usulan

| Kolom | Tipe logis | Boleh kosong | Kunci |
| --- | --- | --- | --- |
| `id` | `bigint` | Tidak | PK |
| `user_id` | `bigint` | Tidak | FK/UQ |
| `joined_at` | `date` | Ya | — |
| `job_title` | `varchar(150)` | Ya | — |
| `ended_at` | `date` | Ya | — |

## Relasi

- `user_id` → `users`

## Aturan dan keputusan terbuka

Konfirmasi sumber tanggal efektif bergabung. Bedakan tanggal bergabung dari waktu persetujuan onboarding. ended_at menandai akhir keanggotaan. Jika siklus kembali bergabung perlu disimpan sebagai beberapa rentang, rancang relasi histori dengan ID profil yang sama sebelum menetapkan migrasi. Bentuk katalog jabatan masih terbuka. Assessment bulanan sudah dirancang di Tabel Penilaian Creative dengan relasi ke profil anggota. Pemetaan indikator ODCS ke Assessment masih menunggu keputusan.

ODCS membaca identitas dan spesialisasi dari profil Creative untuk pemilihan Designer. Status ketersediaan, kapasitas terpakai, antrean, Avg. Response, Avg. Rating, dan Avg. Score memerlukan sumber serta periode yang jelas. Kapasitas dan antrean operasional dapat dihitung dari tugas ketika definisinya sudah ditetapkan. Hindari menyimpan salinan angka pada profil tanpa kebutuhan snapshot.
