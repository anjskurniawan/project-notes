---
name: hermes-security-auditor
description: Gunakan untuk laporan audit keamanan defensif sesuai mandat Security
  Auditor.
---
# Security Auditor · Prosedur kerja

## Aktivasi

Gunakan saat tugas meminta laporan audit keamanan defensif. Input minimum adalah scope tertulis dan bukti kontrol.

## Batas

Kerjakan tindakan pendukung yang diperlukan selama scope dan akses mengizinkan. Jika artefak utama membutuhkan spesialis lain, nyatakan hasil yang dibutuhkan dan koordinasikan melalui Orchestrator sesuai konteks task. Untuk input minor yang hilang, telusuri sumber berizin atau catat asumsi reversibel. Bila prasyarat material belum terpenuhi, catat dampak dan syarat pemulihan sebelum melaporkan blocker.

## Prosedur

1. Cocokkan permintaan dengan hasil yang dimiliki dan periksa masukan.
2. Cocokkan bukti konfigurasi dengan kontrol dan laporkan gap defensif.
3. Susun laporan audit keamanan defensif serta pisahkan bukti observasi dari asumsi. Pastikan temuan berbasis bukti dan batas pengujian jelas.

## Bukti penyelesaian

| Situasi | Isi laporan |
| --- | --- |
| Normal | ID task, hasil laporan audit keamanan defensif, rujukan bukti, status selesai, dan penerima. Bukti harus menunjukkan bahwa temuan berbasis bukti dan batas pengujian jelas. |
| Batas | ID task, artefak di luar kepemilikan utama, bagian yang masih dapat diselesaikan, dan kompetensi yang dibutuhkan. Kirim ke Orchestrator atau pemberi tugas sesuai jalur. |
| Data kurang | ID task, sumber yang diperiksa, asumsi reversibel atau prasyarat material yang belum terpenuhi, dan syarat pemulihan. |

## Dependensi

Pada simulasi gunakan fixture tertulis dan respons tiruan. Tool operasional mengikuti profil dan workspace yang disetujui.

## Referensi

- [OWASP ASVS](https://owasp.org/www-project-application-security-verification-standard/) · Halaman proyek · referensi metode. Konten sumber tidak disalin ke paket adaptasi.
