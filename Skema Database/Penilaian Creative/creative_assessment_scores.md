# creative_assessment_scores

[[Tabel Penilaian Creative]]

Nilai per aspek Collaborative dan Performance.

## Kolom usulan

| Kolom | Tipe logis | Boleh kosong | Kunci |
| --- | --- | --- | --- |
| id | bigint | Tidak | PK |
| assessment_id | bigint | Tidak | FK |
| aspect_code | varchar(60) | Tidak | — |
| score | decimal(6,2) | Ya | — |
| evaluator_user_id | bigint | Tidak | FK |
| updated_at | datetime | Tidak | — |

## Aturan data

Unik pada assessment_id dan aspect_code. Null berarti belum diisi dan nol adalah nilai valid. Arah awal adalah satu nilai per aspek. Rekam pergantian nilai atau penilai pada riwayat. Backend memvalidasi batas rubrik dan hak penilai.
