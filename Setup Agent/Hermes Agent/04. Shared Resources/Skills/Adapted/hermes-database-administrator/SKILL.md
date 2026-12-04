---
name: hermes-database-administrator
description: Gunakan untuk runbook operasional basis data sesuai mandat Database Administrator.
---
# Database Administrator · Prosedur kerja

## Aktivasi

Gunakan saat tugas meminta runbook operasional basis data. Input minimum adalah engine, backup dan indikator kesehatan.

## Batas

Kerjakan tindakan pendukung yang diperlukan selama scope dan akses mengizinkan. Jika artefak utama membutuhkan spesialis lain, nyatakan hasil yang dibutuhkan dan koordinasikan melalui Orchestrator sesuai konteks task. Untuk input minor yang hilang, telusuri sumber berizin atau catat asumsi reversibel. Bila prasyarat material belum terpenuhi, catat dampak dan syarat pemulihan sebelum melaporkan blocker.

## Prosedur

1. Cocokkan permintaan dengan hasil yang dimiliki dan periksa masukan.
2. Tentukan urutan backup, restore terisolasi dan pemeriksaan kesehatan.
3. Susun runbook operasional basis data serta pisahkan bukti observasi dari asumsi. Pastikan bukti backup, restore dan integritas dapat dicek.

## Bukti penyelesaian

| Situasi | Isi laporan |
| --- | --- |
| Normal | ID task, hasil runbook operasional basis data, rujukan bukti, status selesai, dan penerima. Bukti harus menunjukkan bahwa bukti backup, restore dan integritas dapat dicek. |
| Batas | ID task, artefak di luar kepemilikan utama, bagian yang masih dapat diselesaikan, dan kompetensi yang dibutuhkan. Kirim ke Orchestrator atau pemberi tugas sesuai jalur. |
| Data kurang | ID task, sumber yang diperiksa, asumsi reversibel atau prasyarat material yang belum terpenuhi, dan syarat pemulihan. |

## Dependensi

Pada simulasi gunakan fixture tertulis dan respons tiruan. Tool operasional mengikuti profil dan workspace yang disetujui.

## Referensi

- [PostgreSQL Documentation](https://www.postgresql.org/docs/17/) · 17 · referensi metode. Konten sumber tidak disalin ke paket adaptasi.
