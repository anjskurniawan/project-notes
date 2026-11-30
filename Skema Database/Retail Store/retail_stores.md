# retail_stores

[[Tabel Retail Store]]

Identitas toko sebagai penghubung antara tugas KV dan kalender pembukaan.

## Kolom usulan

| Kolom | Tipe logis | Boleh kosong | Kunci |
| --- | --- | --- | --- |
| id | bigint | Tidak | PK |
| code | varchar(60) | Tidak | UQ |
| name | varchar(150) | Tidak | — |
| location | varchar(250) | Ya | — |
| created_at | datetime | Tidak | — |

## Relasi dan aturan

Sumber kode dan daftar toko masih perlu dikonfirmasi. Total toko dihitung berdasarkan ID unik dalam cakupan tampilan.

Branding adalah sumber katalog toko yang dipakai KV Retail. Data dapat dibuat langsung di Branding atau otomatis saat tugas KV untuk toko baru disimpan. Tugas, agenda, dan tahap tetap terhubung melalui ID toko meskipun nama toko diubah. Kode unik merupakan usulan identitas cabang. Sumber kode serta aturan ketika kode belum tersedia perlu ditetapkan sebelum skema fisik dibuat.
