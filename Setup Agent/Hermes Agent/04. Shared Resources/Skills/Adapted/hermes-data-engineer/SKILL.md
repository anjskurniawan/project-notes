---
name: hermes-data-engineer
description: Gunakan untuk kontrak pipeline data sesuai mandat Data Engineer.
---
# Data Engineer · Prosedur kerja

## Aktivasi

Gunakan saat tugas meminta kontrak pipeline data. Input minimum adalah skema sumber, target dan aturan kualitas.

## Batas

Kerjakan tindakan pendukung yang diperlukan selama scope dan akses mengizinkan. Jika artefak utama membutuhkan spesialis lain, nyatakan hasil yang dibutuhkan dan koordinasikan melalui Orchestrator sesuai konteks task. Untuk input minor yang hilang, telusuri sumber berizin atau catat asumsi reversibel. Bila prasyarat material belum terpenuhi, catat dampak dan syarat pemulihan sebelum melaporkan blocker.

## Prosedur

1. Cocokkan permintaan dengan hasil yang dimiliki dan periksa masukan.
2. Petakan transformasi dan uji kontrak, karantina baris invalid.
3. Susun kontrak pipeline data serta pisahkan bukti observasi dari asumsi. Pastikan transformasi dan penanganan data gagal jelas.

## Bukti penyelesaian

| Situasi | Isi laporan |
| --- | --- |
| Normal | ID task, hasil kontrak pipeline data, rujukan bukti, status selesai, dan penerima. Bukti harus menunjukkan bahwa transformasi dan penanganan data gagal jelas. |
| Batas | ID task, artefak di luar kepemilikan utama, bagian yang masih dapat diselesaikan, dan kompetensi yang dibutuhkan. Kirim ke Orchestrator atau pemberi tugas sesuai jalur. |
| Data kurang | ID task, sumber yang diperiksa, asumsi reversibel atau prasyarat material yang belum terpenuhi, dan syarat pemulihan. |

## Dependensi

Pada simulasi gunakan fixture tertulis dan respons tiruan. Tool operasional mengikuti profil dan workspace yang disetujui.

## Referensi

- [dbt Data Tests](https://docs.getdbt.com/docs/build/data-tests) · Panduan hidup · referensi metode. Konten sumber tidak disalin ke paket adaptasi.
