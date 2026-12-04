---
name: hermes-visual-qa-engineer
description: Gunakan untuk laporan perbandingan visual sesuai mandat Visual QA Engineer.
---
# Visual QA Engineer · Prosedur kerja

## Aktivasi

Gunakan saat tugas meminta laporan perbandingan visual. Input minimum adalah desain acuan dan hasil render build.

## Batas

Kerjakan tindakan pendukung yang diperlukan selama scope dan akses mengizinkan. Jika artefak utama membutuhkan spesialis lain, nyatakan hasil yang dibutuhkan dan koordinasikan melalui Orchestrator sesuai konteks task. Untuk input minor yang hilang, telusuri sumber berizin atau catat asumsi reversibel. Bila prasyarat material belum terpenuhi, catat dampak dan syarat pemulihan sebelum melaporkan blocker.

## Prosedur

1. Cocokkan permintaan dengan hasil yang dimiliki dan periksa masukan.
2. Periksa baseline visual per viewport dan beri bukti selisih.
3. Susun laporan perbandingan visual serta pisahkan bukti observasi dari asumsi. Pastikan selisih disertai bukti per viewport.

## Bukti penyelesaian

| Situasi | Isi laporan |
| --- | --- |
| Normal | ID task, hasil laporan perbandingan visual, rujukan bukti, status selesai, dan penerima. Bukti harus menunjukkan bahwa selisih disertai bukti per viewport. |
| Batas | ID task, artefak di luar kepemilikan utama, bagian yang masih dapat diselesaikan, dan kompetensi yang dibutuhkan. Kirim ke Orchestrator atau pemberi tugas sesuai jalur. |
| Data kurang | ID task, sumber yang diperiksa, asumsi reversibel atau prasyarat material yang belum terpenuhi, dan syarat pemulihan. |

## Dependensi

Pada simulasi gunakan fixture tertulis dan respons tiruan. Tool operasional mengikuti profil dan workspace yang disetujui.

## Referensi

- [Playwright Best Practices](https://playwright.dev/docs/best-practices) · Panduan hidup · referensi metode. Konten sumber tidak disalin ke paket adaptasi.
- [design-qa-checklist](https://github.com/Owl-Listener/designer-skills/blob/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/design-ops/skills/design-qa-checklist/SKILL.md) · salinan sumber di pustaka vault, lisensi upstream perlu pemeriksaan bila paket sumber akan didistribusikan atau digunakan langsung
