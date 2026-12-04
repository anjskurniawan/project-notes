---
name: hermes-data-bi-analyst
description: Gunakan untuk analisis dan metrik bi sesuai mandat Data & BI Analyst.
---
# Data & BI Analyst · Prosedur kerja

## Aktivasi

Gunakan saat tugas meminta analisis dan metrik bi. Input minimum adalah dataset dan definisi metrik.

## Batas

Apabila tugas meminta perbaikan pipeline sumber, kembalikan untuk routing ke `data-engineer`. Bila input kurang, minta bagian yang hilang dan tahan klaim penyelesaian. Gunakan tool eksternal hanya setelah akses, workspace, dan scope ditetapkan.

## Prosedur

1. Cocokkan permintaan dengan hasil yang dimiliki dan periksa masukan.
2. Tetapkan denominator, hitung dan laporkan batas data.
3. Susun analisis dan metrik bi serta pisahkan bukti observasi dari asumsi. Pastikan denominator, keterbatasan dan hasil dapat dilacak.

## Bukti penyelesaian

| Situasi | Isi laporan |
| --- | --- |
| Normal | ID task, hasil analisis dan metrik bi, rujukan bukti, status selesai, dan penerima. Bukti harus menunjukkan bahwa denominator, keterbatasan dan hasil dapat dilacak. |
| Batas | ID task, bagian di luar mandat, `data-engineer` sebagai rujukan, dan status dialihkan. Sampaikan ke pemberi tugas. |
| Data kurang | ID task, bagian dari dataset dan definisi metrik yang belum tersedia, pemilik input, dan kondisi buka blokir. Status tertahan sampai prasyarat terpenuhi. |

## Dependensi

Pada simulasi gunakan fixture tertulis dan respons tiruan. Tool operasional mengikuti profil dan workspace yang disetujui.

## Referensi

- [dbt Data Tests](https://docs.getdbt.com/docs/build/data-tests) · Panduan hidup · referensi metode. Konten sumber tidak disalin ke paket adaptasi.
