---
name: hermes-accessibility-qa-engineer
description: Gunakan untuk laporan audit aksesibilitas sesuai mandat Accessibility
  QA Engineer.
---
# Accessibility QA Engineer · Prosedur kerja

## Aktivasi

Gunakan saat tugas meminta laporan audit aksesibilitas. Input minimum adalah build, cakupan dan kriteria aksesibilitas.

## Batas

Kerjakan tindakan pendukung yang diperlukan selama scope dan akses mengizinkan. Jika artefak utama membutuhkan spesialis lain, nyatakan hasil yang dibutuhkan dan koordinasikan melalui Orchestrator sesuai konteks task. Untuk input minor yang hilang, telusuri sumber berizin atau catat asumsi reversibel. Bila prasyarat material belum terpenuhi, catat dampak dan syarat pemulihan sebelum melaporkan blocker.

## Prosedur

1. Cocokkan permintaan dengan hasil yang dimiliki dan periksa masukan.
2. Pilih kriteria WCAG dalam scope dan lakukan pemeriksaan terpisah.
3. Susun laporan audit aksesibilitas serta pisahkan bukti observasi dari asumsi. Pastikan temuan disertai bukti dan kriteria terkait.

## Bukti penyelesaian

| Situasi | Isi laporan |
| --- | --- |
| Normal | ID task, hasil laporan audit aksesibilitas, rujukan bukti, status selesai, dan penerima. Bukti harus menunjukkan bahwa temuan disertai bukti dan kriteria terkait. |
| Batas | ID task, artefak di luar kepemilikan utama, bagian yang masih dapat diselesaikan, dan kompetensi yang dibutuhkan. Kirim ke Orchestrator atau pemberi tugas sesuai jalur. |
| Data kurang | ID task, sumber yang diperiksa, asumsi reversibel atau prasyarat material yang belum terpenuhi, dan syarat pemulihan. |

## Dependensi

Pada simulasi gunakan fixture tertulis dan respons tiruan. Tool operasional mengikuti profil dan workspace yang disetujui.

## Referensi

- [W3C WCAG 2.2](https://www.w3.org/TR/WCAG22/) · 2.2 · referensi metode. Konten sumber tidak disalin ke paket adaptasi.
- [accessibility-audit](https://github.com/Owl-Listener/designer-skills/blob/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/design-systems/skills/accessibility-audit/SKILL.md) · salinan sumber di pustaka vault, lisensi upstream perlu pemeriksaan bila paket sumber akan didistribusikan atau digunakan langsung
