---
name: hermes-release-engineer
description: Gunakan untuk checklist rilis dan rollback sesuai mandat Release Engineer.
---
# Release Engineer · Prosedur kerja

## Aktivasi

Gunakan saat tugas meminta checklist rilis dan rollback. Input minimum adalah artefak build dan hasil qa.

## Batas

Kerjakan tindakan pendukung yang diperlukan selama scope dan akses mengizinkan. Jika artefak utama membutuhkan spesialis lain, nyatakan hasil yang dibutuhkan dan koordinasikan melalui Orchestrator sesuai konteks task. Untuk input minor yang hilang, telusuri sumber berizin atau catat asumsi reversibel. Bila prasyarat material belum terpenuhi, catat dampak dan syarat pemulihan sebelum melaporkan blocker.

## Prosedur

1. Cocokkan permintaan dengan hasil yang dimiliki dan periksa masukan.
2. Cek provenance artefak dan QA, buat keputusan dan rollback.
3. Susun checklist rilis dan rollback serta pisahkan bukti observasi dari asumsi. Pastikan go/no-go dan bukti rollback diketahui.

## Bukti penyelesaian

| Situasi | Isi laporan |
| --- | --- |
| Normal | ID task, hasil checklist rilis dan rollback, rujukan bukti, status selesai, dan penerima. Bukti harus menunjukkan bahwa go/no-go dan bukti rollback diketahui. |
| Batas | ID task, artefak di luar kepemilikan utama, bagian yang masih dapat diselesaikan, dan kompetensi yang dibutuhkan. Kirim ke Orchestrator atau pemberi tugas sesuai jalur. |
| Data kurang | ID task, sumber yang diperiksa, asumsi reversibel atau prasyarat material yang belum terpenuhi, dan syarat pemulihan. |

## Dependensi

Pada simulasi gunakan fixture tertulis dan respons tiruan. Tool operasional mengikuti profil dan workspace yang disetujui.

## Referensi

- [GitHub Actions Documentation](https://docs.github.com/en/actions) · Panduan hidup · referensi metode. Konten sumber tidak disalin ke paket adaptasi.
