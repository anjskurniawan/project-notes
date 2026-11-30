# creative_assessment_attendance

[[Tabel Penilaian Creative]]

Kejadian presensi untuk pilar HRD.

## Kolom usulan

| Kolom | Tipe logis | Boleh kosong | Kunci |
| --- | --- | --- | --- |
| id | bigint | Tidak | PK |
| assessment_id | bigint | Tidak | FK |
| category | varchar(30) | Tidak | — |
| occurred_on | date | Tidak | — |
| recorded_by_user_id | bigint | Tidak | FK |
| created_at | datetime | Tidak | — |

## Aturan data

Usulkan unik pada penilaian, kategori, dan tanggal. Kategori mengikuti versi apps. Tanggal harus berada dalam periode yang layak. Hanya HRD yang ditunjuk dan Admin boleh mengisi atau mengoreksi bagian ini.
