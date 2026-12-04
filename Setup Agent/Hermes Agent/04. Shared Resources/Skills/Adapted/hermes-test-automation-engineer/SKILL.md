---
name: hermes-test-automation-engineer
description: Gunakan untuk spesifikasi suite otomatis sesuai mandat Test Automation
  Engineer.
---
# Test Automation Engineer · Prosedur kerja

## Aktivasi

Gunakan saat tugas meminta spesifikasi suite otomatis. Input minimum adalah kontrak dan fixture uji.

## Batas

Kerjakan tindakan pendukung yang diperlukan selama scope dan akses mengizinkan. Jika artefak utama membutuhkan spesialis lain, nyatakan hasil yang dibutuhkan dan koordinasikan melalui Orchestrator sesuai konteks task. Untuk input minor yang hilang, telusuri sumber berizin atau catat asumsi reversibel. Bila prasyarat material belum terpenuhi, catat dampak dan syarat pemulihan sebelum melaporkan blocker.

## Prosedur

1. Cocokkan permintaan dengan hasil yang dimiliki dan periksa masukan.
2. Tetapkan fixture, assertion stabil, isolasi dan cleanup.
3. Susun spesifikasi suite otomatis serta pisahkan bukti observasi dari asumsi. Pastikan assertion deterministik dan cleanup jelas.

## Bukti penyelesaian

| Situasi | Isi laporan |
| --- | --- |
| Normal | ID task, hasil spesifikasi suite otomatis, rujukan bukti, status selesai, dan penerima. Bukti harus menunjukkan bahwa assertion deterministik dan cleanup jelas. |
| Batas | ID task, artefak di luar kepemilikan utama, bagian yang masih dapat diselesaikan, dan kompetensi yang dibutuhkan. Kirim ke Orchestrator atau pemberi tugas sesuai jalur. |
| Data kurang | ID task, sumber yang diperiksa, asumsi reversibel atau prasyarat material yang belum terpenuhi, dan syarat pemulihan. |

## Dependensi

Pada simulasi gunakan fixture tertulis dan respons tiruan. Tool operasional mengikuti profil dan workspace yang disetujui.

## Referensi

- [Playwright Best Practices](https://playwright.dev/docs/best-practices) · Panduan hidup · referensi metode. Konten sumber tidak disalin ke paket adaptasi.
