# creative_assessment_events

[[Tabel Penilaian Creative]]

Riwayat perubahan nilai, keputusan, dan penerbitan.

## Kolom usulan

| Kolom | Tipe logis | Boleh kosong | Kunci |
| --- | --- | --- | --- |
| id | bigint | Tidak | PK |
| assessment_id | bigint | Tidak | FK |
| actor_user_id | bigint | Tidak | FK |
| event_type | varchar(50) | Tidak | — |
| reason | text | Ya | — |
| change_data | json | Ya | — |
| created_at | datetime | Tidak | — |

## Aturan data

Catat penerbitan, pembukaan koreksi, perubahan nilai oleh Manajer setelah SPV mengisi, serta referensi bukti yang ditambah atau diubah saat koreksi. Wajibkan alasan untuk membuka koreksi. Peristiwa penerbitan merekam versi yang diterbitkan dan versi sebelumnya jika ada. Satu aksi batch menautkan hasil per anggota agar percobaan ulang dapat ditelusuri. Lindungi detail peristiwa dengan aturan akses yang sama dengan detail rapor.
