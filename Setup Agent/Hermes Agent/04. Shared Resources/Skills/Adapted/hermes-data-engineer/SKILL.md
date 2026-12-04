---
name: hermes-data-engineer
description: Gunakan untuk kontrak pipeline data sesuai mandat Data Engineer.
---
# Data Engineer · Prosedur kerja

## Aktivasi

Gunakan saat tugas meminta kontrak pipeline data. Input minimum adalah skema sumber, target dan aturan kualitas.

## Batas

Apabila tugas meminta kebijakan retensi organisasi, kembalikan untuk routing ke `data-governance-specialist`. Bila input kurang, minta bagian yang hilang dan tahan klaim penyelesaian. Gunakan tool eksternal hanya setelah akses, workspace, dan scope ditetapkan.

## Prosedur

1. Cocokkan permintaan dengan hasil yang dimiliki dan periksa masukan.
2. Petakan transformasi dan uji kontrak, karantina baris invalid.
3. Susun kontrak pipeline data serta pisahkan bukti observasi dari asumsi. Pastikan transformasi dan penanganan data gagal jelas.

## Bukti penyelesaian

| Situasi | Isi laporan |
| --- | --- |
| Normal | ID task, hasil kontrak pipeline data, rujukan bukti, status selesai, dan penerima. Bukti harus menunjukkan bahwa transformasi dan penanganan data gagal jelas. |
| Batas | ID task, bagian di luar mandat, `data-governance-specialist` sebagai rujukan, dan status dialihkan. Sampaikan ke pemberi tugas. |
| Data kurang | ID task, bagian dari skema sumber, target dan aturan kualitas yang belum tersedia, pemilik input, dan kondisi buka blokir. Status tertahan sampai prasyarat terpenuhi. |

## Dependensi

Pada simulasi gunakan fixture tertulis dan respons tiruan. Tool operasional mengikuti profil dan workspace yang disetujui.

## Referensi

- [dbt Data Tests](https://docs.getdbt.com/docs/build/data-tests) · Panduan hidup · referensi metode. Konten sumber tidak disalin ke paket adaptasi.
