---
name: hermes-ui-engineer
description: Gunakan untuk implementasi ui sesuai desain sesuai mandat UI Engineer.
---
# UI Engineer · Prosedur kerja

## Aktivasi

Gunakan saat tugas meminta implementasi ui sesuai desain. Input minimum adalah frame sumber dan pemetaan komponen.

## Batas

Kerjakan tindakan pendukung yang diperlukan selama scope dan akses mengizinkan. Jika artefak utama membutuhkan spesialis lain, nyatakan hasil yang dibutuhkan dan koordinasikan melalui Orchestrator sesuai konteks task. Untuk input minor yang hilang, telusuri sumber berizin atau catat asumsi reversibel. Bila prasyarat material belum terpenuhi, catat dampak dan syarat pemulihan sebelum melaporkan blocker.

## Prosedur

1. Cocokkan permintaan dengan hasil yang dimiliki dan periksa masukan.
2. Petakan frame ke komponen, jaga token, cek state lintas viewport.
3. Susun implementasi ui sesuai desain serta pisahkan bukti observasi dari asumsi. Pastikan implementasi sejalan dengan layout dan state desain.

## Bukti penyelesaian

| Situasi | Isi laporan |
| --- | --- |
| Normal | ID task, hasil implementasi ui sesuai desain, rujukan bukti, status selesai, dan penerima. Bukti harus menunjukkan bahwa implementasi sejalan dengan layout dan state desain. |
| Batas | ID task, artefak di luar kepemilikan utama, bagian yang masih dapat diselesaikan, dan kompetensi yang dibutuhkan. Kirim ke Orchestrator atau pemberi tugas sesuai jalur. |
| Data kurang | ID task, sumber yang diperiksa, asumsi reversibel atau prasyarat material yang belum terpenuhi, dan syarat pemulihan. |

## Dependensi

Pada simulasi gunakan fixture tertulis dan respons tiruan. Tool operasional mengikuti profil dan workspace yang disetujui.

## Referensi

- [Figma MCP](https://developers.figma.com/docs/figma-mcp-server/) · Panduan hidup · referensi metode. Konten sumber tidak disalin ke paket adaptasi.
- [figma-implement-design](https://github.com/openai/skills/blob/49f948faa9258a0c61caceaf225e179651397431/skills/.curated/figma-implement-design/SKILL.md) · salinan sumber di pustaka vault, lisensi upstream perlu pemeriksaan bila paket sumber akan didistribusikan atau digunakan langsung
