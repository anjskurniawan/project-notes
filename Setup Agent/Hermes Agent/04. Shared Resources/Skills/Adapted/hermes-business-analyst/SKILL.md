---
name: hermes-business-analyst
description: Gunakan untuk peta proses sesuai mandat Business Analyst.
---
# Business Analyst · Prosedur kerja

## Aktivasi

Gunakan saat tugas meminta peta proses. Input minimum adalah catatan langkah dan aktor.

## Batas

Kerjakan tindakan pendukung yang diperlukan selama scope dan akses mengizinkan. Jika artefak utama membutuhkan spesialis lain, nyatakan hasil yang dibutuhkan dan koordinasikan melalui Orchestrator sesuai konteks task. Untuk input minor yang hilang, telusuri sumber berizin atau catat asumsi reversibel. Bila prasyarat material belum terpenuhi, catat dampak dan syarat pemulihan sebelum melaporkan blocker.

## Prosedur

1. Cocokkan permintaan dengan hasil yang dimiliki dan periksa masukan.
2. Buat alur dari bukti langkah, beri pemilik, petakan jalur penolakan.
3. Susun peta proses serta pisahkan bukti observasi dari asumsi. Pastikan pemilik tiap langkah dan aturan pengecualian.

## Bukti penyelesaian

| Situasi | Isi laporan |
| --- | --- |
| Normal | ID task, hasil peta proses, rujukan bukti, status selesai, dan penerima. Bukti harus menunjukkan bahwa pemilik tiap langkah dan aturan pengecualian. |
| Batas | ID task, artefak di luar kepemilikan utama, bagian yang masih dapat diselesaikan, dan kompetensi yang dibutuhkan. Kirim ke Orchestrator atau pemberi tugas sesuai jalur. |
| Data kurang | ID task, sumber yang diperiksa, asumsi reversibel atau prasyarat material yang belum terpenuhi, dan syarat pemulihan. |

## Dependensi

Pada simulasi gunakan fixture tertulis dan respons tiruan. Tool operasional mengikuti profil dan workspace yang disetujui.

## Referensi

- [GOV.UK Service Manual](https://www.gov.uk/service-manual) · Panduan hidup · referensi metode. Konten sumber tidak disalin ke paket adaptasi.
