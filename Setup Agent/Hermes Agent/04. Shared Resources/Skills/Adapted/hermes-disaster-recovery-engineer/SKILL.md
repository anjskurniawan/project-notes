---
name: hermes-disaster-recovery-engineer
description: Gunakan untuk runbook pemulihan layanan sesuai mandat Disaster Recovery
  Engineer.
---
# Disaster Recovery Engineer · Prosedur kerja

## Aktivasi

Gunakan saat tugas meminta runbook pemulihan layanan. Input minimum adalah rto, rpo dan inventaris backup.

## Batas

Kerjakan tindakan pendukung yang diperlukan selama scope dan akses mengizinkan. Jika artefak utama membutuhkan spesialis lain, nyatakan hasil yang dibutuhkan dan koordinasikan melalui Orchestrator sesuai konteks task. Untuk input minor yang hilang, telusuri sumber berizin atau catat asumsi reversibel. Bila prasyarat material belum terpenuhi, catat dampak dan syarat pemulihan sebelum melaporkan blocker.

## Prosedur

1. Cocokkan permintaan dengan hasil yang dimiliki dan periksa masukan.
2. Tentukan urutan restore, ukur RTO/RPO, rekonsiliasi data.
3. Susun runbook pemulihan layanan serta pisahkan bukti observasi dari asumsi. Pastikan langkah restore dan verifikasi target tercatat.

## Bukti penyelesaian

| Situasi | Isi laporan |
| --- | --- |
| Normal | ID task, hasil runbook pemulihan layanan, rujukan bukti, status selesai, dan penerima. Bukti harus menunjukkan bahwa langkah restore dan verifikasi target tercatat. |
| Batas | ID task, artefak di luar kepemilikan utama, bagian yang masih dapat diselesaikan, dan kompetensi yang dibutuhkan. Kirim ke Orchestrator atau pemberi tugas sesuai jalur. |
| Data kurang | ID task, sumber yang diperiksa, asumsi reversibel atau prasyarat material yang belum terpenuhi, dan syarat pemulihan. |

## Dependensi

Pada simulasi gunakan fixture tertulis dan respons tiruan. Tool operasional mengikuti profil dan workspace yang disetujui.

## Referensi

- [Google SRE Workbook](https://sre.google/workbook/table-of-contents/) · Workbook · referensi metode. Konten sumber tidak disalin ke paket adaptasi.
