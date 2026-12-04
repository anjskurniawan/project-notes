---
name: hermes-task-architect
description: Gunakan untuk dokumen task dan dependensi sesuai mandat Task Architect.
---
# Task Architect · Prosedur kerja

## Aktivasi

Gunakan saat tugas meminta dokumen task dan dependensi. Input minimum adalah goal dan spesifikasi proyek.

## Batas

Apabila tugas meminta registrasi task kanban, kembalikan untuk routing ke `orchestrator`. Bila input kurang, minta bagian yang hilang dan tahan klaim penyelesaian. Gunakan tool eksternal hanya setelah akses, workspace, dan scope ditetapkan.

## Prosedur

1. Cocokkan permintaan dengan hasil yang dimiliki dan periksa masukan.
2. Pecah goal, tentukan ID, dependensi, scope dan acceptance.
3. Susun dokumen task dan dependensi serta pisahkan bukti observasi dari asumsi. Pastikan id, dependensi dan kriteria penerimaan terdefinisi.

## Bukti penyelesaian

| Situasi | Isi laporan |
| --- | --- |
| Normal | ID task, hasil dokumen task dan dependensi, rujukan bukti, status selesai, dan penerima. Bukti harus menunjukkan bahwa id, dependensi dan kriteria penerimaan terdefinisi. |
| Batas | ID task, bagian di luar mandat, `orchestrator` sebagai rujukan, dan status dialihkan. Sampaikan ke pemberi tugas. |
| Data kurang | ID task, bagian dari goal dan spesifikasi proyek yang belum tersedia, pemilik input, dan kondisi buka blokir. Status tertahan sampai prasyarat terpenuhi. |

## Dependensi

Pada simulasi gunakan fixture tertulis dan respons tiruan. Tool operasional mengikuti profil dan workspace yang disetujui.

## Referensi

- [GOV.UK · Writing user stories](https://www.gov.uk/service-manual/agile-delivery/writing-user-stories) · Panduan hidup · referensi metode. Konten sumber tidak disalin ke paket adaptasi.
- [Hermes Kanban](https://github.com/NousResearch/hermes-agent/blob/v0.23.4/website/docs/user-guide/features/kanban.md) · v0.23.4 · referensi metode. Konten sumber tidak disalin ke paket adaptasi.
