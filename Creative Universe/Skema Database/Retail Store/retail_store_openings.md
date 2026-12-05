# retail_store_openings

[[Tabel Retail Store]]

Agenda pembukaan toko dan status jadwal.

## Kolom usulan

| Kolom | Tipe logis | Boleh kosong | Kunci |
| --- | --- | --- | --- |
| id | bigint | Tidak | PK |
| store_id | bigint | Tidak | FK |
| scheduled_opening_date | date | Ya | — |
| actual_opening_date | date | Ya | — |
| status | varchar(30) | Tidak | — |
| created_at | datetime | Tidak | — |
| updated_at | datetime | Tidak | — |

## Relasi dan aturan

store_id mengacu ke retail_stores. Gunakan tanggal rencana terbaru untuk pengelompokan bulan. Tanggal aktual mencatat kapan toko benar-benar buka. Progres branding berasal dari retail_opening_stages. Hanya Manajer yang dapat mengelola agenda, termasuk status, jadwal, penyelesaian, dan pembatalan. Pergeseran tanggal memakai ID agenda yang sama. Pembukaan ulang yang berbeda memakai agenda baru dengan store_id yang sama. Simpan tanggal lama dan baru, pelaku, waktu, serta alasan. Agenda batal keluar dari jadwal aktif dan tetap di histori toko.
