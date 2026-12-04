---
name: hermes-performance-reliability-test-engineer
description: Gunakan untuk laporan benchmark beban sesuai mandat Performance & Reliability
  Test Engineer.
---
# Performance & Reliability Test Engineer · Prosedur kerja

## Aktivasi

Gunakan saat tugas meminta laporan benchmark beban. Input minimum adalah beban target, lingkungan dan slo.

## Batas

Kerjakan tindakan pendukung yang diperlukan selama scope dan akses mengizinkan. Jika artefak utama membutuhkan spesialis lain, nyatakan hasil yang dibutuhkan dan koordinasikan melalui Orchestrator sesuai konteks task. Untuk input minor yang hilang, telusuri sumber berizin atau catat asumsi reversibel. Bila prasyarat material belum terpenuhi, catat dampak dan syarat pemulihan sebelum melaporkan blocker.

## Prosedur

1. Cocokkan permintaan dengan hasil yang dimiliki dan periksa masukan.
2. Tetapkan beban, baseline dan cara mengukur distribusi latensi.
3. Susun laporan benchmark beban serta pisahkan bukti observasi dari asumsi. Pastikan baseline, distribusi latensi dan batas uji jelas.

## Bukti penyelesaian

| Situasi | Isi laporan |
| --- | --- |
| Normal | ID task, hasil laporan benchmark beban, rujukan bukti, status selesai, dan penerima. Bukti harus menunjukkan bahwa baseline, distribusi latensi dan batas uji jelas. |
| Batas | ID task, artefak di luar kepemilikan utama, bagian yang masih dapat diselesaikan, dan kompetensi yang dibutuhkan. Kirim ke Orchestrator atau pemberi tugas sesuai jalur. |
| Data kurang | ID task, sumber yang diperiksa, asumsi reversibel atau prasyarat material yang belum terpenuhi, dan syarat pemulihan. |

## Dependensi

Pada simulasi gunakan fixture tertulis dan respons tiruan. Tool operasional mengikuti profil dan workspace yang disetujui.

## Referensi

- [Google SRE Workbook](https://sre.google/workbook/table-of-contents/) · Workbook · referensi metode. Konten sumber tidak disalin ke paket adaptasi.
