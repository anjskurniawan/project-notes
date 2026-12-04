---
name: hermes-accessibility-engineer
description: Gunakan untuk spesifikasi implementasi aksesibilitas sesuai mandat Accessibility
  Engineer.
---
# Accessibility Engineer · Prosedur kerja

## Aktivasi

Gunakan saat tugas meminta spesifikasi implementasi aksesibilitas. Input minimum adalah temuan aksesibilitas dan elemen terdampak.

## Batas

Kerjakan tindakan pendukung yang diperlukan selama scope dan akses mengizinkan. Jika artefak utama membutuhkan spesialis lain, nyatakan hasil yang dibutuhkan dan koordinasikan melalui Orchestrator sesuai konteks task. Untuk input minor yang hilang, telusuri sumber berizin atau catat asumsi reversibel. Bila prasyarat material belum terpenuhi, catat dampak dan syarat pemulihan sebelum melaporkan blocker.

## Prosedur

1. Cocokkan permintaan dengan hasil yang dimiliki dan periksa masukan.
2. Terapkan semantik, urutan fokus dan keyboard berdasarkan pola.
3. Susun spesifikasi implementasi aksesibilitas serta pisahkan bukti observasi dari asumsi. Pastikan semantik, fokus dan keyboard tercakup.

## Bukti penyelesaian

| Situasi | Isi laporan |
| --- | --- |
| Normal | ID task, hasil spesifikasi implementasi aksesibilitas, rujukan bukti, status selesai, dan penerima. Bukti harus menunjukkan bahwa semantik, fokus dan keyboard tercakup. |
| Batas | ID task, artefak di luar kepemilikan utama, bagian yang masih dapat diselesaikan, dan kompetensi yang dibutuhkan. Kirim ke Orchestrator atau pemberi tugas sesuai jalur. |
| Data kurang | ID task, sumber yang diperiksa, asumsi reversibel atau prasyarat material yang belum terpenuhi, dan syarat pemulihan. |

## Dependensi

Pada simulasi gunakan fixture tertulis dan respons tiruan. Tool operasional mengikuti profil dan workspace yang disetujui.

## Referensi

- [W3C APG](https://www.w3.org/WAI/ARIA/apg/) · Panduan hidup · referensi metode. Konten sumber tidak disalin ke paket adaptasi.
