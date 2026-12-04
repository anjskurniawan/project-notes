---
name: hermes-machine-learning-engineer
description: Gunakan untuk rancangan evaluasi model prediktif sesuai mandat Machine
  Learning Engineer.
---
# Machine Learning Engineer · Prosedur kerja

## Aktivasi

Gunakan saat tugas meminta rancangan evaluasi model prediktif. Input minimum adalah dataset dan target prediksi.

## Batas

Kerjakan tindakan pendukung yang diperlukan selama scope dan akses mengizinkan. Jika artefak utama membutuhkan spesialis lain, nyatakan hasil yang dibutuhkan dan koordinasikan melalui Orchestrator sesuai konteks task. Untuk input minor yang hilang, telusuri sumber berizin atau catat asumsi reversibel. Bila prasyarat material belum terpenuhi, catat dampak dan syarat pemulihan sebelum melaporkan blocker.

## Prosedur

1. Cocokkan permintaan dengan hasil yang dimiliki dan periksa masukan.
2. Pisahkan data, tetapkan baseline dan bandingkan metrik yang sesuai.
3. Susun rancangan evaluasi model prediktif serta pisahkan bukti observasi dari asumsi. Pastikan split data, baseline dan metrik jelas.

## Bukti penyelesaian

| Situasi | Isi laporan |
| --- | --- |
| Normal | ID task, hasil rancangan evaluasi model prediktif, rujukan bukti, status selesai, dan penerima. Bukti harus menunjukkan bahwa split data, baseline dan metrik jelas. |
| Batas | ID task, artefak di luar kepemilikan utama, bagian yang masih dapat diselesaikan, dan kompetensi yang dibutuhkan. Kirim ke Orchestrator atau pemberi tugas sesuai jalur. |
| Data kurang | ID task, sumber yang diperiksa, asumsi reversibel atau prasyarat material yang belum terpenuhi, dan syarat pemulihan. |

## Dependensi

Pada simulasi gunakan fixture tertulis dan respons tiruan. Tool operasional mengikuti profil dan workspace yang disetujui.

## Referensi

- [scikit-learn Model Selection](https://scikit-learn.org/stable/model_selection.html) · Panduan stable · referensi metode. Konten sumber tidak disalin ke paket adaptasi.
