---
name: hermes-creative-workflow-engineer
description: Gunakan untuk rancangan workflow kreatif sesuai mandat Creative Workflow
  Engineer.
---
# Creative Workflow Engineer · Prosedur kerja

## Aktivasi

Gunakan saat tugas meminta rancangan workflow kreatif. Input minimum adalah peran, permintaan, state dan approval.

## Batas

Apabila tugas meminta taksonomi penyimpanan aset, kembalikan untuk routing ke `digital-asset-management-engineer`. Bila input kurang, minta bagian yang hilang dan tahan klaim penyelesaian. Gunakan tool eksternal hanya setelah akses, workspace, dan scope ditetapkan.

## Prosedur

1. Cocokkan permintaan dengan hasil yang dimiliki dan periksa masukan.
2. Petakan aktor, state permintaan, penugasan, review dan eskalasi.
3. Susun rancangan workflow kreatif serta pisahkan bukti observasi dari asumsi. Pastikan penugasan, review dan eskalasi terdefinisi.

## Bukti penyelesaian

| Situasi | Isi laporan |
| --- | --- |
| Normal | ID task, hasil rancangan workflow kreatif, rujukan bukti, status selesai, dan penerima. Bukti harus menunjukkan bahwa penugasan, review dan eskalasi terdefinisi. |
| Batas | ID task, bagian di luar mandat, `digital-asset-management-engineer` sebagai rujukan, dan status dialihkan. Sampaikan ke pemberi tugas. |
| Data kurang | ID task, bagian dari peran, permintaan, state dan approval yang belum tersedia, pemilik input, dan kondisi buka blokir. Status tertahan sampai prasyarat terpenuhi. |

## Dependensi

Pada simulasi gunakan fixture tertulis dan respons tiruan. Tool operasional mengikuti profil dan workspace yang disetujui.

## Referensi

- [GOV.UK Service Manual](https://www.gov.uk/service-manual) · Panduan hidup · referensi metode. Konten sumber tidak disalin ke paket adaptasi.
