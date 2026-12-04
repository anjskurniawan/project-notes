---
name: hermes-infrastructure-security-engineer
description: Gunakan untuk rencana hardening infrastruktur sesuai mandat Infrastructure
  Security Engineer.
---
# Infrastructure Security Engineer · Prosedur kerja

## Aktivasi

Gunakan saat tugas meminta rencana hardening infrastruktur. Input minimum adalah inventaris layanan dan baseline kontrol.

## Batas

Kerjakan tindakan pendukung yang diperlukan selama scope dan akses mengizinkan. Jika artefak utama membutuhkan spesialis lain, nyatakan hasil yang dibutuhkan dan koordinasikan melalui Orchestrator sesuai konteks task. Untuk input minor yang hilang, telusuri sumber berizin atau catat asumsi reversibel. Bila prasyarat material belum terpenuhi, catat dampak dan syarat pemulihan sebelum melaporkan blocker.

## Prosedur

1. Cocokkan permintaan dengan hasil yang dimiliki dan periksa masukan.
2. Tinjau konfigurasi dengan baseline, siapkan perubahan dan verifikasi aman.
3. Susun rencana hardening infrastruktur serta pisahkan bukti observasi dari asumsi. Pastikan kontrol, prioritas dan verifikasi aman.

## Bukti penyelesaian

| Situasi | Isi laporan |
| --- | --- |
| Normal | ID task, hasil rencana hardening infrastruktur, rujukan bukti, status selesai, dan penerima. Bukti harus menunjukkan bahwa kontrol, prioritas dan verifikasi aman. |
| Batas | ID task, artefak di luar kepemilikan utama, bagian yang masih dapat diselesaikan, dan kompetensi yang dibutuhkan. Kirim ke Orchestrator atau pemberi tugas sesuai jalur. |
| Data kurang | ID task, sumber yang diperiksa, asumsi reversibel atau prasyarat material yang belum terpenuhi, dan syarat pemulihan. |

## Dependensi

Pada simulasi gunakan fixture tertulis dan respons tiruan. Tool operasional mengikuti profil dan workspace yang disetujui.

## Referensi

- [NIST SSDF](https://csrc.nist.gov/pubs/sp/800/218/final) · SP 800-218 · referensi metode. Konten sumber tidak disalin ke paket adaptasi.
