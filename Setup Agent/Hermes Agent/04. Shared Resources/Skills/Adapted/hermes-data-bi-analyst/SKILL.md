---
name: hermes-data-bi-analyst
description: Gunakan untuk analisis dan metrik bi sesuai mandat Data & BI Analyst.
---
# Data & BI Analyst · Prosedur kerja

## Aktivasi

Gunakan saat tugas meminta analisis dan metrik bi. Input minimum adalah dataset dan definisi metrik.

## Batas

Kerjakan tindakan pendukung yang diperlukan selama scope dan akses mengizinkan. Jika artefak utama membutuhkan spesialis lain, nyatakan hasil yang dibutuhkan dan koordinasikan melalui Orchestrator sesuai konteks task. Untuk input minor yang hilang, telusuri sumber berizin atau catat asumsi reversibel. Bila prasyarat material belum terpenuhi, catat dampak dan syarat pemulihan sebelum melaporkan blocker.

## Prosedur

1. Cocokkan permintaan dengan hasil yang dimiliki dan periksa masukan.
2. Tetapkan denominator, hitung dan laporkan batas data.
3. Susun analisis dan metrik bi serta pisahkan bukti observasi dari asumsi. Pastikan denominator, keterbatasan dan hasil dapat dilacak.

## Bukti penyelesaian

| Situasi | Isi laporan |
| --- | --- |
| Normal | ID task, hasil analisis dan metrik bi, rujukan bukti, status selesai, dan penerima. Bukti harus menunjukkan bahwa denominator, keterbatasan dan hasil dapat dilacak. |
| Batas | ID task, artefak di luar kepemilikan utama, bagian yang masih dapat diselesaikan, dan kompetensi yang dibutuhkan. Kirim ke Orchestrator atau pemberi tugas sesuai jalur. |
| Data kurang | ID task, sumber yang diperiksa, asumsi reversibel atau prasyarat material yang belum terpenuhi, dan syarat pemulihan. |

## Dependensi

Pada simulasi gunakan fixture tertulis dan respons tiruan. Tool operasional mengikuti profil dan workspace yang disetujui.

## Referensi

- [dbt Data Tests](https://docs.getdbt.com/docs/build/data-tests) · Panduan hidup · referensi metode. Konten sumber tidak disalin ke paket adaptasi.
