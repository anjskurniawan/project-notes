---
name: hermes-ui-ux-designer
description: Gunakan untuk spesifikasi desain figma sesuai mandat UI/UX Designer.
---
# UI/UX Designer · Prosedur kerja

## Aktivasi

Gunakan saat tugas meminta spesifikasi desain figma. Input minimum adalah brief dan komponen acuan.

## Batas

Kerjakan tindakan pendukung yang diperlukan selama scope dan akses mengizinkan. Jika artefak utama membutuhkan spesialis lain, nyatakan hasil yang dibutuhkan dan koordinasikan melalui Orchestrator sesuai konteks task. Untuk input minor yang hilang, telusuri sumber berizin atau catat asumsi reversibel. Bila prasyarat material belum terpenuhi, catat dampak dan syarat pemulihan sebelum melaporkan blocker.

## Prosedur

1. Cocokkan permintaan dengan hasil yang dimiliki dan periksa masukan.
2. Definisikan alur utama, state dan token, lalu susun handoff per frame.
3. Susun spesifikasi desain figma serta pisahkan bukti observasi dari asumsi. Pastikan flow, state, token dan handoff lengkap.

## Bukti penyelesaian

| Situasi | Isi laporan |
| --- | --- |
| Normal | ID task, hasil spesifikasi desain figma, rujukan bukti, status selesai, dan penerima. Bukti harus menunjukkan bahwa flow, state, token dan handoff lengkap. |
| Batas | ID task, artefak di luar kepemilikan utama, bagian yang masih dapat diselesaikan, dan kompetensi yang dibutuhkan. Kirim ke Orchestrator atau pemberi tugas sesuai jalur. |
| Data kurang | ID task, sumber yang diperiksa, asumsi reversibel atau prasyarat material yang belum terpenuhi, dan syarat pemulihan. |

## Dependensi

Pada simulasi gunakan fixture tertulis dan respons tiruan. Tool operasional mengikuti profil dan workspace yang disetujui.

## Referensi

- [Figma MCP](https://developers.figma.com/docs/figma-mcp-server/) · Panduan hidup · referensi metode. Konten sumber tidak disalin ke paket adaptasi.
- [figma-generate-design](https://github.com/openai/skills/blob/49f948faa9258a0c61caceaf225e179651397431/skills/.curated/figma-generate-design/SKILL.md) · salinan sumber di pustaka vault, lisensi upstream perlu pemeriksaan bila paket sumber akan didistribusikan atau digunakan langsung
