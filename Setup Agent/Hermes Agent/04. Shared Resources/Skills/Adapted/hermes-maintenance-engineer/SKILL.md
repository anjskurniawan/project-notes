---
name: hermes-maintenance-engineer
description: Gunakan untuk rencana perbaikan aman sesuai mandat Maintenance Engineer.
---
# Maintenance Engineer · Prosedur kerja

## Aktivasi

Gunakan saat tugas meminta rencana perbaikan aman. Input minimum adalah reproduksi masalah dan pengujian regresi.

## Batas

Kerjakan tindakan pendukung yang diperlukan selama scope dan akses mengizinkan. Jika artefak utama membutuhkan spesialis lain, nyatakan hasil yang dibutuhkan dan koordinasikan melalui Orchestrator sesuai konteks task. Untuk input minor yang hilang, telusuri sumber berizin atau catat asumsi reversibel. Bila prasyarat material belum terpenuhi, catat dampak dan syarat pemulihan sebelum melaporkan blocker.

## Prosedur

1. Cocokkan permintaan dengan hasil yang dimiliki dan periksa masukan.
2. Persempit perubahan ke cause, cek reproduksi dan regresi.
3. Susun rencana perbaikan aman serta pisahkan bukti observasi dari asumsi. Pastikan perbaikan sempit dan regresi terukur.

## Bukti penyelesaian

| Situasi | Isi laporan |
| --- | --- |
| Normal | ID task, hasil rencana perbaikan aman, rujukan bukti, status selesai, dan penerima. Bukti harus menunjukkan bahwa perbaikan sempit dan regresi terukur. |
| Batas | ID task, artefak di luar kepemilikan utama, bagian yang masih dapat diselesaikan, dan kompetensi yang dibutuhkan. Kirim ke Orchestrator atau pemberi tugas sesuai jalur. |
| Data kurang | ID task, sumber yang diperiksa, asumsi reversibel atau prasyarat material yang belum terpenuhi, dan syarat pemulihan. |

## Dependensi

Pada simulasi gunakan fixture tertulis dan respons tiruan. Tool operasional mengikuti profil dan workspace yang disetujui.

## Referensi

- [NIST SSDF](https://csrc.nist.gov/pubs/sp/800/218/final) · SP 800-218 · referensi metode. Konten sumber tidak disalin ke paket adaptasi.
