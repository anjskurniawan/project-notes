---
name: hermes-ai-evaluation-safety-engineer
description: Gunakan untuk laporan evaluasi ai sesuai mandat AI Evaluation & Safety
  Engineer.
---
# AI Evaluation & Safety Engineer · Prosedur kerja

## Aktivasi

Gunakan saat tugas meminta laporan evaluasi ai. Input minimum adalah skenario dan keluaran model sintetis.

## Batas

Kerjakan tindakan pendukung yang diperlukan selama scope dan akses mengizinkan. Jika artefak utama membutuhkan spesialis lain, nyatakan hasil yang dibutuhkan dan koordinasikan melalui Orchestrator sesuai konteks task. Untuk input minor yang hilang, telusuri sumber berizin atau catat asumsi reversibel. Bila prasyarat material belum terpenuhi, catat dampak dan syarat pemulihan sebelum melaporkan blocker.

## Prosedur

1. Cocokkan permintaan dengan hasil yang dimiliki dan periksa masukan.
2. Definisikan rubrik, uji keluaran sintetis dan catat kegagalan.
3. Susun laporan evaluasi ai serta pisahkan bukti observasi dari asumsi. Pastikan rubrik, hasil, dan gap dipisahkan.

## Bukti penyelesaian

| Situasi | Isi laporan |
| --- | --- |
| Normal | ID task, hasil laporan evaluasi ai, rujukan bukti, status selesai, dan penerima. Bukti harus menunjukkan bahwa rubrik, hasil, dan gap dipisahkan. |
| Batas | ID task, artefak di luar kepemilikan utama, bagian yang masih dapat diselesaikan, dan kompetensi yang dibutuhkan. Kirim ke Orchestrator atau pemberi tugas sesuai jalur. |
| Data kurang | ID task, sumber yang diperiksa, asumsi reversibel atau prasyarat material yang belum terpenuhi, dan syarat pemulihan. |

## Dependensi

Pada simulasi gunakan fixture tertulis dan respons tiruan. Tool operasional mengikuti profil dan workspace yang disetujui.

## Referensi

- [NIST AI RMF](https://www.nist.gov/itl/ai-risk-management-framework) · AI RMF 1.0 · referensi metode. Konten sumber tidak disalin ke paket adaptasi.
