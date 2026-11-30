# creative_assessment_rubrics

[[Tabel Penilaian Creative]]

Versi rubrik Assessment yang berlaku untuk suatu periode.

## Kolom usulan

| Kolom | Tipe logis | Boleh kosong | Kunci |
| --- | --- | --- | --- |
| id | bigint | Tidak | PK |
| version_code | varchar(40) | Tidak | UQ |
| effective_from | date | Tidak | — |
| definition | json | Tidak | — |
| created_at | datetime | Tidak | — |

## Aturan data

Simpan kode aspek, pilar, maksimum, dan aturan potongan dalam definisi per versi. Baseline menggunakan proyek apps. Rubrik yang sudah dipakai untuk rapor terbit dipertahankan.
