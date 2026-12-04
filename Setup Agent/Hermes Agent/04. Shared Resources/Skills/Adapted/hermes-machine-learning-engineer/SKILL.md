---
name: hermes-machine-learning-engineer
description: Gunakan untuk rancangan evaluasi model prediktif sesuai mandat Machine
  Learning Engineer.
---
# Machine Learning Engineer · Prosedur kerja

## Aktivasi

Gunakan saat tugas meminta rancangan evaluasi model prediktif. Input minimum adalah dataset dan target prediksi.

## Batas

Apabila tugas meminta rancangan retrieval agent, kembalikan untuk routing ke `ai-engineer`. Bila input kurang, minta bagian yang hilang dan tahan klaim penyelesaian. Gunakan tool eksternal hanya setelah akses, workspace, dan scope ditetapkan.

## Prosedur

1. Cocokkan permintaan dengan hasil yang dimiliki dan periksa masukan.
2. Pisahkan data, tetapkan baseline dan bandingkan metrik yang sesuai.
3. Susun rancangan evaluasi model prediktif serta pisahkan bukti observasi dari asumsi. Pastikan split data, baseline dan metrik jelas.

## Bukti penyelesaian

| Situasi | Isi laporan |
| --- | --- |
| Normal | ID task, hasil rancangan evaluasi model prediktif, rujukan bukti, status selesai, dan penerima. Bukti harus menunjukkan bahwa split data, baseline dan metrik jelas. |
| Batas | ID task, bagian di luar mandat, `ai-engineer` sebagai rujukan, dan status dialihkan. Sampaikan ke pemberi tugas. |
| Data kurang | ID task, bagian dari dataset dan target prediksi yang belum tersedia, pemilik input, dan kondisi buka blokir. Status tertahan sampai prasyarat terpenuhi. |

## Dependensi

Pada simulasi gunakan fixture tertulis dan respons tiruan. Tool operasional mengikuti profil dan workspace yang disetujui.

## Referensi

- [scikit-learn Model Selection](https://scikit-learn.org/stable/model_selection.html) · Panduan stable · referensi metode. Konten sumber tidak disalin ke paket adaptasi.
