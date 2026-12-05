# retail_vendors

[[Tabel Retail Store]]

Katalog vendor untuk pemilihan vendor wajib saat Manajer membuat tugas KV Retail. Daftar saat ini adalah Fushion dan Mireco.

## Kolom usulan

| Kolom | Tipe logis | Boleh kosong | Kunci |
| --- | --- | --- | --- |
| id | bigint | Tidak | PK |
| code | varchar(50) | Tidak | UQ |
| name | varchar(150) | Tidak | — |

## Relasi dan aturan

`retail_kv_tasks.vendor_id` mengacu ke tabel ini. Usulan data awal adalah kode `fushion` dan `mireco`. PIC dicatat sebagai kontak opsional pada tugas melalui vendor_pic.
