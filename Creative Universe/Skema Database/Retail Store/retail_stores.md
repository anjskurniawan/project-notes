# retail_stores

[[Tabel Retail Store]]

Identitas toko sebagai penghubung antara tugas KV dan kalender pembukaan.

## Kolom usulan

| Kolom | Tipe logis | Boleh kosong | Kunci |
| --- | --- | --- | --- |
| id | bigint | Tidak | PK |
| code | varchar(60) | Tidak | UQ |
| official_branch_code | varchar(60) | Ya | UQ jika terisi |
| name | varchar(150) | Tidak | — |
| location | varchar(250) | Ya | — |
| created_at | datetime | Tidak | — |

## Relasi dan aturan

Kode internal dibuat oleh sistem dan dipertahankan. Isi kode cabang resmi jika tersedia. Total toko dihitung berdasarkan ID unik dalam cakupan tampilan.

Branding adalah sumber katalog toko yang dipakai KV Retail. Hanya Manajer yang dapat mengelola dan mengoreksi data cabang. Cabang baru dapat dibuat langsung oleh Manajer di Branding atau otomatis saat Manajer menyimpan tugas KV untuk toko baru. Tugas, agenda, dan tahap tetap terhubung melalui ID toko meskipun nama toko diubah. Jika kode resmi belum tersedia, cocokkan nama dan lokasi yang telah dinormalisasi. Kelola konflik identitas saat penyimpanan agar dua pengajuan bersamaan dapat memakai toko yang sama. Lihat [[Branding dan Timeline Toko#Identitas toko dan pencegahan duplikat]].
