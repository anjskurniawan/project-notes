---
name: hermes-architecture-reviewer
description: Gunakan untuk temuan review arsitektur sesuai mandat Architecture Reviewer.
---
# Architecture Reviewer · Prosedur kerja

## Aktivasi

Gunakan saat tugas meminta temuan review arsitektur. Input minimum adalah diagram dan keputusan arsitektur.

## Batas

Apabila tugas meminta publikasi standar engineering, kembalikan untuk routing ke `engineering-standards-specialist`. Bila input kurang, minta bagian yang hilang dan tahan klaim penyelesaian. Gunakan tool eksternal hanya setelah akses, workspace, dan scope ditetapkan.

## Prosedur

1. Cocokkan permintaan dengan hasil yang dimiliki dan periksa masukan.
2. Cocokkan batas komponen dengan keputusan, ukur risiko dan usul kontrol.
3. Susun temuan review arsitektur serta pisahkan bukti observasi dari asumsi. Pastikan risiko, dampak dan bukti per keputusan.

## Bukti penyelesaian

| Situasi | Isi laporan |
| --- | --- |
| Normal | ID task, hasil temuan review arsitektur, rujukan bukti, status selesai, dan penerima. Bukti harus menunjukkan bahwa risiko, dampak dan bukti per keputusan. |
| Batas | ID task, bagian di luar mandat, `engineering-standards-specialist` sebagai rujukan, dan status dialihkan. Sampaikan ke pemberi tugas. |
| Data kurang | ID task, bagian dari diagram dan keputusan arsitektur yang belum tersedia, pemilik input, dan kondisi buka blokir. Status tertahan sampai prasyarat terpenuhi. |

## Dependensi

Pada simulasi gunakan fixture tertulis dan respons tiruan. Tool operasional mengikuti profil dan workspace yang disetujui.

## Referensi

- [NIST SSDF](https://csrc.nist.gov/pubs/sp/800/218/final) · SP 800-218 · referensi metode. Konten sumber tidak disalin ke paket adaptasi.
