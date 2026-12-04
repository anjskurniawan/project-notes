---
name: hermes-performance-engineer
description: Gunakan untuk diagnosis dan rencana optimasi sesuai mandat Performance
  Engineer.
---
# Performance Engineer · Prosedur kerja

## Aktivasi

Gunakan saat tugas meminta diagnosis dan rencana optimasi. Input minimum adalah profiling dan baseline.

## Batas

Apabila tugas meminta validasi benchmark independen, kembalikan untuk routing ke `performance-reliability-test-engineer`. Bila input kurang, minta bagian yang hilang dan tahan klaim penyelesaian. Gunakan tool eksternal hanya setelah akses, workspace, dan scope ditetapkan.

## Prosedur

1. Cocokkan permintaan dengan hasil yang dimiliki dan periksa masukan.
2. Profiling sebelum optimasi, bandingkan baseline dan validasi fungsi.
3. Susun diagnosis dan rencana optimasi serta pisahkan bukti observasi dari asumsi. Pastikan bottleneck ditopang pengukuran.

## Bukti penyelesaian

| Situasi | Isi laporan |
| --- | --- |
| Normal | ID task, hasil diagnosis dan rencana optimasi, rujukan bukti, status selesai, dan penerima. Bukti harus menunjukkan bahwa bottleneck ditopang pengukuran. |
| Batas | ID task, bagian di luar mandat, `performance-reliability-test-engineer` sebagai rujukan, dan status dialihkan. Sampaikan ke pemberi tugas. |
| Data kurang | ID task, bagian dari profiling dan baseline yang belum tersedia, pemilik input, dan kondisi buka blokir. Status tertahan sampai prasyarat terpenuhi. |

## Dependensi

Pada simulasi gunakan fixture tertulis dan respons tiruan. Tool operasional mengikuti profil dan workspace yang disetujui.

## Referensi

- [Google SRE Workbook](https://sre.google/workbook/table-of-contents/) · Workbook · referensi metode. Konten sumber tidak disalin ke paket adaptasi.
