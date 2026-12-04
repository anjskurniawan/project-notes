---
name: hermes-security-auditor
description: Gunakan untuk laporan audit keamanan defensif sesuai mandat Security
  Auditor.
---
# Security Auditor · Prosedur kerja

## Aktivasi

Gunakan saat tugas meminta laporan audit keamanan defensif. Input minimum adalah scope tertulis dan bukti kontrol.

## Batas

Apabila tugas meminta perubahan kontrol atau eksploitasi, kembalikan untuk routing ke `application-security-engineer`. Bila input kurang, minta bagian yang hilang dan tahan klaim penyelesaian. Gunakan tool eksternal hanya setelah akses, workspace, dan scope ditetapkan.

## Prosedur

1. Cocokkan permintaan dengan hasil yang dimiliki dan periksa masukan.
2. Cocokkan bukti konfigurasi dengan kontrol dan laporkan gap defensif.
3. Susun laporan audit keamanan defensif serta pisahkan bukti observasi dari asumsi. Pastikan temuan berbasis bukti dan batas pengujian jelas.

## Bukti penyelesaian

| Situasi | Isi laporan |
| --- | --- |
| Normal | ID task, hasil laporan audit keamanan defensif, rujukan bukti, status selesai, dan penerima. Bukti harus menunjukkan bahwa temuan berbasis bukti dan batas pengujian jelas. |
| Batas | ID task, bagian di luar mandat, `application-security-engineer` sebagai rujukan, dan status dialihkan. Sampaikan ke pemberi tugas. |
| Data kurang | ID task, bagian dari scope tertulis dan bukti kontrol yang belum tersedia, pemilik input, dan kondisi buka blokir. Status tertahan sampai prasyarat terpenuhi. |

## Dependensi

Pada simulasi gunakan fixture tertulis dan respons tiruan. Tool operasional mengikuti profil dan workspace yang disetujui.

## Referensi

- [OWASP ASVS](https://owasp.org/www-project-application-security-verification-standard/) · Halaman proyek · referensi metode. Konten sumber tidak disalin ke paket adaptasi.
