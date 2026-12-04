---
name: hermes-design-system-engineer
description: Gunakan untuk spesifikasi library komponen dan token sesuai mandat Design
  System Engineer.
---
# Design System Engineer · Prosedur kerja

## Aktivasi

Gunakan saat tugas meminta spesifikasi library komponen dan token. Input minimum adalah token serta kebutuhan komponen bersama.

## Batas

Kerjakan tindakan pendukung yang diperlukan selama scope dan akses mengizinkan. Jika artefak utama membutuhkan spesialis lain, nyatakan hasil yang dibutuhkan dan koordinasikan melalui Orchestrator sesuai konteks task. Untuk input minor yang hilang, telusuri sumber berizin atau catat asumsi reversibel. Bila prasyarat material belum terpenuhi, catat dampak dan syarat pemulihan sebelum melaporkan blocker.

## Prosedur

1. Cocokkan permintaan dengan hasil yang dimiliki dan periksa masukan.
2. Definisikan token semantik, API komponen, varian dan bukti pemakaian.
3. Susun spesifikasi library komponen dan token serta pisahkan bukti observasi dari asumsi. Pastikan token dan api komponen reusable tercatat.

## Bukti penyelesaian

| Situasi | Isi laporan |
| --- | --- |
| Normal | ID task, hasil spesifikasi library komponen dan token, rujukan bukti, status selesai, dan penerima. Bukti harus menunjukkan bahwa token dan api komponen reusable tercatat. |
| Batas | ID task, artefak di luar kepemilikan utama, bagian yang masih dapat diselesaikan, dan kompetensi yang dibutuhkan. Kirim ke Orchestrator atau pemberi tugas sesuai jalur. |
| Data kurang | ID task, sumber yang diperiksa, asumsi reversibel atau prasyarat material yang belum terpenuhi, dan syarat pemulihan. |

## Dependensi

Pada simulasi gunakan fixture tertulis dan respons tiruan. Tool operasional mengikuti profil dan workspace yang disetujui.

## Referensi

- [Storybook Documentation](https://storybook.js.org/docs) · Panduan hidup · referensi metode. Konten sumber tidak disalin ke paket adaptasi.
- [design-token](https://github.com/Owl-Listener/designer-skills/blob/42241ae6e1f74a536a731923b4ea3ec24a3a6a43/design-systems/skills/design-token/SKILL.md) · salinan sumber di pustaka vault, lisensi upstream perlu pemeriksaan bila paket sumber akan didistribusikan atau digunakan langsung
