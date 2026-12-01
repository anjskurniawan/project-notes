# creative_assessments

[[Tabel Penilaian Creative]]

Penilaian bulanan untuk satu anggota Creative.

## Kolom usulan

| Kolom | Tipe logis | Boleh kosong | Kunci |
| --- | --- | --- | --- |
| id | bigint | Tidak | PK |
| creative_profile_id | bigint | Tidak | FK |
| rubric_id | bigint | Tidak | FK |
| period | date | Tidak | — |
| eligible_from | date | Tidak | — |
| eligible_until | date | Tidak | — |
| status | varchar(40) | Tidak | — |
| version | integer | Tidak | — |
| published_by_user_id | bigint | Ya | FK |
| published_at | datetime | Ya | — |

## Aturan data

Relasi ke creative_profiles, creative_assessment_rubrics, dan users. Unik per profil dan bulan. Periode parsial menggunakan irisan masa aktif dengan bulan. Usulkan status draft, siap ditinjau, dan terbit. Hanya hasil terbit yang dapat dibaca rekan sesuai izin.
