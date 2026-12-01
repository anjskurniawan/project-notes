# creative_profile_specializations

Relasi banyak-ke-banyak jika anggota bisa memiliki beberapa spesialisasi.

Rujukan alur · `Profil Anggota Divisi Creative` · [[Tabel Onboarding dan Profil Creative]]

## Kolom usulan

| Kolom | Tipe logis | Boleh kosong | Kunci |
| --- | --- | --- | --- |
| `creative_profile_id` | `bigint` | Tidak | PK/FK |
| `specialization_id` | `bigint` | Tidak | PK/FK |

## Relasi

- `creative_profile_id` → `creative_profiles`
- `specialization_id` → `specializations`

## Aturan dan keputusan terbuka

Primary key gabungan. Jumlah spesialisasi per anggota perlu dikonfirmasi. ODCS Design mencocokkan kategori dengan identitas spesialisasi yang sama. Tetapkan perlakuan terhadap spesialisasi yang dinonaktifkan dan histori penugasan sebelum implementasi.
