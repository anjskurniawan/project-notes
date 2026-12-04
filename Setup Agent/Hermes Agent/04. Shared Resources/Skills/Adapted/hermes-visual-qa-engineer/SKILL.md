---
name: hermes-visual-qa-engineer
description: Gunakan untuk laporan perbandingan visual sesuai mandat Visual QA Engineer.
---
# Visual QA Engineer · Prosedur kerja

## Aktivasi

Gunakan saat tugas meminta laporan perbandingan visual. Input minimum adalah desain acuan dan hasil render build.

## Batas

Apabila tugas meminta perubahan desain sumber, kembalikan untuk routing ke `ui-ux-designer`. Bila input kurang, minta bagian yang hilang dan tahan klaim penyelesaian. Gunakan tool eksternal hanya setelah akses, workspace, dan scope ditetapkan.

## Prosedur

1. Cocokkan permintaan dengan hasil yang dimiliki dan periksa masukan.
2. Periksa baseline visual per viewport dan beri bukti selisih.
3. Susun laporan perbandingan visual serta pisahkan bukti observasi dari asumsi. Pastikan selisih disertai bukti per viewport.

## Bukti penyelesaian

| Situasi | Isi laporan |
| --- | --- |
| Normal | ID task, hasil laporan perbandingan visual, rujukan bukti, status selesai, dan penerima. Bukti harus menunjukkan bahwa selisih disertai bukti per viewport. |
| Batas | ID task, bagian di luar mandat, `ui-ux-designer` sebagai rujukan, dan status dialihkan. Sampaikan ke pemberi tugas. |
| Data kurang | ID task, bagian dari desain acuan dan hasil render build yang belum tersedia, pemilik input, dan kondisi buka blokir. Status tertahan sampai prasyarat terpenuhi. |

## Dependensi

Pada simulasi gunakan fixture tertulis dan respons tiruan. Tool operasional mengikuti profil dan workspace yang disetujui.

## Referensi

- [Playwright Best Practices](https://playwright.dev/docs/best-practices) · Panduan hidup · referensi metode. Konten sumber tidak disalin ke paket adaptasi.
- [design-qa-checklist](https://github.com/Owl-Listener/designer-skills/blob/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/design-ops/skills/design-qa-checklist/SKILL.md) · salinan sumber di pustaka vault, lisensi upstream perlu pemeriksaan bila paket sumber akan didistribusikan atau digunakan langsung
