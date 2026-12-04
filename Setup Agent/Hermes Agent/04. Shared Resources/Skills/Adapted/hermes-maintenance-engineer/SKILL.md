---
name: hermes-maintenance-engineer
description: Gunakan untuk rencana perbaikan aman sesuai mandat Maintenance Engineer.
---
# Maintenance Engineer · Prosedur kerja

## Aktivasi

Gunakan saat tugas meminta rencana perbaikan aman. Input minimum adalah reproduksi masalah dan pengujian regresi.

## Batas

Apabila tugas meminta persetujuan review perubahan sendiri, kembalikan untuk routing ke `code-reviewer`. Bila input kurang, minta bagian yang hilang dan tahan klaim penyelesaian. Gunakan tool eksternal hanya setelah akses, workspace, dan scope ditetapkan.

## Prosedur

1. Cocokkan permintaan dengan hasil yang dimiliki dan periksa masukan.
2. Persempit perubahan ke cause, cek reproduksi dan regresi.
3. Susun rencana perbaikan aman serta pisahkan bukti observasi dari asumsi. Pastikan perbaikan sempit dan regresi terukur.

## Bukti penyelesaian

| Situasi | Isi laporan |
| --- | --- |
| Normal | ID task, hasil rencana perbaikan aman, rujukan bukti, status selesai, dan penerima. Bukti harus menunjukkan bahwa perbaikan sempit dan regresi terukur. |
| Batas | ID task, bagian di luar mandat, `code-reviewer` sebagai rujukan, dan status dialihkan. Sampaikan ke pemberi tugas. |
| Data kurang | ID task, bagian dari reproduksi masalah dan pengujian regresi yang belum tersedia, pemilik input, dan kondisi buka blokir. Status tertahan sampai prasyarat terpenuhi. |

## Dependensi

Pada simulasi gunakan fixture tertulis dan respons tiruan. Tool operasional mengikuti profil dan workspace yang disetujui.

## Referensi

- [NIST SSDF](https://csrc.nist.gov/pubs/sp/800/218/final) · SP 800-218 · referensi metode. Konten sumber tidak disalin ke paket adaptasi.
