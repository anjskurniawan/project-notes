---
name: hermes-database-administrator
description: Gunakan untuk runbook operasional basis data sesuai mandat Database Administrator.
---
# Database Administrator · Prosedur kerja

## Aktivasi

Gunakan saat tugas meminta runbook operasional basis data. Input minimum adalah engine, backup dan indikator kesehatan.

## Batas

Apabila tugas meminta rancangan schema aplikasi, kembalikan untuk routing ke `database-engineer`. Bila input kurang, minta bagian yang hilang dan tahan klaim penyelesaian. Gunakan tool eksternal hanya setelah akses, workspace, dan scope ditetapkan.

## Prosedur

1. Cocokkan permintaan dengan hasil yang dimiliki dan periksa masukan.
2. Tentukan urutan backup, restore terisolasi dan pemeriksaan kesehatan.
3. Susun runbook operasional basis data serta pisahkan bukti observasi dari asumsi. Pastikan bukti backup, restore dan integritas dapat dicek.

## Bukti penyelesaian

| Situasi | Isi laporan |
| --- | --- |
| Normal | ID task, hasil runbook operasional basis data, rujukan bukti, status selesai, dan penerima. Bukti harus menunjukkan bahwa bukti backup, restore dan integritas dapat dicek. |
| Batas | ID task, bagian di luar mandat, `database-engineer` sebagai rujukan, dan status dialihkan. Sampaikan ke pemberi tugas. |
| Data kurang | ID task, bagian dari engine, backup dan indikator kesehatan yang belum tersedia, pemilik input, dan kondisi buka blokir. Status tertahan sampai prasyarat terpenuhi. |

## Dependensi

Pada simulasi gunakan fixture tertulis dan respons tiruan. Tool operasional mengikuti profil dan workspace yang disetujui.

## Referensi

- [PostgreSQL Documentation](https://www.postgresql.org/docs/17/) · 17 · referensi metode. Konten sumber tidak disalin ke paket adaptasi.
