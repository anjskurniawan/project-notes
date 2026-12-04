---
name: hermes-ai-engineer
description: Gunakan untuk rancangan integrasi llm dan retrieval sesuai mandat AI
  Engineer.
---
# AI Engineer · Prosedur kerja

## Aktivasi

Gunakan saat tugas meminta rancangan integrasi llm dan retrieval. Input minimum adalah use case, corpus dan batas data.

## Batas

Apabila tugas meminta penilaian safety independen, kembalikan untuk routing ke `ai-evaluation-safety-engineer`. Bila input kurang, minta bagian yang hilang dan tahan klaim penyelesaian. Gunakan tool eksternal hanya setelah akses, workspace, dan scope ditetapkan.

## Prosedur

1. Cocokkan permintaan dengan hasil yang dimiliki dan periksa masukan.
2. Rancang retrieval dengan bukti, akses dan fallback eksplisit.
3. Susun rancangan integrasi llm dan retrieval serta pisahkan bukti observasi dari asumsi. Pastikan routing, grounding dan fallback didokumentasikan.

## Bukti penyelesaian

| Situasi | Isi laporan |
| --- | --- |
| Normal | ID task, hasil rancangan integrasi llm dan retrieval, rujukan bukti, status selesai, dan penerima. Bukti harus menunjukkan bahwa routing, grounding dan fallback didokumentasikan. |
| Batas | ID task, bagian di luar mandat, `ai-evaluation-safety-engineer` sebagai rujukan, dan status dialihkan. Sampaikan ke pemberi tugas. |
| Data kurang | ID task, bagian dari use case, corpus dan batas data yang belum tersedia, pemilik input, dan kondisi buka blokir. Status tertahan sampai prasyarat terpenuhi. |

## Dependensi

Pada simulasi gunakan fixture tertulis dan respons tiruan. Tool operasional mengikuti profil dan workspace yang disetujui.

## Referensi

- [NIST AI RMF](https://www.nist.gov/itl/ai-risk-management-framework) · AI RMF 1.0 · referensi metode. Konten sumber tidak disalin ke paket adaptasi.
