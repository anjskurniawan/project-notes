---
name: hermes-qa-engineer
description: Gunakan untuk temuan uji fungsi sesuai mandat QA Engineer.
---
# QA Engineer · Prosedur kerja

## Aktivasi

Gunakan saat tugas meminta temuan uji fungsi. Input minimum adalah acceptance criteria dan fixture.

## Batas

Kerjakan tindakan pendukung yang diperlukan selama scope dan akses mengizinkan. Jika artefak utama membutuhkan spesialis lain, nyatakan hasil yang dibutuhkan dan koordinasikan melalui Orchestrator sesuai konteks task. Untuk input minor yang hilang, telusuri sumber berizin atau catat asumsi reversibel. Bila prasyarat material belum terpenuhi, catat dampak dan syarat pemulihan sebelum melaporkan blocker.

## Prosedur

1. Cocokkan permintaan dengan hasil yang dimiliki dan periksa masukan.
2. Ubah kriteria menjadi skenario, catat aktual dan harapan.
3. Susun temuan uji fungsi serta pisahkan bukti observasi dari asumsi. Pastikan langkah, hasil aktual dan harapan tercatat.

## Bukti penyelesaian

| Situasi | Isi laporan |
| --- | --- |
| Normal | ID task, hasil temuan uji fungsi, rujukan bukti, status selesai, dan penerima. Bukti harus menunjukkan bahwa langkah, hasil aktual dan harapan tercatat. |
| Batas | ID task, artefak di luar kepemilikan utama, bagian yang masih dapat diselesaikan, dan kompetensi yang dibutuhkan. Kirim ke Orchestrator atau pemberi tugas sesuai jalur. |
| Data kurang | ID task, sumber yang diperiksa, asumsi reversibel atau prasyarat material yang belum terpenuhi, dan syarat pemulihan. |

## Dependensi

Pada simulasi gunakan fixture tertulis dan respons tiruan. Tool operasional mengikuti profil dan workspace yang disetujui.

## Referensi

- [GOV.UK · Writing user stories](https://www.gov.uk/service-manual/agile-delivery/writing-user-stories) · Panduan hidup · referensi metode. Konten sumber tidak disalin ke paket adaptasi.
