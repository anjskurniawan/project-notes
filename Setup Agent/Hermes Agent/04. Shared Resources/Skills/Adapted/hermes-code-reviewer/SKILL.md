---
name: hermes-code-reviewer
description: Gunakan untuk temuan review kode sesuai mandat Code Reviewer.
---
# Code Reviewer · Prosedur kerja

## Aktivasi

Gunakan saat tugas meminta temuan review kode. Input minimum adalah diff dan kontrak perilaku.

## Batas

Apabila tugas meminta refaktor implementasi, kembalikan untuk routing ke `maintenance-engineer`. Bila input kurang, minta bagian yang hilang dan tahan klaim penyelesaian. Gunakan tool eksternal hanya setelah akses, workspace, dan scope ditetapkan.

## Prosedur

1. Cocokkan permintaan dengan hasil yang dimiliki dan periksa masukan.
2. Baca diff dan kontrak, cek regresi, prioritaskan temuan.
3. Susun temuan review kode serta pisahkan bukti observasi dari asumsi. Pastikan temuan punya lokasi, dampak dan rekomendasi.

## Bukti penyelesaian

| Situasi | Isi laporan |
| --- | --- |
| Normal | ID task, hasil temuan review kode, rujukan bukti, status selesai, dan penerima. Bukti harus menunjukkan bahwa temuan punya lokasi, dampak dan rekomendasi. |
| Batas | ID task, bagian di luar mandat, `maintenance-engineer` sebagai rujukan, dan status dialihkan. Sampaikan ke pemberi tugas. |
| Data kurang | ID task, bagian dari diff dan kontrak perilaku yang belum tersedia, pemilik input, dan kondisi buka blokir. Status tertahan sampai prasyarat terpenuhi. |

## Dependensi

Pada simulasi gunakan fixture tertulis dan respons tiruan. Tool operasional mengikuti profil dan workspace yang disetujui.

## Referensi

- [NIST SSDF](https://csrc.nist.gov/pubs/sp/800/218/final) · SP 800-218 · referensi metode. Konten sumber tidak disalin ke paket adaptasi.
