# retail_opening_stages

[[Tabel Retail Store]]

Menyimpan status dan tenggat tiap tahap untuk satu agenda pembukaan toko. Rujukan alur ada di Branding dan Timeline Toko.

## Kolom usulan

| Kolom | Tipe logis | Boleh kosong | Kunci |
| --- | --- | --- | --- |
| id | bigint | Tidak | PK |
| opening_id | bigint | Tidak | FK |
| stage_code | varchar(50) | Tidak | — |
| status | varchar(30) | Tidak | — |
| is_required | boolean | Tidak | — |
| due_at | datetime | Ya | — |
| started_at | datetime | Ya | — |
| completed_at | datetime | Ya | — |
| updated_at | datetime | Tidak | — |

## Relasi dan aturan

- `opening_id` mengacu ke `retail_store_openings`. Usulan kunci unik gabungan adalah `opening_id` dan `stage_code`.
- Tahap awal mencakup desain dan produksi branding, instalasi, serah terima, serta publikasi opening. Tentukan apakah daftar tahap perlu dikelola sebagai katalog tersendiri jika konfigurasi per toko dibutuhkan.
- Hitung progres dari tahap wajib. Status terlambat dapat diturunkan dari tenggat dan status penyelesaian. Tentukan status dan tenggat yang wajib tersedia sebelum implementasi.
