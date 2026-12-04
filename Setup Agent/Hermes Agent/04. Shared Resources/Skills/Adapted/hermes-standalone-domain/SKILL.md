---
name: hermes-standalone-domain
description: Gunakan untuk spesifikasi solusi domain sesuai mandat Standalone Domain.
---
# Standalone Domain · Prosedur kerja

## Aktivasi

Gunakan saat tugas meminta spesifikasi solusi domain. Input minimum adalah tujuan, ruang lingkup dan batas domain.

## Batas

Apabila tugas meminta registrasi tugas dan penjadwalan, kembalikan untuk routing ke `orchestrator`. Bila input kurang, minta bagian yang hilang dan tahan klaim penyelesaian. Gunakan tool eksternal hanya setelah akses, workspace, dan scope ditetapkan.

## Prosedur

1. Cocokkan permintaan dengan hasil yang dimiliki dan periksa masukan.
2. Bingkai masalah, bandingkan opsi dan beri keputusan terbuka.
3. Susun spesifikasi solusi domain serta pisahkan bukti observasi dari asumsi. Pastikan pilihan, asumsi dan keputusan terbuka jelas.

## Bukti penyelesaian

| Situasi | Isi laporan |
| --- | --- |
| Normal | ID task, hasil spesifikasi solusi domain, rujukan bukti, status selesai, dan penerima. Bukti harus menunjukkan bahwa pilihan, asumsi dan keputusan terbuka jelas. |
| Batas | ID task, bagian di luar mandat, `orchestrator` sebagai rujukan, dan status dialihkan. Sampaikan ke pemberi tugas. |
| Data kurang | ID task, bagian dari tujuan, ruang lingkup dan batas domain yang belum tersedia, pemilik input, dan kondisi buka blokir. Status tertahan sampai prasyarat terpenuhi. |

## Dependensi

Pada simulasi gunakan fixture tertulis dan respons tiruan. Tool operasional mengikuti profil dan workspace yang disetujui.

## Referensi

- [GOV.UK Service Manual](https://www.gov.uk/service-manual) · Panduan hidup · referensi metode. Konten sumber tidak disalin ke paket adaptasi.
