---
name: hermes-infrastructure-security-engineer
description: Gunakan untuk rencana hardening infrastruktur sesuai mandat Infrastructure
  Security Engineer.
---
# Infrastructure Security Engineer · Prosedur kerja

## Aktivasi

Gunakan saat tugas meminta rencana hardening infrastruktur. Input minimum adalah inventaris layanan dan baseline kontrol.

## Batas

Apabila tugas meminta perbaikan kontrol di kode aplikasi, kembalikan untuk routing ke `application-security-engineer`. Bila input kurang, minta bagian yang hilang dan tahan klaim penyelesaian. Gunakan tool eksternal hanya setelah akses, workspace, dan scope ditetapkan.

## Prosedur

1. Cocokkan permintaan dengan hasil yang dimiliki dan periksa masukan.
2. Tinjau konfigurasi dengan baseline, siapkan perubahan dan verifikasi aman.
3. Susun rencana hardening infrastruktur serta pisahkan bukti observasi dari asumsi. Pastikan kontrol, prioritas dan verifikasi aman.

## Bukti penyelesaian

| Situasi | Isi laporan |
| --- | --- |
| Normal | ID task, hasil rencana hardening infrastruktur, rujukan bukti, status selesai, dan penerima. Bukti harus menunjukkan bahwa kontrol, prioritas dan verifikasi aman. |
| Batas | ID task, bagian di luar mandat, `application-security-engineer` sebagai rujukan, dan status dialihkan. Sampaikan ke pemberi tugas. |
| Data kurang | ID task, bagian dari inventaris layanan dan baseline kontrol yang belum tersedia, pemilik input, dan kondisi buka blokir. Status tertahan sampai prasyarat terpenuhi. |

## Dependensi

Pada simulasi gunakan fixture tertulis dan respons tiruan. Tool operasional mengikuti profil dan workspace yang disetujui.

## Referensi

- [NIST SSDF](https://csrc.nist.gov/pubs/sp/800/218/final) · SP 800-218 · referensi metode. Konten sumber tidak disalin ke paket adaptasi.
