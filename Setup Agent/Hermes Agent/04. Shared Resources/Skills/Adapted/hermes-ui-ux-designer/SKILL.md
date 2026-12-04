---
name: hermes-ui-ux-designer
description: Gunakan untuk spesifikasi desain figma sesuai mandat UI/UX Designer.
---
# UI/UX Designer · Prosedur kerja

## Aktivasi

Gunakan saat tugas meminta spesifikasi desain figma. Input minimum adalah brief dan komponen acuan.

## Batas

Apabila tugas meminta implementasi ui di kode, kembalikan untuk routing ke `ui-engineer`. Bila input kurang, minta bagian yang hilang dan tahan klaim penyelesaian. Gunakan tool eksternal hanya setelah akses, workspace, dan scope ditetapkan.

## Prosedur

1. Cocokkan permintaan dengan hasil yang dimiliki dan periksa masukan.
2. Definisikan alur utama, state dan token, lalu susun handoff per frame.
3. Susun spesifikasi desain figma serta pisahkan bukti observasi dari asumsi. Pastikan flow, state, token dan handoff lengkap.

## Bukti penyelesaian

| Situasi | Isi laporan |
| --- | --- |
| Normal | ID task, hasil spesifikasi desain figma, rujukan bukti, status selesai, dan penerima. Bukti harus menunjukkan bahwa flow, state, token dan handoff lengkap. |
| Batas | ID task, bagian di luar mandat, `ui-engineer` sebagai rujukan, dan status dialihkan. Sampaikan ke pemberi tugas. |
| Data kurang | ID task, bagian dari brief dan komponen acuan yang belum tersedia, pemilik input, dan kondisi buka blokir. Status tertahan sampai prasyarat terpenuhi. |

## Dependensi

Pada simulasi gunakan fixture tertulis dan respons tiruan. Tool operasional mengikuti profil dan workspace yang disetujui.

## Referensi

- [Figma MCP](https://developers.figma.com/docs/figma-mcp-server/) · Panduan hidup · referensi metode. Konten sumber tidak disalin ke paket adaptasi.
- [figma-generate-design](https://github.com/openai/skills/blob/49f948faa9258a0c61caceaf225e179651397431/skills/.curated/figma-generate-design/SKILL.md) · salinan sumber di pustaka vault, lisensi upstream perlu pemeriksaan bila paket sumber akan didistribusikan atau digunakan langsung
