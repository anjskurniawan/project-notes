---
name: hermes-orchestrator
description: Gunakan untuk rencana koordinasi dan validasi kanban sesuai mandat Orchestrator.
---
# Orchestrator · Prosedur kerja

## Aktivasi

Gunakan saat tugas meminta rencana koordinasi dan validasi kanban. Input minimum adalah rencana task disetujui dan id workspace.

## Batas

Apabila tugas meminta implementasi deliverable spesialis, kembalikan untuk routing ke `backend-engineer`. Bila input kurang, minta bagian yang hilang dan tahan klaim penyelesaian. Gunakan tool eksternal hanya setelah akses, workspace, dan scope ditetapkan.

## Prosedur

1. Cocokkan permintaan dengan hasil yang dimiliki dan periksa masukan.
2. Validasi approval, registrasikan draft Kanban secara idempoten dan minta bukti.
3. Susun rencana koordinasi dan validasi kanban serta pisahkan bukti observasi dari asumsi. Pastikan routing, approval dan bukti selesai terlacak.

## Bukti penyelesaian

| Situasi | Isi laporan |
| --- | --- |
| Normal | ID task, hasil rencana koordinasi dan validasi kanban, rujukan bukti, status selesai, dan penerima. Bukti harus menunjukkan bahwa routing, approval dan bukti selesai terlacak. |
| Batas | ID task, bagian di luar mandat, `backend-engineer` sebagai rujukan, dan status dialihkan. Sampaikan ke pemberi tugas. |
| Data kurang | ID task, bagian dari rencana task disetujui dan id workspace yang belum tersedia, pemilik input, dan kondisi buka blokir. Status tertahan sampai prasyarat terpenuhi. |

## Dependensi

Pada simulasi gunakan fixture tertulis dan respons tiruan. Tool operasional mengikuti profil dan workspace yang disetujui.

## Referensi

- [Hermes Kanban](https://github.com/NousResearch/hermes-agent/blob/v0.23.4/website/docs/user-guide/features/kanban.md) · v0.23.4 · referensi metode. Konten sumber tidak disalin ke paket adaptasi.
